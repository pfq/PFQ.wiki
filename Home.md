![pfq-logo](http://pfq.github.io/PFQ/images/pfq-io.png)

PFQ is a functional networking framework designed for the Linux operating system that allows efficient packet capture/transmission, in-kernel functional processing and packet steering across sockets/end-points.

PFQ is highly optimized for multi-core architecture, as well as for network devices equipped with multiple hardware queues. It works with _any_ device driver (i.e. binaries shipped with the Linux Kernel) and provides a script that produces accelerated versions starting from their source codes ([pfq-omatic](https://github.com/pfq/PFQ/wiki/PFqOmatic)).

Before you start using PFQ, please read the [Getting Started Guide](https://github.com/pfq/PFQ/wiki/Getting-Started-Guide)

***

### Table of contents

Kernel space

* [PFQ Kernel Module](https://github.com/pfq/PFQ/wiki/PFQ-Kernel-Module)

User space libraries v4.x

* API
    * [C Library](http://pfq.github.io/PFQ/v4.x/api/c/html/index.html)
    * [C++11 Library](http://pfq.github.io/PFQ/v4.x/api/cpp/html/index.html)
    * [Haskell Library](http://pfq.github.io/PFQ/v4.x/api/haskell/index.html)

* PFQ/lang
    * [eDSL for C++11](http://pfq.github.io/PFQ/v4.x/lang/cpp/html/index.html)
    * [eDLS for Haskell](http://pfq.github.io/PFQ/v4.x/lang/haskell/index.html)

User space libraries v5.x

* API
    * [C Library](http://pfq.github.io/PFQ/v5.x/api/c/html/index.html)
    * [C++11 Library](http://pfq.github.io/PFQ/v5.x/api/cpp/html/index.html)
    * [Haskell Library](http://pfq.github.io/PFQ/v5.x/api/haskell/index.html)

* PFQ/lang
    * [eDSL for C++11](http://pfq.github.io/PFQ/v5.x/lang/cpp/html/index.html)
    * [eDLS for Haskell](http://pfq.github.io/PFQ/v5.x/lang/haskell/index.html)

Examples

* pfq-counter

Tools

* [pfq-omatic](https://github.com/pfq/PFQ/wiki/PFqOmatic)
* [pfq-load](https://github.com/pfq/PFQ/wiki/PFqLoad)
* irq-affinity
* pfqd

Performance

* [Intel IXGBE 10-20G] (https://github.com/pfq/PFQ/wiki/Intel-IXGBE-10-20G)
* [Intel I40e 40G] (https://github.com/pfq/PFQ/wiki/Intel-I40e-40G)

[Release Note](https://github.com/pfq/PFQ/wiki/Release-Notes)