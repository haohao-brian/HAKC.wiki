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
Scope (_SB)
{
    Name (NSKT, 0x01)                                  // socket count, default 1
    Name (S1HB, 0x1FFEF000)
    OperationRegion (S1OP, SystemMemory, S1HB, 0x04)
    Field (S1OP, DWordAcc, NoLock, Preserve) { HHDR, 32 }

    If ((HHDR != 0x00)) { NSKT = 0x02 }                // second socket present
}
```

This is not gratuitous: one firmware image serves both 1-socket and 2-socket boards, so
the socket count cannot be a compile-time constant. The AML reads a hardware header at
`0x1FFEF000` to decide, and that read is what forces `acpi_os_ioremap()`.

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

<a name="the-fix"></a>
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

### As carried downstream

In the fork this report was produced from, the fix is commit `5aa2638ad`
*"arm64/hakc: percpu-transfer core infra + acpi PROT_NORMAL"*, whose message records that
the resulting kernel **boots without loading `ipv6.ko`** — i.e. this is a boot-level fix,
independent of any compartmentalised module.

### General lesson

Redefining a widely used symbol such as `PAGE_KERNEL` has a blast radius far larger than
the subsystem HAKC intends to protect. A narrower change — introducing
`PAGE_KERNEL_HAKC` and applying it only to the allocators HAKC colours — would avoid this
class of problem entirely. That refactor is *not* part of this report.

---

## Reproduction

Every step below is numbered and ends with a check you can run. If a check fails, stop
there — later steps will appear to "not reproduce" for the wrong reason.

### Step 0 — Host requirements

```bash
grep -o '\bmte[0-9]*\b' /proc/cpuinfo | sort -u     # expect: mte, mte3
ls -l /dev/kvm && id | grep -o kvm                  # expect: present, and you are in the group
qemu-system-aarch64 --version
```

* An **ARM64 host reporting FEAT_MTE**, running QEMU with `accel=kvm`. MTE must be real:
  the guest kernel gates the faulting code on `system_supports_mte()`.
* **QEMU with MTE support** (`mte=on` on the `virt` machine). Upstream's
  `PMC-Pass/README.md` says to build QEMU from main; any modern distro QEMU works today.

> **Known limitation, stated honestly:** the same image under `accel=tcg` produced no
> kernel console output at all within 15 minutes, so the TCG path is **untested**, not
> "known broken". If you get TCG to boot this kernel, please update this page.

Install the host tools:

```bash
sudo apt install acpica-tools qemu-efi-aarch64 qemu-system-arm \
                 gcc-aarch64-linux-gnu cpio
```

| Package | Provides |
|---|---|
| `acpica-tools` | `iasl` (compiles the SSDT) |
| `qemu-efi-aarch64` | `/usr/share/AAVMF/AAVMF_CODE.no-secboot.fd`, `AAVMF_VARS.fd` |
| `gcc-aarch64-linux-gnu` | the cross `as` that assembles the MTE instructions |
| `cpio` | builds the ACPI-override archive |

### Step 1 — Get LLVM 11

`libPMCPass.so` is an LLVM-11 plugin and will not load into any other version, so LLVM 11
is mandatory, not a preference.

* Upstream developed on **Ubuntu 20.10**, where `apt install llvm-11 clang-11 lld-11`
  gives you `/usr/lib/llvm-11`. On distributions that still package it, this is by far
  the easiest route.
* On **newer distributions** LLVM 11 is no longer packaged. The apt.llvm.org builds link
  against `libtinfo.so.5`, which recent releases (e.g. Ubuntu 24.04 "noble") no longer
  ship; installing the `libtinfo5` package from an older release (e.g. jammy) fixes it.
  Symlinking `libtinfo.so.6` to `.so.5` does **not** work.
* Otherwise **build it from source**. The setup this report was produced on uses a
  self-built `clang version 11.0.0` (llvm-project commit `176249bd6732`) under a private
  prefix.

```bash
export LLVM_DIR=/usr/lib/llvm-11        # adjust to your install
$LLVM_DIR/bin/clang --version           # must say 11.x
```

### Step 2 — Build the LLVM pass

```bash
git clone https://github.com/mit-ll/HAKC.git
cd HAKC/PMC-Pass
mkdir build && cd build
cmake -DLT_LLVM_INSTALL_DIR=$LLVM_DIR -DPMC_LLVM_VERSION=11.0.0 ..
cmake --build .
cd ../..
```

**Check:** `ls PMC-Pass/build/lib/libPMCPass.so`

### Step 3 — Configure the kernel

```bash
cd MTE-kernel
mkdir -p scripts/pac-mte
ln -sf "$(realpath ../PMC-Pass/build/lib/libPMCPass.so)" scripts/pac-mte/

export BUILD_TYPE=pmc-build
mkdir -p $BUILD_TYPE
cp ../packet-filtering/nftables_kernel_config_mte $BUILD_TYPE/.config

export PATH="$LLVM_DIR/bin:$PATH"       # so plain `clang` is version 11
export M="make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- LLVM=1 CC=clang HOSTCC=clang O=$BUILD_TYPE"

$M olddefconfig
```

**Do not skip `olddefconfig`,** and **do not add `LLVM_IAS=1`** — see
[Build pitfalls](#build-pitfalls) below for what each of those silently breaks.

**Check:**

```bash
grep -E '^CONFIG_(PAC_MTE_COMPART|ARM64_MTE|ACPI|EFI|BLK_DEV_INITRD|ACPI_TABLE_UPGRADE)=y' \
     $BUILD_TYPE/.config
```

All of these must be present:

| Option | Why |
|---|---|
| `CONFIG_PAC_MTE_COMPART=y` | makes `PAGE_KERNEL` tagged — this *is* the bug |
| `CONFIG_ARM64_MTE=y` | `system_supports_mte()` must be true at runtime |
| `CONFIG_ACPI=y`, `CONFIG_EFI=y` | `acpi_os_ioremap()` needs the EFI memory map |
| `CONFIG_BLK_DEV_INITRD=y`, `CONFIG_ACPI_TABLE_UPGRADE=y` | needed to inject the SSDT in step 6 |

`CONFIG_ARM64_PTR_AUTH` is *not* set in the shipped config and is not needed: this bug has
nothing to do with pointer authentication.

### Step 4 — Build the kernel

Build the tree exactly as cloned. No patch, no modification: upstream as-is is what
panics.

```bash
$M LOCALVERSION=$BUILD_TYPE -j"$(nproc)" Image
```

The kernel image is at `$BUILD_TYPE/arch/arm64/boot/Image`.

**Check — the build really is a HAKC build.** This guard matters: the most common way for
this reproduction to fail is a build that silently lost `CONFIG_PAC_MTE_COMPART` and is
therefore an ordinary kernel. Disassemble `__acpi_get_mem_attribute` and look at the
`EFI_MEMORY_WB` branch, the one reached by `tbnz w0, #3`:

```bash
aarch64-linux-gnu-objdump -d --no-show-raw-insn $BUILD_TYPE/arch/arm64/kernel/acpi.o \
  | sed -n '/<__acpi_get_mem_attribute>:/,/ret/p'
```

That branch must build its return value with `orr xN, xM, #0x4`, giving the constant
`0x0068000000000707`. `PTE_ATTRINDX` is bits [4:2], so `(0x707 >> 2) & 7 == 1` ==
`MT_NORMAL_TAGGED` — the tagged memory type that causes the fault, and the same value you
will see in `x4` when it panics.

If that instruction is absent, your build lost `CONFIG_PAC_MTE_COMPART` — go back to
[Build pitfalls](#build-pitfalls).

### Step 5 — Prepare a guest disk and initrd

Follow upstream **`rpi-setup/README.md` -> "Emulate with QEMU"**. Condensed:

```bash
mkdir linux-envs && cd linux-envs
export RPI_IMG=20210413_raspi_4_bullseye.img.xz
wget https://raspi.debian.net/verified/$RPI_IMG     # or the current image from raspi.debian.net

dd if=/dev/null of=disk.img bs=1M seek=10240        # 10 GB
xzcat $RPI_IMG | dd of=disk.img conv=notrunc status=progress

sudo partx -a -v disk.img                           # note the loop device it prints
mkdir -p host-mount && sudo mount /dev/loop0p1 host-mount
cp host-mount/initrd.img-5.10* ./original-initrd.img
sudo umount host-mount && sudo partx -d /dev/loop0
```

Any aarch64 rootfs works — the panic happens in an initcall, long before userspace — so
substitute your own if you have one; only `root=` changes. Root is `/dev/vda2` for the
Debian raspi image above.

Also create the writable UEFI variable store (the firmware will not start without it):

```bash
cp /usr/share/AAVMF/AAVMF_VARS.fd ./my-vars.fd
```

### Step 6 — Find a usable target address in *your* guest

This is the step that decides success, and the address is guest-specific: it depends on the
firmware build and on `-m`. Do not copy the value below without checking.

The address must satisfy **both** conditions:

| Condition | Why |
|---|---|
| inside an EFI descriptor carrying `EFI_MEMORY_WB` | otherwise `acpi_os_ioremap()` never reaches the `default:` branch and never returns `PAGE_KERNEL` |
| the descriptor is **not** usable memory | so `reserve_regions()` calls `memblock_mark_nomap()` and the linear-map alias has no PTE |

Boot once with the **broken** image, the **original** initrd (no SSDT yet — it must boot
cleanly at this point) and `efi=debug` appended, then read the map:

```bash
qemu-system-aarch64 -nographic \
  -machine virt,acpi=on,mte=on,gic-version=3,accel=kvm \
  -cpu max,pauth=on -smp 4 -m 2048 \
  -kernel ../MTE-kernel/$BUILD_TYPE/arch/arm64/boot/Image -initrd ./original-initrd.img \
  -drive if=pflash,format=raw,readonly=on,file=/usr/share/AAVMF/AAVMF_CODE.no-secboot.fd \
  -drive if=pflash,format=raw,file=./my-vars.fd \
  -drive if=none,file=./disk.img,id=vda,format=raw -device virtio-blk-pci,drive=vda \
  -display none -serial mon:stdio \
  -append "console=ttyAMA0 root=/dev/vda2 rw rootwait nokaslr earlycon=pl011,0x09000000 efi=debug" \
  2>&1 | tee efidebug.log

grep 'efi: *0x' efidebug.log
```

Pick a region of a suitable type:

```
efi:   0x0000bc760000-0x0000bc76ffff [ACPI Reclaim|   |...|WB|  ]   <- OK
efi:   0x0000bc7f0000-0x0000bc95ffff [Runtime Data|RUN|...|WB|  ]   <- OK (used below)
efi:   0x000048000000-0x0000b73fffff [Conventional|   |...|WB|  ]   <- NO: PAGE_KERNEL_RO
efi:   0x0000bc770000-0x0000bc7effff [Runtime Code|RUN|...|WB|  ]   <- NO: PAGE_KERNEL_RO
```

`Conventional`, `Loader Code/Data`, `Boot Code/Data` and `Runtime Code` all take the
`PAGE_KERNEL_RO` path in `acpi_os_ioremap()`, which is untagged and will not fault. Use
**ACPI Reclaim**, **ACPI NVS** or **Runtime Data**. Take the *first page* of the region.

### Step 7 — Build the SSDT and the override initrd

The `If` at table scope is evaluated while the table is being loaded, which is what forces
the `SystemMemory` read during namespace load — the same thing AmpereOne's firmware does.

```bash
cat > mterepro.asl <<'EOF'
DefinitionBlock ("", "SSDT", 2, "MTEREP", "MTEREPRO", 0x00000001)
{
    Scope (\)
    {
        Name (S1HB, 0xBC7F0000)          // <-- the address you found in step 6
        Name (HVAL, 0x00)
        OperationRegion (S1OP, SystemMemory, S1HB, 0x04)
        Field (S1OP, AnyAcc, NoLock, Preserve) { HHDR, 32 }
        If ((HHDR != 0x00)) { Store (0x01, HVAL) }
    }
}
EOF
iasl mterepro.asl
```

`-acpitable` is x86-only; on aarch64 QEMU answers `Option not supported for this target`.
Use the kernel's own ACPI table override instead (`CONFIG_ACPI_TABLE_UPGRADE=y`, verified
in step 3):

```bash
rm -rf cpioroot && mkdir -p cpioroot/kernel/firmware/acpi
cp mterepro.aml cpioroot/kernel/firmware/acpi/
(cd cpioroot && find kernel | cpio -H newc --create --quiet > ../acpi_tables.cpio)
cat acpi_tables.cpio original-initrd.img > initrd-mterepro.img   # uncompressed cpio FIRST
```

**Check:** `cpio -t < acpi_tables.cpio` lists `kernel/firmware/acpi/mterepro.aml`.

### Step 8 — Run it

Save as `run-repro.sh` next to `disk.img`:

```bash
#!/bin/bash
# Reproduce the ACPI ioremap MTE panic. Usage: run-repro.sh [-k <Image>]
KERNEL=../MTE-kernel/pmc-build/arch/arm64/boot/Image
[ "$1" = "-k" ] && KERNEL="$2"

qemu-system-aarch64 -nographic \
  -machine virt,acpi=on,mte=on,gic-version=3,accel=kvm \
  -cpu max,pauth=on -smp 4 -m 2048 \
  -kernel "$KERNEL" \
  -initrd ./initrd-mterepro.img \
  -drive if=pflash,format=raw,readonly=on,file=/usr/share/AAVMF/AAVMF_CODE.no-secboot.fd \
  -drive if=pflash,format=raw,file=./my-vars.fd \
  -drive if=none,file=./disk.img,id=vda,format=raw -device virtio-blk-pci,drive=vda \
  -display none -serial mon:stdio \
  -append "console=ttyAMA0 root=/dev/vda2 rw rootwait nokaslr earlycon=pl011,0x09000000"
```

```bash
bash run-repro.sh                    # panics
bash run-repro.sh -k <other Image>   # -k lets you point at another build, e.g. a patched one
```

**Check the table really got installed** — if these lines are missing, the SSDT was not
picked up and a clean boot means nothing:

```
ACPI: SSDT ACPI table found in initrd [kernel/firmware/acpi/mterepro.aml][0x61]
ACPI: Table Upgrade: install [SSDT-MTEREP-MTEREPRO]
```

Then, within a fraction of a second:

```
Unable to handle kernel paging request at virtual address ffff00007c7f0000
  ESR = 0x96000047 ... ISS = 0x00000047     <- DFSC 0x07, translation fault level 3
  pte=0000000000000000                      <- NOMAP page: no linear mapping
pc : mte_clear_page_tags+0x14/0x28
Kernel panic - not syncing: Attempted to kill init!
```

### Reproducing on bare metal instead

No SSDT injection is needed if the platform firmware already performs a `SystemMemory`
operation-region read during ACPI namespace load — booting the kernel from step 4 simply
panics.
This is what happened on AmpereOne. Check your platform with:

```bash
sudo cp /sys/firmware/acpi/tables/{DSDT,SSDT*} . && sudo chown $USER DSDT SSDT*
iasl -d DSDT SSDT*
grep -nE 'OperationRegion.*SystemMemory' *.dsl
```

then confirm the referenced address is not RAM:

```bash
sudo grep -i '<address prefix>' /proc/iomem      # "reserved", not "System RAM"
```

<a name="build-pitfalls"></a>
### Build pitfalls

**Do not add `LLVM_IAS=1`.** clang-11's integrated assembler does not accept the MTE
`stgm`/`ldgm` instructions, so the `ARM64_AS_HAS_MTE` `as-instr` probe fails. That silently
drops `ARM64_MTE` and the entire `PAC_MTE_COMPART` subtree from `.config` (they are
`default y`, but their `depends on` chain is broken). The result compiles and boots
perfectly — because it is not a HAKC kernel at all, and the bug will appear to be
unreproducible. Keep `CROSS_COMPILE=aarch64-linux-gnu-` so GNU `as` handles those
instructions.

Symptoms: `grep PAC_MTE_COMPART $BUILD_TYPE/.config` comes back empty, and
`tr ' ' '\n' < $BUILD_TYPE/arch/arm64/kernel/.acpi.o.cmd | grep march` shows
`-Wa,-march=armv8.4-a` instead of `armv8.5-a+memtag`.

**Do not skip `olddefconfig`.** `CONFIG_ACPI_TABLE_UPGRADE` is `default y` but is *absent*
from the shipped `nftables_kernel_config_mte`, so it only materialises after
`olddefconfig`. Without it the SSDT injection in step 7 silently does nothing: the guest
boots fine and the bug looks unreproducible.

**Do not pass the plugin flags yourself.** `arch/arm64/Makefile` adds
`-Xclang -load -Xclang libPMCPass.so` and `-Wa,-march=armv8.5-a+memtag` on its own when
`CONFIG_PAC_MTE_COMPART=y`. Passing them through `KCFLAGS` fails (`-flegacy-pass-manager`
is not accepted by clang-11) and is unnecessary.

**UEFI is mandatory, and this differs from upstream.** `rpi-setup/README.md` boots QEMU as
`-M virt,mte=on` with no pflash, which is the device-tree path: `efi_enabled(EFI_MEMMAP)`
is false, `acpi_os_ioremap()` returns NULL at its very first line, and the bug can never
trigger. ACPI tables and the EFI memory map both come from firmware, so `acpi=on` plus
AAVMF/EDK II is required.

## Verification of the fix

Same host, same QEMU command line, same injected SSDT, same initrd, same `.config`. The
**only** difference is the two lines in `acpi.c`.

| `acpi.c` | `__acpi_get_mem_attribute` WB branch | SSDT installed | Result |
|---|---|---|---|
| `PAGE_KERNEL` | `orr xN, xM, #0x4` -> `0x...707`, `ATTRINDX(1)` | yes | panic at `mte_clear_page_tags+0x14` |
| `__pgprot(PROT_NORMAL)` | instruction absent -> `0x...703`, `ATTRINDX(0)` | yes | boots to login, zero faults |

To confirm this yourself once the reproduction above panics, apply the two-line patch from
[The fix](#the-fix), rebuild only the kernel image, and re-run the *same* command against
the new build:

```bash
cd MTE-kernel
$M LOCALVERSION=$BUILD_TYPE -j"$(nproc)" Image
cp $BUILD_TYPE/arch/arm64/boot/Image ../Image.FIXED
cd ../linux-envs && bash run-repro.sh -k ../Image.FIXED
```

The SSDT is still installed — check for the `Table Upgrade: install` line — and the guest
now reaches a login prompt.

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
