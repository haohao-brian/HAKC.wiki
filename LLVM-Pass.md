## Setup Steps

Configure and Build the LLVM Pass
First, build the HAKC LLVM pass that will be used to instrument the kernel source code.


```bash
cd PMC-Pass
mkdir build && cd build
cmake -DLT_LLVM_INSTALL_DIR=/home/elice/opt/llvm-11 -DPMC_LLVM_VERSION=11.0.0 ..
cmake --build .
```
```bash
cd MTE-kernel
mkdir scripts/pac-mte
ln -s $(realpath ../PMC-Pass/build/lib/libPMCPass.so) scripts/pac-mte
```

```bash
make O=build-codegenN defconfig
```

```bash
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- LLVM=1   CC="$LLVM/clang" LD="$LLVM/ld.lld" AR="$LLVM/llvm-ar" NM="$LLVM/llvm-nm" OBJCOPY="$LLVM/llvm-objcopy" OBJDUMP="$LLVM/llvm-objdump" READELF="$LLVM/llvm-readelf"   STRIP="$LLVM/llvm-strip" HOSTCC="$LLVM/clang" HOSTCXX="$LLVM/clang++"   O=build-codegenN LOCALVERSION=codegenN -j"$(nproc)"
```