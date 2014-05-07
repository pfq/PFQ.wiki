# PFQ

PFQ is a network monitoring framework designed for the Linux kernel that allows efficient packet capture, in-kernel aggregation, functional processing and packet steering across sockets.

PFQ is highly optimized for multi-core architecture, as well as for network devices equipped with multiple hardware queues. It works with any device driver (the ones shipped with the Linux Kernel) and provides a script designed to obtain accelerated versions of the drivers away from their source codes.

Before you start using PFQ, please read the [Getting Started Guide](https://github.com/pfq/PFQ/wiki/Getting-Started-Guide)

***

### Table of contents

Kernel space

* The kernel module

User space

* Libraries (API)
    * [C Library](http://pfq.github.io/PFQ/api/C/html/index.html)
    * [C++11 Library](http://pfq.github.io/PFQ/api/C++/html/index.html)
    * [Haskell Library](http://pfq.github.io/PFQ/api/Haskell/html/index.html)

Q-lang

* Q-lang eDSL for C++11/14
* Q-lang eDLS for Haskell

Examples

* pfq-counter

Tools

* Accelerated drivers and the pfq-omatic
* The irq-affinity

[Release Note](https://github.com/pfq/PFQ/wiki/Release-Notes)