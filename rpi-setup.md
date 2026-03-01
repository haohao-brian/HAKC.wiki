
```c

export BUILD_TYPE=-exp-build

make O=out ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- LLVM=1 CC=clang HOSTCC=clang \ 
  LOCALVERSION=-$BUILD_TYPE defconfig


sudo make -C . O=out \                                                               
  ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- LLVM=1 CC=clang HOSTCC=clang \
  LOCALVERSION=-$BUILD_TYPE \
  INSTALL_MOD_PATH=/media/user/RASPIROOT \
  modules_install

make O=out ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- LLVM=1 CC=clang HOSTCC=clang \  
  LOCALVERSION=-$BUILD_TYPE -j"$(nproc)" Image.gz modules dtbs

sudo cp out/arch/arm64/boot/Image.gz /media/user/RASPIFIRM/exp-build.img

```