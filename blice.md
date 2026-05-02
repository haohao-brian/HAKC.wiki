### Step 1) ssh server
```c
ssh blice@194.45.36.141
```
### Step 2)
compile kernel and get `arch/arm64/boot/Image` 
```c
cd ~/HAKC/MTE-kernel

make -j"$(nproc)" \
  LLVM=1 LLVM_IAS=1 \
  KCFLAGS="-march=armv8.5-a+pauth+memtag -flegacy-pass-manager -Xclang -load -Xclang $(realpath scripts/pac-mte/libPMCPass.so)" \
  Image

make -j"$(nproc)" \
  LLVM=1 LLVM_IAS=1 \
  KCFLAGS="-march=armv8.5-a+pauth+memtag -flegacy-pass-manager -Xclang -load -Xclang $(realpath scripts/pac-mte/libPMCPass.so)" \
  M=net/ipv6 modules
```
### Step 3)
copy ipv6.ko into shared folder so you can still access it when you enter VM later.
```c
cp /home/blice/HAKC/MTE-kernel/net/ipv6/ipv6.ko /home/blice/shared/
```

### Step 4)
start qemu and login VM (username is `root` and no password)
```c
qemu-system-aarch64 \
  -nographic \
  -machine virt,mte=on,gic-version=3,virtualization=on \
  -m 4096 \
  -cpu cortex-a710,pauth=on \
  -smp 4 \
  -kernel /home/blice/HAKC/MTE-kernel/arch/arm64/boot/Image \
  -drive if=none,file=/home/blice/make-image-output.img,id=vda,cache=none,format=raw \
  -device virtio-blk-pci,drive=vda \
  -display none \
  -serial mon:stdio \
  -fsdev local,id=fsdev0,path=/home/blice/shared,security_model=none \
  -device virtio-9p-pci,fsdev=fsdev0,mount_tag=hostshare \
  -append "console=ttyAMA0 root=/dev/vda rw earlycon=pl011,0x09000000 initcall_debug rcupdate.rcu_cpu_stall_timeout=20 log_buf_len=16M nokaslr"
```

### Step 5)
If you see something like below, then you boot a VM and you are already inside VM. Congrats.
```c
Ubuntu 22.04.5 LTS ubuntu ttyAMA0

ubuntu login: 
```
### Step 6)
Access to the ipv6.ko file and insmod it.
```c
mkdir -p /mnt/hostshare
mount -t 9p -o trans=virtio,version=9p2000.L hostshare /mnt/hostshare
cd /mnt/hostshare
insmod ipv6.ko
```

### Step 7) 
remember to poweroff when you want to exit a VM
```c
sudo systemctl disable --now snapd.service snapd.socket snapd.seeded.service
sudo systemctl mask snapd.service snapd.socket snapd.seeded.service
sudo systemctl stop 'snap-*.mount'
sudo systemctl mask 'snap-*.mount'

sudo rm -rf /snap /var/snap /var/lib/snapd /var/cache/snapd

printf 'nameserver 1.1.1.1\nnameserver 8.8.8.8\n' > /etc/resolv.conf
apt update

poweroff
```
