![pfq-logo](http://pfq.github.io/PFQ/images/pfq-logo.png)

# PFQ

PFQ is a network monitoring framework designed for the Linux kernel that allows efficient packet capture, in-kernel aggregation, functional processing and packet steering across sockets.

PFQ is highly optimized for multi-core architecture, as well as for network devices equipped with multiple hardware queues. It works with any device driver (the ones shipped with the Linux Kernel) and provides a script designed to obtain accelerated versions of the drivers away from their source codes.

Before you start using PFQ, please read the [Getting Started Guide](https://github.com/pfq/PFQ/wiki/Getting-Started-Guide)

***

### Table of contents

Kernel space

* [PFQ Kernel Module](https://github.com/pfq/PFQ/wiki/PFQ-Kernel-Module)

User space

* [Libraries](https://github.com/pfq/PFQ/wiki/PFQ-Libraries)

* API
    * [C Library](http://pfq.github.io/PFQ/api/c/html/index.html)
    * [C++11 Library](http://pfq.github.io/PFQ/api/cpp/html/index.html)
    * [Haskell Library](http://pfq.github.io/PFQ/api/haskell/index.html)

Q-lang

* eDSL for C++11/14
* eDLS for Haskell

Examples

* pfq-counter

Tools

* Accelerated drivers and the pfq-omatic
* The irq-affinity

[Release Note](https://github.com/pfq/PFQ/wiki/Release-Notes)