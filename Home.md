# PFQ

PFQ is a multi-language network monitoring framework designed for the Linux Kernel 3.x. It is highly optimized for multi-core processors, as well as for network devices equipped with multiple hardware queues (i.e. Intel 82599 10G).

PFQ consists in a Linux Kernel module and user-space libraries, for the C, C++11 and Haskell languages.

It works with vanilla drivers and provides a script (pfq-omatic) designed to obtain accelerated versions of the drivers away from their source codes.

Before you start using PFQ, please read the [Getting Started Guide](https://github.com/pfq/PFQ/wiki/Getting-Started-Guide)

***

### Table of contents

Kernel space

* The kernel module

User space

* Libraries
    * C library (API)
    * C++11 library (API)
    * Haskell library (API) 

Pfq-lang

* pfq-lang eDSL (C++11/14)
* pfq-lang eDLS (Haskell)

Examples

* pfq-counter

Tools

* Accelerated drivers and the pfq-omatic
* The irq-affinity

[Release Note](https://github.com/pfq/PFQ/wiki/Release-Notes)