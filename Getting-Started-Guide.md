This guide covers the following topics:

1. HW and SW Requirements.
2. Obtaining source codes.
3. Step-by-step instructions for setting up the software.

***

## HW and SW Requirements

* A 32/64-bit Linux operating system (Intel/AMD architectures are currently supported).
* A modern Linux kernel: suggested Linux 3.0 or higher.
* Kernel headers installed, required to compile modules for your kernel.
* A working gcc compiler, the one used to compile the kernel in use.
* A working g++ compiler, g++-4.7 or higher, required to compile the user-space tools and applications.
* Haskell-platform: to compile user-space tools.
* CMake and make tool.

## Obtaining source codes

You can clone the source codes from the github repository at [https://github.com/pfq/PFQ.git](https://github.com/pfq/PFQ.git).

The _master_ is the stable branch, while the _experimental_ is the branch of the most recent version (possibly untested).

## Step-by-step instructions for setting up the software

1. Compile and install the kernel module.

`cd kernel && make && make install`

2. Compile user-space libraries.

`cd user/C && cmake . && make && make install`

3. Compile user-space tools.

`cd user/test && cmake . && make`

`cd user/tools && cmake . && make`

`cd user/Haskell && make`

