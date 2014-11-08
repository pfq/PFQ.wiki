## pfq-load script

`pfq-load` is a Haskell script that can be used load PFQ kernel module and related _pfq-omatized_ device drivers.
This script allows:

* to choose the algorithm used to distribute IRQ (from those available).
* to specify the first core used by IRQ affinity.
* to exclude cores from IRQ affinity.
* to specify the number of hardware queues in use. 

## Command line options

```
pfq-load --help
pfq-load 3.7

pfq-load [OPTIONS] [ITEM]

Common flags:
  -c --config=FILE      Specify configuration file (default ~/.pfq.conf)
  -a --algorithm=ITEM   Irq affinity algorithm: naive, round-robin, even,
                        odd, all-in:id, comb:id
  -f --first-core=NUM   First core used for irq affinity
  -e --exclude=CORE     Exclude core from irq affinity
  -q --queues=INT       Specify hardware queues (i.e. Intel RSS)
  -? --help             Display help message
  -V --version          Print version information
     --numeric-version  Print just the version number
```
