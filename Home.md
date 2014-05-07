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
* Pfq-lang
    * pfq-lang C++11 eDSL.
    * pfq-lang Haskell eDSL.
* Examples
    * pfq-counter
* Accelerated drivers and the pfq-omatic tool
* The irq-affinity tool