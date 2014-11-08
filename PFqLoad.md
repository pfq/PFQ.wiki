## pfq-load script

`pfq-load` is a Haskell script that can be used load PFQ kernel module and related _pfq-omatized_ device drivers.
This script allows:

* to choose the algorithm used to distribute IRQ (available algorithms are: naive, round-robin, even, odd, all-in:_core_, comb:_core_).
* to specify the first core used by IRQ affinity.
* to exclude cores from IRQ affinity.
* to specify the number of hardware queues in use. 

## Command line options

```
# pfq-load --help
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

## Config file

`pfq-load` takes a configuration file, usually stored in ~/pfq.conf.
Such a file specifies the paths where binaries are stored, as well as, the options required to load the kernel modules and setup the optimal configuration.

The following example shows a typical configuration for the **Intel** **ixgbe** device driver.

```
#
# PFQ config file
#

Config
{
    pfq_module   = "/opt/PFQ/kernel/pfq.ko",

    pfq_options  = [ "direct_capture=1", "capture_incoming=0", "prefetch_len=8", "recycle_len=16000" ],

    exclude_core = [],

    irq_affinity = "round-robin",

    drivers =
    [
        Driver
        {
            drvmod  = "/opt/ixgbe/src/ixgbe.ko",
            drvopt  = [ "LRO=0,0", "DCA=1,1", "AtrSampleRate=0,0" ],

            devices =
            [
               Device
               {
                   devname  = "eth2",
                   devspeed = Just 10000,
                   flowctrl = No
               },
               Device
               {
                   devname  = "eth3",
                   devspeed = Just 10000,
                   flowctrl = No
               }
            ]
        }
    ]
}
```