This guide covers the following topics:

1. What is PFQ.
2. HW and SW Requirements.
3. Obtaining source codes.
4. Satisfy library dependencies.
5. Build the software.
6. Software components. 

***

## What is PFQ

PFQ is a multi-language network monitoring framework designed for the Linux Kernel 3.x. It is highly optimized for multi-core processors, as well as for network devices equipped with multiple hardware queues (i.e. Intel 82599 10G).

PFQ consists in a Linux Kernel module and user-space libraries, for the C, C++11/14 and Haskell languages.

## HW and SW Requirements

* A 32/64-bit Linux operating system (Intel/AMD architectures are currently supported).
* Linux kernel 3.0 or higher.
* Kernel headers, required to compile modules for your kernel.
* A gcc compiler, the one used to compile the kernel in use.
* A g++ compiler (g++-4.7, clang-3.3, or higher), required to compile user-space tools and applications.
* Haskell-platform: to compile user-space tools.
* CMake and make.

## Obtaining Source Codes

You can clone the source codes from the github repository with The following line:
 
`git clone https://github.com/pfq/PFQ.git`

_master_ is the stable branch, while _experimental_ is the branch of the most recent version (possibly untested).

## Satisfy Library Dependencies

Before installing the framework, ensure the following Haskell libraries are installed:

* filepath
* directory
* unix
* process
* daemons
* network
* cmdargs
* hslogger
* ansi-terminal
* storable-tuple
* storablevector
* data-default
* semigroups
* mtl
* regex-posix
* bytestring
* split

You can use the cabal tool to install them. More information on cabal are available at: [https://www.haskell.org/cabal/download.html](https://www.haskell.org/cabal/download.html).

We suggest to update cabal to the most recent version with:

`cabal install cabal-install`

Please ensure you have ~/cabal/bin in your PATH.

The following command installs the required libraries:

```
cabal install filepath directory unix process daemons network cmdargs hslogger ansi-terminal storable-tuple storablevector data-default semigroups mtl regex-posix bytestring split
```

## Build the software

From the base directory launch the following command:

`runhaskell Build.hs install`

The command will configure, build and install the PFQ framework satisfying the dependencies and the correct order of build of the various components. 

Alternatively, you can specify the list of components you want to build from the command line. The following command shows the list of targets available:

`runhaskell Build.hs show`

Example:

`runhaskell Build.hs install pfq.ko pfqd`

## Software Components

The following components are currently part of the framework:

* pfq.ko
* pfq-clib
* pfq-cpplib
* pfq-haskell-lib
* irq-affinity
* pfq-counters
* pfq-omatic
* pfq-load
* pfqd
* test
* tool
 
