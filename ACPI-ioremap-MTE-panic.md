# ACPI ioremap MTE panic

Boot-time panic on AmpereOne with a HAKC kernel. Happens before init starts, with no
module loaded. Two-line fix in `arch/arm64/kernel/acpi.c`.

## Symptom

```
pc : mte_clear_page_tags+0x14/0x28
x4 : 0068000000000707     x3 : 000000001ffef000     x0 : ffff490d9ffef000
Call trace:
 mte_clear_page_tags -> ioremap_pte_range -> ioremap_page_range -> __ioremap
 -> acpi_os_ioremap -> acpi_os_map_memory -> acpi_ex_system_memory_space_handler
 -> ... -> acpi_load_tables -> acpi_init
Kernel panic - not syncing: Attempted to kill init!
```

`x0` is `0xffff490d80000000 + 0x1FFEF000`, i.e. the linear-map alias of `x3`.

## Cause

`pgtable-prot.h:69` redefines `PAGE_KERNEL` as `PROT_NORMAL_TAGGED` whenever
`CONFIG_PAC_MTE_COMPART=y`. `acpi.c:288` and `:374` hand that prot to `ioremap()`:

```
acpi_os_ioremap()  ->  PAGE_KERNEL == PROT_NORMAL_TAGGED   (x4 = 0x...707, ATTRINDX 1)
set_pte_at()       ->  pte_tagged() true  ->  mte_sync_tags()
mte_sync_tags()    ->  mte_clear_page_tags(page_address(pte_page(pte)))
                   ->  stgm xzr, [x0]  ->  fault
```

`0x1FFEF000` is `reserved` in `/proc/iomem`, so `reserve_regions()` marks it NOMAP and it
is never added to the linear map. The address in `x0` is arithmetically correct but has no
PTE, so the `stgm` takes a level-3 translation fault.

`ioremap()` maps memory that is not ordinary RAM, so a tagged memory type is never right
there.

## Where the read comes from

`DSDT.dsl:26-39`, decompiled from `/sys/firmware/acpi/tables/DSDT` with `iasl -d`:

```asl
Scope (_SB)
{
    Name (NSKT, 0x01)
    Name (S1HB, 0x1FFEF000)
    OperationRegion (S1OP, SystemMemory, S1HB, 0x04)
    Field (S1OP, DWordAcc, NoLock, Preserve) { HHDR, 32 }

    If ((HHDR != 0x00)) { NSKT = 0x02 }
}
```

One firmware image serves 1-socket and 2-socket boards, so the socket count is probed at
runtime. The `If` sits at table scope, so it is evaluated while the table is loaded —
which is why the panic lands in `acpi_load_tables`.

## Fix

```diff
--- a/MTE-kernel/arch/arm64/kernel/acpi.c
+++ b/MTE-kernel/arch/arm64/kernel/acpi.c
@@ -285,7 +285,7 @@ pgprot_t __acpi_get_mem_attribute(phys_addr_t addr)
 	if (attr & EFI_MEMORY_WB)
-		return PAGE_KERNEL;
+		return __pgprot(PROT_NORMAL);
@@ -371,7 +371,7 @@ void __iomem *acpi_os_ioremap(acpi_physical_address phys, acpi_size size)
 		default:
 			if (region->attribute & EFI_MEMORY_WB)
-				prot = PAGE_KERNEL;
+				prot = __pgprot(PROT_NORMAL);
```

`ATTRINDX(0)` makes `pte_tagged()` false, so `set_pte_at()` skips the MTE path entirely.

Carried as `5aa2638ad`.

## Notes

- Present in upstream `mit-ll/HAKC` (`9ca2da72f`) and every fork.
- Not related to `EVAL_CODEGEN`, PMC-Pass instrumentation, or any compartmentalised
  module. The faulting code is plain arch/arm64.
- The original NDSS'22 platform was a Raspberry Pi 4, which boots from device tree and has
  no ACPI at all, so this path was never exercised there.
- Reproduced in QEMU by injecting an equivalent SSDT through the initrd; the same SSDT on a
  fixed kernel boots clean. Full recipe:
  [Bug report: ACPI ioremap panic in mte_clear_page_tags](https://github.com/haohao-brian/HAKC/wiki/Bug-report-ACPI-ioremap-panic-in-mte_clear_page_tags)
