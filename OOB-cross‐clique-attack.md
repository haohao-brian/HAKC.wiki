## OOB cross‐clique attack
<div align="center">
<img width="700" alt="image" src="https://github.com/user-attachments/assets/4c875c14-d54a-4cfb-a99e-2810653daa1e" />
</div>

Figure 1 is a demo of how HAKC defends a cross-clique OOB attack by using color-mismatch. hakc_check_data_access() is inserted right before all the load and store instructions of a HAKC-driver (e.g. ipv6.ko, nf_tables.ko). The hakc_check_data_access() will check whether the color of the certain physical address matches the color of the clique, which the load/store live inside.

Since HAKC using color mismatch to detect memory attack. That said, the more compartmentalized (“colorful”) the driver is, the safer it becomes. However, OOB attack is constrainted inside a single clique.

## Arbitrary syscall
The HAKC's author said:
```
In line with other kernel security mechanisms, we assume that an attacker does not have root access, and thus cannot
modify kernel modules. However, they can take arbitrary actions in attempt to compromise a victim kernel module, 
including making arbitrary system calls or having peripherals send arbitrary data.
```

The input data of any function, no matter static helper, EXPORT_SYMBOL(), inline function and local function are all guarded by check_hakc_data_access inside ipv6.ko. However, for those function unconditionally resigning and recoloring the input data (e.g. `hakc_transfer_to_clique` and `hakc_sign_pointer_with_color` at the beginning), these function might unconsciously dealing with the malicious input data (read/write these malicious data).
