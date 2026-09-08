# Bug report: kernel panic in `mte_clear_page_tags()` during ACPI namespace load

**Status:** root cause confirmed, fix verified, reproducible in QEMU
**Affects:** `mit-ll/HAKC` @ [`9ca2da72f`](https://github.com/mit-ll/HAKC/commit/9ca2da72f5b3f73b8ce5fc27816bc8a710956069) (`origin/main`, NDSS'22 artifact) and every downstream fork
**Requires:** `CONFIG_PAC_MTE_COMPART=y` + `CONFIG_ARM64_MTE=y` on hardware that reports FEAT_MTE
**Independent of:** `CONFIG_PAC_MTE_EVAL_CODEGEN`, the PMC-Pass instrumentation, and any HAKC-annotated module — the faulting code is plain arch/arm64 code

---

## TL;DR

HAKC redefines the global `PAGE_KERNEL` macro to `PROT_NORMAL_TAGGED`. `acpi_os_ioremap()`
uses `PAGE_KERNEL` for EFI write-back regions, so ACPI mappings become MTE-tagged.
`set_pte_at()` then calls `mte_sync_tags()` to initialise the tags of that page — but
`ioremap()` maps firmware-reserved physical memory that is `NOMAP`, i.e. deliberately
excluded from the kernel linear map. The tag-init code dereferences the linear-map alias
of that page, which has no PTE, and the `stgm` store faults.

On a machine whose firmware reads a `SystemMemory` operation region during ACPI namespace
load, the kernel panics before init starts.

The fix is two lines: pin the ACPI mappings to plain `PROT_NORMAL`.

---

## Where the bug is

**1. `MTE-kernel/arch/arm64/include/asm/pgtable-prot.h:68-72`** — `PAGE_KERNEL` is
globally redefined whenever HAKC is enabled:

```c
#if IS_ENABLED(CONFIG_PAC_MTE_COMPART)
#define PAGE_KERNEL		__pgprot(PROT_NORMAL_TAGGED)
#else
#define PAGE_KERNEL		__pgprot(PROT_NORMAL)
#endif
```

**2. `MTE-kernel/arch/arm64/kernel/acpi.c:288` and `:374`** — ACPI picks up that macro:

```c
pgprot_t __acpi_get_mem_attribute(phys_addr_t addr)
{
	attr = efi_mem_attributes(addr);
	if (attr & EFI_MEMORY_WB)
		return PAGE_KERNEL;              /* :288  -> PROT_NORMAL_TAGGED */
	...
}

void __iomem *acpi_os_ioremap(acpi_physical_address phys, acpi_size size)
{
	...
		default:
			if (region->attribute & EFI_MEMORY_WB)
				prot = PAGE_KERNEL;      /* :374  -> PROT_NORMAL_TAGGED */
	...
	return __ioremap(phys, size, prot);
}
```

Note that `EFI_ACPI_RECLAIM_MEMORY` explicitly falls through into that `default:` case when
`memblock_is_map_memory(phys)` is false — which is exactly the situation described below.

## Why it panics

```
acpi_os_ioremap()                       returns PAGE_KERNEL == PROT_NORMAL_TAGGED
  |                                     pgprot value 0x0068000000000707, PTE_ATTRINDX(1)
  v
ioremap_page_range() -> ioremap_pte_range() -> set_pte_at()
  |                                     arch/arm64/include/asm/pgtable.h:308-316
  |   if (system_supports_mte() && pte_present(pte) &&
  |       pte_tagged(pte) && !pte_special(pte))
  |           mte_sync_tags(ptep, pte);
  |                                     pte_tagged() is pgtable.h:97:
  |                                       ATTRINDX == MT_NORMAL_TAGGED  -> true
  v
mte_sync_tags()                         arch/arm64/kernel/mte.c:39
  |   struct page *page = pte_page(pte);
  |   test_and_set_bit(PG_mte_tagged, &page->flags);
  |   mte_clear_page_tags(page_address(page));
  |                                     page_address() = PAGE_OFFSET + (phys - memstart)
  v
mte_clear_page_tags()                   arch/arm64/lib/mte.S:115-122
      stgm xzr, [x0]                    <-- faults here (+0x14)
```

The page being ioremap'd is firmware-reserved memory. arm64's `reserve_regions()` calls
`memblock_mark_nomap()` for every EFI descriptor that is memory but not *usable* memory
(ACPI reclaim, ACPI NVS, runtime services data, ...). A `NOMAP` region is never added to
the kernel linear map, so `page_address()` produces a linear-map address with **no PTE at
all**, and the `stgm` store takes a level-3 translation fault.

`ioremap()` exists precisely to map memory that is *not* ordinary RAM, so a tagged memory
type is never correct there.

### A second, quieter problem

`mte_sync_tags()` performs `test_and_set_bit(PG_mte_tagged, &page->flags)` *before* the
`stgm`. That is already a write through a `struct page` for a page the kernel does not own.
It does not fault (vmemmap is mapped), so if the `stgm` had happened to succeed this bug
would have been a silent memory corruption instead of a panic.

---

## Evidence

Two independent occurrences, same fault, same offsets.

### A. Bare metal, Ampere AmpereOne

Triggered by the platform's own firmware. `iasl -d` of the DSDT shows the operation region
that is read during namespace load:

```asl
Name (S1HB, 0x1FFEF000)
OperationRegion (S1OP, SystemMemory, S1HB, 0x04)
Field (S1OP, AnyAcc, NoLock, Preserve) { HHDR, 32 }
If ((HHDR != 0x00)) { ... }
```

`/proc/iomem` confirms the target is not RAM:

```
1ffe0000-21ffffff : reserved          <-- 0x1FFEF000 lives here
22000000-fa52afff : System RAM
```

Panic:

```
pc : mte_clear_page_tags+0x14/0x28
x4 : 0068000000000707        <- the pgprot: PTE_ATTRINDX(1) = MT_NORMAL_TAGGED
x3 : 000000001ffef000        <- physical address from the DSDT
x1 : 0000000000000040        <- multitag transfer size (GMID_EL1 = 4)
x0 : ffff490d9ffef000        <- linear-map alias of x3
Call trace:
 mte_clear_page_tags+0x14/0x28
 ioremap_pte_range+0xec/0x198
 ioremap_page_range+0x1ec/0x358
 __ioremap_caller+0x94/0xd0
 __ioremap+0x38/0x44
 acpi_os_ioremap+0xcc/0x220
 acpi_os_map_iomem+0x74/0x158
 acpi_os_map_memory+0x10/0x1c
 acpi_ex_system_memory_space_handler+0x15c/0x2d0
 ...
 acpi_init+0x58/0xbc
 do_one_initcall+0x9c/0x1fc
 kernel_init_freeable+0xfc/0x13c
Kernel panic - not syncing: Attempted to kill init! exitcode=0x0000000b
```

### B. QEMU (see reproduction below)

```
Unable to handle kernel paging request at virtual address ffff00007c7f0000
Mem abort info:
  ESR = 0x96000047
  EC = 0x25: DABT (current EL), IL = 32 bits
Data abort info:
  ISV = 0, ISS = 0x00000047      <- DFSC 0x07 = translation fault, level 3
  CM = 0, WnR = 1                <- write (stgm)
swapper pgtable: 4k pages, 48-bit VAs, pgdp=00000000b8ae4000
[ffff00007c7f0000] pgd=00000000bfff9003, p4d=00000000bfff9003,
                   pud=00000000bfc47003, pmd=00000000bda6e003,
                   pte=0000000000000000      <-- no mapping, as expected for NOMAP
Internal error: Oops: 96000047 [#1] PREEMPT SMP
CPU: 1 PID: 1 Comm: swapper/0 Not tainted 5.10.24codegenN #8
pc : mte_clear_page_tags+0x14/0x28
lr : mte_sync_tags+0x94/0x128
x4 : 0068000000000707      x3 : 00000000bc7f0000
x2 : 0000000000000004      x1 : 0000000000000040
x0 : ffff00007c7f0000
Call trace:
 mte_clear_page_tags+0x14/0x28
 ioremap_pte_range+0xec/0x198
 ioremap_page_range+0x1ec/0x358
 __ioremap_caller+0x94/0xd0
 __ioremap+0x38/0x44
 acpi_os_ioremap+0xcc/0x220
 acpi_os_map_iomem+0x74/0x158
 ...
Kernel panic - not syncing: Attempted to kill init! exitcode=0x0000000b
```

`x4`, `x2`, `x1`, the faulting `pc` and every call-trace offset are identical between the
two machines. `x0` and `x3` differ only because the physical address and the linear-map
base differ.

Decoding `x4 = 0x0068000000000707`: `PTE_ATTRINDX` is bits [4:2], so `(0x707 >> 2) & 7 == 1`
== `MT_NORMAL_TAGGED`. The same field in the fixed build is `0`.

---

## The fix

```diff
--- a/MTE-kernel/arch/arm64/kernel/acpi.c
+++ b/MTE-kernel/arch/arm64/kernel/acpi.c
@@ -285,7 +285,7 @@ pgprot_t __acpi_get_mem_attribute(phys_addr_t addr)
 
 	attr = efi_mem_attributes(addr);
 	if (attr & EFI_MEMORY_WB)
-		return PAGE_KERNEL;
+		return __pgprot(PROT_NORMAL);
 	if (attr & EFI_MEMORY_WT)
 		return __pgprot(PROT_NORMAL_WT);
 	if (attr & EFI_MEMORY_WC)
@@ -371,7 +371,7 @@ void __iomem *acpi_os_ioremap(acpi_physical_address phys, acpi_size size)
 
 		default:
 			if (region->attribute & EFI_MEMORY_WB)
-				prot = PAGE_KERNEL;
+				prot = __pgprot(PROT_NORMAL);
 			else if (region->attribute & EFI_MEMORY_WT)
 				prot = __pgprot(PROT_NORMAL_WT);
 			else if (region->attribute & EFI_MEMORY_WC)
```

With `PTE_ATTRINDX(MT_NORMAL)`, `pte_tagged()` is false and `set_pte_at()` skips the whole
MTE tag-initialisation path. Nothing else changes: ACPI mappings were never supposed to
carry allocation tags.

A comment is worth adding so the change is not "cleaned up" later:

```c
/*
 * HAKC redefines PAGE_KERNEL as PROT_NORMAL_TAGGED. ACPI/EFI regions are
 * NOMAP firmware memory with no linear mapping, so tagging them faults in
 * mte_sync_tags(). Pin them to plain PROT_NORMAL.
 */
```

### General lesson

Redefining a widely used symbol such as `PAGE_KERNEL` has a blast radius far larger than
the subsystem HAKC intends to protect. A narrower change — introducing
`PAGE_KERNEL_HAKC` and applying it only to the allocators HAKC colours — would avoid this
class of problem entirely. That refactor is *not* part of this report.

---

## Reproduction

### Environment

Verified on an ARM64 host that reports FEAT_MTE (`mte` and `mte3` in `/proc/cpuinfo`),
running QEMU with `accel=kvm`.

> **Limitation, stated honestly:** the same image under `accel=tcg` produced no kernel
> console output at all within 15 minutes, so the TCG path is **untested**, not
> "known broken". An MTE-capable ARM64 host is currently required. If someone gets TCG
> to boot this kernel, please update this page.

### 1. Build the kernel from a clean clone

```bash
git clone https://github.com/mit-ll/HAKC.git
cd HAKC
```

Build `libPMCPass.so` first, following `PMC-Pass/README.md`. Then:

```bash
cd MTE-kernel
ln -sf $PWD/../build/lib/libPMCPass.so scripts/pac-mte/libPMCPass.so

LL=/path/to/llvm-11/bin      # LLVM 11 is required: libPMCPass.so is an LLVM-11 plugin
TC="CC=$LL/clang LD=$LL/ld.lld AR=$LL/llvm-ar NM=$LL/llvm-nm \
    OBJCOPY=$LL/llvm-objcopy OBJDUMP=$LL/llvm-objdump \
    READELF=$LL/llvm-readelf STRIP=$LL/llvm-strip \
    HOSTCC=$LL/clang HOSTCXX=$LL/clang++"
M="make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- LLVM=1 $TC"

$M olddefconfig
grep -q '^CONFIG_PAC_MTE_COMPART=y' .config || echo 'FATAL: HAKC config was dropped'
$M LOCALVERSION=hakc-repro -j"$(nproc)" Image
```

**Do not add `LLVM_IAS=1`.** clang-11's integrated assembler does not accept the MTE
`stgm`/`ldgm` instructions, so the `ARM64_AS_HAS_MTE` `as-instr` probe fails, which
silently drops `ARM64_MTE` and the entire `PAC_MTE_COMPART` subtree from `.config`. The
result builds and boots fine — because it is not a HAKC kernel at all. Always use
`CROSS_COMPILE=aarch64-linux-gnu-` so GNU `as` handles those instructions, and always
check the `grep` above.

Confirm the built object really carries the tagged prot:

```bash
aarch64-linux-gnu-objdump -d --no-show-raw-insn arch/arm64/kernel/acpi.o \
  | sed -n '/<__acpi_get_mem_attribute>:/,/ret/p'
```

The `EFI_MEMORY_WB` branch (reached via `tbnz w0, #3`) must contain `orr xN, xM, #0x4`,
i.e. `PTE_ATTRINDX(1)`. In a fixed build that instruction is absent.

### 2a. Reproduce on bare metal

If the platform firmware performs a `SystemMemory` operation-region read during ACPI
namespace load — check with `iasl -d /sys/firmware/acpi/tables/DSDT` and
`grep -E 'OperationRegion.*SystemMemory'` — simply booting the kernel panics. This is what
happened on AmpereOne.

### 2b. Reproduce in QEMU

QEMU's BOCHS DSDT contains no such early operation region, so a stock QEMU boot will
**not** reproduce the bug. Inject an equivalent table.

**Step 1 — write an SSDT that mirrors the firmware behaviour.** The `If` at table scope is
evaluated while the table is loaded, which is what forces the read:

```asl
DefinitionBlock ("", "SSDT", 2, "MTEREP", "MTEREPRO", 0x00000001)
{
    Scope (\)
    {
        Name (S1HB, 0xBC7F0000)
        Name (HVAL, 0x00)
        OperationRegion (S1OP, SystemMemory, S1HB, 0x04)
        Field (S1OP, AnyAcc, NoLock, Preserve) { HHDR, 32 }
        If ((HHDR != 0x00)) { Store (0x01, HVAL) }
    }
}
```

```bash
iasl mterepro.asl        # -> mterepro.aml
```

**Step 2 — choose `S1HB` for your guest. This is the part that decides success.**
The address must satisfy *both* conditions:

| Condition | Why |
|---|---|
| inside an EFI memory descriptor carrying `EFI_MEMORY_WB` | otherwise `acpi_os_ioremap()` does not reach the `default:` branch and never returns `PAGE_KERNEL` |
| the descriptor is *not* usable memory | so `reserve_regions()` calls `memblock_mark_nomap()` and the linear-map alias has no PTE |

Boot once with `efi=debug` on the kernel command line and read the map:

```
efi:   0x0000bc760000-0x0000bc76ffff [ACPI Reclaim|   |...|WB|  ]   <- OK
efi:   0x0000bc7f0000-0x0000bc95ffff [Runtime Data|RUN|...|WB|  ]   <- OK (used above)
efi:   0x000048000000-0x0000b73fffff [Conventional|   |...|WB|  ]   <- NO: PAGE_KERNEL_RO
efi:   0x0000bc770000-0x0000bc7effff [Runtime Code|RUN|...|WB|  ]   <- NO: PAGE_KERNEL_RO
```

Addresses depend on firmware build and guest memory size — always re-derive them.

**Step 3 — inject the table through the initrd.**
`-acpitable` is x86-only; on aarch64 QEMU answers
`Option not supported for this target`. Use the kernel's own ACPI table override
(`CONFIG_ACPI_TABLE_UPGRADE=y`, already set in the HAKC defconfig):

```bash
mkdir -p cpioroot/kernel/firmware/acpi
cp mterepro.aml cpioroot/kernel/firmware/acpi/
(cd cpioroot && find kernel | cpio -H newc --create > ../acpi_tables.cpio)
cat acpi_tables.cpio original-initrd.img > initrd-mterepro.img   # uncompressed cpio first
```

**Step 4 — boot.**

```bash
qemu-system-aarch64 -nographic \
  -machine virt,acpi=on,mte=on,gic-version=3,accel=kvm \
  -cpu max,pauth=on -smp 4 -m 2048 \
  -kernel arch/arm64/boot/Image \
  -initrd initrd-mterepro.img \
  -drive if=pflash,format=raw,readonly=on,file=/usr/share/AAVMF/AAVMF_CODE.no-secboot.fd \
  -drive if=pflash,format=raw,file=my-vars.fd \
  -drive if=none,file=rootfs.img,id=vda,format=raw -device virtio-blk-pci,drive=vda \
  -append "console=ttyAMA0 root=/dev/vda rw nokaslr earlycon=pl011,0x09000000"
```

A UEFI firmware (AAVMF/EDK II) is required: `acpi_os_ioremap()` starts with
`WARN_ON_ONCE(!efi_enabled(EFI_MEMMAP))` and consults the EFI memory map, which only exists
when the guest boots via UEFI.

Confirm the table was installed, then expect the panic:

```
ACPI: SSDT ACPI table found in initrd [kernel/firmware/acpi/mterepro.aml][0x61]
ACPI: Table Upgrade: install [SSDT-MTEREP-MTEREPRO]
...
pc : mte_clear_page_tags+0x14/0x28
Kernel panic - not syncing: Attempted to kill init!
```

---

## Verification of the fix

Same host, same QEMU command line, same injected SSDT, same initrd, same `.config`. The
**only** difference is the two lines in `acpi.c`.

| `acpi.c` | `__acpi_get_mem_attribute` WB branch | SSDT installed | Result |
|---|---|---|---|
| `PAGE_KERNEL` | `orr xN, xM, #0x4` -> `0x...707`, `ATTRINDX(1)` | yes | panic at `mte_clear_page_tags+0x14` |
| `__pgprot(PROT_NORMAL)` | instruction absent -> `0x...703`, `ATTRINDX(0)` | yes | boots to login, zero faults |

---

## Open questions for upstream

1. Should `PAGE_KERNEL` be redefined globally at all, or should HAKC introduce its own
   macro and apply it only where allocation tags are actually wanted?
2. Should `mte_sync_tags()` refuse to run on pages that are not in the linear map — for
   example an early `pfn_valid()` / `memblock_is_map_memory()` guard — so that any future
   caller passing a tagged prot to `ioremap()` fails loudly instead of corrupting a
   `struct page`?
3. The bare-metal trigger depends on platform firmware. Any HAKC user on a machine whose
   DSDT reads a `SystemMemory` operation region at namespace-load time is affected, so the
   fix is worth applying regardless of whether a given board happens to trip it.
