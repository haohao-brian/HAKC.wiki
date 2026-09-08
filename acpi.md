```diff
chunhao@sslab-ampereone:~/HAKC/MTE-kernel$ git show 5aa2638ad | tee
commit 5aa2638ade61a6eee3fcf42f09da636b9eace10e
Author: chunhao <chunhao@sslab-ampereone.sslab.lan>
Date:   Mon Aug 31 03:50:10 2026 +0000

    arm64/hakc: percpu-transfer core infra + acpi PROT_NORMAL
    
    get_percpu_info discriminator, mte_transfer_percpu raw-base return, hakc_safe_ptr
    masking, __acpi_get_mem_attribute PROT_NORMAL. Boots without loading ipv6.ko.

diff --git a/MTE-kernel/arch/arm64/kernel/acpi.c b/MTE-kernel/arch/arm64/kernel/acpi.c
index 52badb8f5..abfb9b28f 100644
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
+				prot =  __pgprot(PROT_NORMAL);
 			else if (region->attribute & EFI_MEMORY_WT)
 				prot = __pgprot(PROT_NORMAL_WT);
 			else if (region->attribute & EFI_MEMORY_WC)

```