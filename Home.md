# PFQ

PFQ is a network monitoring framework designed for the Linux kernel that allows efficient
packet capture, in-kernel aggregation, functional processing and packet steering
across sockets.

PFQ is highly optimized for multi-core architecture, as well as for network
devices equipped with multiple hardware queues. It works with any device
driver (the ones shipped with the Linux Kernel) and provides a script (pfq-omatic) designed to obtain accelerated versions of the drivers away from their source codes.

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