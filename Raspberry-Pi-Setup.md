## Port MTE-kernel into SD card

### step 1: go to MTE-kernel
```python
cd ~/HAKC/MTE-kernel

export BUILD_TYPE=-exp-build
export O=../out-rpi
```
### step 2: clean and remake .config
```
make ARCH=arm64 mrproper

make O="$O" ARCH=arm64 LLVM=1 LLVM_IAS=1 \                                                                                       
  CROSS_COMPILE=aarch64-linux-gnu- CLANG_TRIPLE=aarch64-linux-gnu- \
  LOCALVERSION="$BUILD_TYPE" bcm2711_defconfig

make O="$O" ARCH=arm64 LLVM=1 LLVM_IAS=1 \                                                                                       
  CROSS_COMPILE=aarch64-linux-gnu- CLANG_TRIPLE=aarch64-linux-gnu- \
  LOCALVERSION="$BUILD_TYPE" bcm2711_defconfig
```
### step3: .config abjust
```
CONFIG_PAC_MTE_COMPART=y
CONFIG_PAC_MTE_COMPART_ALLOW_FAILED=n
CONFIG_PAC_MTE_COMPART_SIGN_PTR=y
CONFIG_PAC_MTE_COMPART_IPV6=y
CONFIG_PAC_MTE_COMPART_NF_TABLES=y
CONFIG_PAC_MTE_EVAL_CODEGEN=y
CONFIG_IPV6=m
CONFIG_DEBUG_INFO_SPLIT=y
```

### step4: build, compile and make Image.gz
```python
make O="$O" ARCH=arm64 LLVM=1 LLVM_IAS=1 \                                                                                       
  CROSS_COMPILE=aarch64-linux-gnu- CLANG_TRIPLE=aarch64-linux-gnu- \
  LOCALVERSION="$BUILD_TYPE" -j"$(nproc)" Image.gz modules dtbs

# Image.gz is the file raspberry pi 4 needs
ls -lh "$O/arch/arm64/boot/c"

# copy Image.gz into SD card and name it exp-build.img
sudo cp ./Image.gz /media/parallels/RASPIFIRM/exp-build.img
```

## Port ipv6.ko driver into SD card
NOTE: You don't need to follow these steps, ipv6.ko could be any where inside sd card as long as it could be found and insmod.
```python
cd ~/HAKC/MTE-kernel
ls -lh "$O/net/ipv6/ipv6.ko"

KVER="5.10.0-20-arm64"   # 換成你 Pi 上 uname -r 的輸出

# copy ipv6.ko into SD card
sudo cp ./ipv6.ko /media/parallels/RASPIROOT/lib/modules/$KVER/kernel/net/ipv6/ipv6.ko

# insmod ipv6.ko inside raspberry pi
```