```python
cd ~/HAKC/MTE-kernel

export BUILD_TYPE=-exp-build
export O=../out-rpi

make ARCH=arm64 mrproper

make O="$O" ARCH=arm64 LLVM=1 LLVM_IAS=1 \                                                                                       ─╯
  CROSS_COMPILE=aarch64-linux-gnu- CLANG_TRIPLE=aarch64-linux-gnu- \
  LOCALVERSION="$BUILD_TYPE" bcm2711_defconfig

make O="$O" ARCH=arm64 LLVM=1 LLVM_IAS=1 \                                                                                       ─╯
  CROSS_COMPILE=aarch64-linux-gnu- CLANG_TRIPLE=aarch64-linux-gnu- \
  LOCALVERSION="$BUILD_TYPE" bcm2711_defconfig

make O="$O" ARCH=arm64 LLVM=1 LLVM_IAS=1 \                                                                                       ─╯
  CROSS_COMPILE=aarch64-linux-gnu- CLANG_TRIPLE=aarch64-linux-gnu- \
  LOCALVERSION="$BUILD_TYPE" -j"$(nproc)" Image.gz modules dtbs

# Image.gz is the file raspberry pi 4 needs
ls -lh "$O/arch/arm64/boot/Image.gz"

# copy it into SD card
sudo cp -v /tmp/Image.gz /media/parallels/RASPIFIRM/exp-build.img
```