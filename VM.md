# CSIE 5310 Assignment 1 (Due on 4/9 23:59)

The first assignment is based on [KVM for Armv8](https://dl.acm.org/doi/10.1145/2541940.2541946). You will first boot the KVM host on an Armv8 hardware emulated by QEMU, then run a virtual machine on the KVM host. Finally, you will dive into the KVM source code and see _CPU virtualization_ in action, then use your shiny new environment to test it out.

## 0\. Late submission policy:

* 1 pt deduction for late submissions within a day (before 4/10 23:59)
* 2 pts deduction for late submissions within 2 days (before 4/11 23:59)
* zero points for submissions delayed by more than 2 days.

## 1\. Before you start

* You should prepare a working Ubuntu environment, which you are allowed to install any software packages as you wished. We recommend installing Ubuntu on a VM (on VMWare workstation/fusion or parallel), or on a bare-metal machine (laptop or lab server) that you have full control. The tutorial provided as follows is based on Ubuntu 22.04 LTS. Please make sure to have at least 50GB free storage in your Ubuntu environment.
* Download the attachment `vm_hw1_files.zip` from NTU Cool into your Ubuntu host. There are 3 files used in this assignment:
  * `run-kvm.sh`
  * `run-guest.sh`
  * `hw1_module.c`
  * `Makefile`
  * `test.c`
  

## 2\. Running KVM

### Compile QEMU

To set up the environment for testing, first clone QEMU from the repo and checkout to version v7.0.0:

```
# git clone https://gitlab.com/qemu-project/qemu.git
# cd qemu/
# git checkout tags/v7.0.0
```

Then configure and compile qemu from the source. You may run into some errors when you do the `configure` command, this is normally because you have missing packages. Google will be your friend for addressing the errors.

```
# cd qemu
# ./configure --target-list=aarch64-softmmu --disable-werror
# make -j4 (-j is to compile in parallel)
# sudo make install
```

### Compile Linux/KVM host

Chances are that you are running Ubuntu on an x86 machine, so you will need a cross-compiler to compile the KVM binaries for your Arm based machine. To install the cross-compiler for Arm on your Ubuntu machine, you could `apt install` the `gcc-aarch64-linux-gnu` package.

Once you have QEMU installed, do the following to clone the mainline 5.15 KVM source code.

```
# git clone --depth 1 --branch v5.15 https://github.com/torvalds/linux.git
# cd linux
```

At line 2113 in `arch/arm64/kvm/arm.c` of your Linux kernel source. Put the following to print a message:

```
printk("this is my KVM [Your student ID]\n");
```

Next, compile your KVM host:

```
# make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- defconfig
# make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j4
```

### Create virtual disk image

To boot your KVM host, you will need to create a virtual disk image to store its file system.

First, download Ubuntu 20.04's file system binaries here: <https://cloud-images.ubuntu.com/releases/focal/release/ubuntu-20.04-server-cloudimg-arm64-root.tar.xz>

You can then follow the instructions below to create an Ubuntu 20.04 virtual disk image:

```
# qemu-img create -f raw cloud.img 25g
# mkfs.ext4 cloud.img
# mount cloud.img /mnt
# tar xvf ./ubuntu-20.04-server-cloudimg-arm64-root.tar.xz -C /mnt
# sync
# sudo touch /mnt/etc/cloud/cloud-init.disabled
```

Next, open `/mnt/etc/passwd`, and update the first line to the following to disable root login password.

```
root::0:0:root:/root:/bin/bash
```

Finally, unmount the file system image from your Ubuntu host.

```
# umount /mnt
```

### Run KVM host

After the compilation of the Linux kernel source for your KVM host is complete, it is now time to test your newly compiled Linux/KVM binary. You can use the virtual disk image `cloud.img` that you just created above.
We provide you the script `run-kvm.sh` for this.

```
# ./run-kvm.sh -k $PATH_TO_KVM_HOST_IMAGE -i $PATH_TO_YOUR_cloud.img
```

Assuming you put your Linux/KVM source in `/home/ubuntu/`, your `PATH_TO_KVM_HOST_IMAGE` is equal to:

```
/home/ubuntu/arch/arm64/boot/Image
```

Your newly compiled binary for Linux/KVM should be now running. The output you observe is from the virtual serial port.

### Configure ssh

You can then login to the machine as a root user without a password. You will have to do the following at the first time when you login to the KVM host to configure `ssh` for your machine:

```
# dpkg-reconfigure openssh-server
```

You need to reconfigure `ssh` to enable root login, modify `/etc/ssh/sshd_config`'s `#PermitRootLogin ..` to `PermitRootLogin yes`. You will also need to set up the `ssh` key authentication for your root user by doing the following on your Ubuntu host:

```
# ssh-keygen
```

Then you should create a new file `/root/.ssh/authorized_keys` in the KVM host, then copy your Ubuntu host's public key (from `~/.ssh/id_rsa.pub`) and paste to `/root/.ssh/authorized_keys`.

### Connect to KVM host via ssh

Furthermore, `run-kvm.sh` supports port forwarding from the host (running Ubuntu), so you can `ssh` to your KVM host from your Ubuntu environment. To enable `ssh`, do the following in your VM's (running KVM host) shell:

```
# dhclient
```

Then open another terminal session on your Ubuntu host, and do the following to `ssh` to the KVM host:

```
# ssh root@localhost -p 2222
```

Once you are in, do the following and check if you see the print message that you added:

```
# dmesg
```

## 3\. Run VM on KVM

The next step is to run a VM on your KVM host. 

### Compile QEMU to run within KVM

You will need to follow the steps in Compile QEMU to compile QEMU again on your KVM host. You will notice that the QEMU compilation will take a lot more time (30 minutes to an hour, or even longer).

> Note that you **cannot** reuse the QEMU built previously, because chances are that QEMU was built to run on an x86 machine, but now we want to build it to run on an ARM machine.

### Create virtual disk image (again)

In the Ubuntu host, follow the steps above to create another virtual disk image, but shrink its size to \~2g for it to fit inside `cloud.img`. Then `scp` the new disk image into KVM host.

```
# scp -P 2222 cloud_inner.img root@localhost:/root
```

### Prepare VM kernel image

Simply reuse the kernel image built previously and `scp` it into the KVM host. The kernel image is reusable because it was cross-compiled in the first place.

```
# scp -P 2222 $PATH_TO_LINUX/arch/arm64/boot/Image root@localhost:/root
```

### Prepare script

`scp` `run-guest.sh` into KVM host as well:

```
# scp -P 2222 $PATH_TO_FILES/run-guest.sh root@localhost:/root
```

### Run VM on KVM

The script `run-guest.sh` is almost the same as `run-kvm.sh`, except that it uses a smaller RAM in the virtual machine and sets the `enable-kvm` flag in QEMU run on KVM. If the flag is not set, QEMU will run the VM using binary translation.

Similarly, you need to specify the path of the guest kernel image and a virtual disk image. The command looks like the following:

```
# ./run-guest.sh -k PATH_TO_KERNEL_IMAGE -i PATH_TO_YOUR_disk.img
```

Finally, you should be able to log in to your VM.

## 4\. Implement a mechanism that allows the guest program to set its host CPU affinity.

A task (process/thread)'s CPU affinity refers to its binding to specific CPU cores. Instead of the OS freely scheduling it on any core, affinity restricts execution to a chosen set of CPUs. This can help improve cache performance, reduce context switching, or control how workloads are distributed across cores.

In this assignment, you need to implement a kernel module (see the Kernel Module section) and modify KVM to enable the guest VM to pin its vCPU to a specified CPU by CPU ID. The goal is for you to derive a mechanism yourself to trigger the pinning. You can implement it any way that you like as long as it works. The file `test.c` makes system calls to the kernel module and allows you to test your implementation.

> Hint: In Linux, there is a task_struct structure that stores thread/process informations including task affinity

## 5\. Experiment and evaluation

You will also need to design a simple experiment to prove that you successfully pinned the guest vCPU to the host CPU.

## 6\. Kernel Module

The kernel module provides an interface for user-space programs to issue system calls against a [device file node](https://en.wikipedia.org/wiki/Device_file#:~:text=Device%20files%20usually%20provide%20simple,modern%20Windows%20for%20backwards%20compatibility.).

The kernel module should create a `/dev/hw1_module` device node. User-space processes can then use `open()`, `read()`, and `write()` on this device node to perform operations.

* We are only using 8 bits since our host should runs fewer than 8 CPUs.
* When a guest program writes an 8-bit (cpumask) value to `/dev/hw1_module`, the module should send the 8-bit cpumask that it wants to be pin on to kvm.
* When a guest program `read()` from `/dev/hw1_module`, the module should get the current cpumask the vcpu uses from the host and sent it to the process. For example, if the cpumask is `01001100`, it returns 50 to the user program.
 

We provide a kernel module template (`hw1_module.c`) and a `Makefile` for you. You can extend the kernel module template. To compile the module, place the `Makefile` and `hw1_module.c` in the same directory on the machine where you compiled the kernel, and execute the following command.
> ```
> make KDIR=/PATH/TO/kernel-source ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-
> ```

Alternatively, you can craft your kernel module to implement the required features.

In either case (extend `hw1_module.c` or build your own), make sure to **submit the module's source code and the respective `Makefile`.** (see below).
 Feel free to modify these files to implement the module.



## 7\. Homework submission

You should submit the assignment via NTU Cool.

You are required to provide:

- writeup.pdf
- hw1_module.c
- patch for KVM host
- other files, if any

### Grading criteria

#### testing (6 pts total)

We will test your device and kernel module with the following setup:
1. Run the patched software for the KVM environment.
2. Launch a VM on the KVM host. (If you modified QEMU, we will use your modified QEMU to launch the guest.)
3. Compile your kernel module and install it on the VM.

You will receive full points if your device and kernel module implementation are correct.

You will receive zero points if your patch fails to apply or your implementation fails to compile. You must properly manage resources (e.g., free allocated memory) and handle errors.


The file `test.c` makes system calls to the kernel module, allowing you to test the pinning feature.





#### Writeup (4 pts total)

For the writeup there will be 2 parts. 

In the first part, give detailed instructions on how to build and run your implementation, and explain the concept of your design, including how you communicate with KVM and how you pin and obtain the CPU.

In the second part. You will also need to explain how you did your experiments, including your instructions and how to reproduce them. If you have any codes, also submit them on NTU COOL.

#### Submission to NTU Cool

For the patch, go to the root of your Linux source, then use

```
# git diff > file_name.patch
```

to generate a patch and name it `[Student-ID]_hw1.patch`. For example, if your student number is r01234567, then your file name should be `r01234567_hw1.patch`.

For example, if your student number is r01234567, then your folder name should be `r01234567_hw1`.  The folder structure should be the same as follows.

```
[Student-ID]_hw1 
|---- write-up.pdf
|---- kernel_module
|     |---- Makefile
|     └---- CODE_FOR_YOUR_KERNEL_MODULE
|---- [Student-ID]_hw1_kernel.patch
└---- [Student-ID]_hw1_* (other files, for example, your code for the experiment if needed)

```

Then, compress the folder into `[Student-ID]_hw1.zip` and submit it to NTU Cool.
