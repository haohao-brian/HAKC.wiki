### Step 1) ssh server
```c
ssh alice@194.45.36.141
```
### Step 2)
compile kernel and get `arch/arm64/boot/Image`
```c
make -j"$(nproc)" \
  LLVM=1 LLVM_IAS=1 \
  KCFLAGS="-march=armv8.5-a+pauth+memtag -flegacy-pass-manager -Xclang -load -Xclang $(realpath scripts/pac-mte/libPMCPass.so)" \
  Image
```
### Step 3)
start qemu and login VM (username is `root` and no password)
```c
qemu-system-aarch64 \
  -nographic \
  -machine virt,mte=on,gic-version=3,virtualization=on \
  -m 4096 \
  -cpu cortex-a710,pauth=on \
  -smp 4 \
  -kernel /home/alice/HAKC/MTE-kernel/arch/arm64/boot/Image \
  -drive if=none,file=/home/alice/make-image-output.img,id=vda,cache=none,format=raw \
  -device virtio-blk-pci,drive=vda \
  -display none \
  -serial mon:stdio \
  -append "console=ttyAMA0 root=/dev/vda rw earlycon=pl011,0x09000000 initcall_debug rcupdate.rcu_cpu_stall_timeout=20 log_buf_len=16M nokaslr"
```