

Configure and Build the LLVM Pass
First, build the HAKC LLVM pass that will be used to instrument the kernel source code.


```bash
cd PMC-Pass
mkdir build && cd build
cmake -DLT_LLVM_INSTALL_DIR=/home/elice/opt/llvm-11 -DPMC_LLVM_VERSION=11.1.0 ..
cmake --build .
```