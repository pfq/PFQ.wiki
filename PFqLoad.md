## pfq-load script

`pfq-load` is a Haskell script designed to load PFQ kernel module and related _pfq-omatized_ device drivers. The script allows:

* to choose the algorithm used to distribute IRQ (available algorithms are: naive, round-robin, even, odd, all-in:_core_, comb:_core_).
* to specify the first core used by IRQ affinity.
* to exclude some cores from IRQ affinity.
* to specify the number of hardware queues in use. 
* to set ethtool parameters for each device.

## Command line options

```
pfq-load 4.1

pfq-load [OPTIONS] [ITEM]

Common flags:
  -c --config=FILE      Specify config file (default ~/.pfq.conf)
  -k --kmodule=ITEM     Override the kmodule specified in config file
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

`pfq-load` reads a configuration file, usually stored in ~/pfq.conf.
Such a file specifies the paths where binaries are stored, as well as, the options required to load the kernel modules and setup the optimal configuration.

The following example shows a typical configuration for the **Intel** **ixgbe** device driver.

```
#
# PFQ config file
#

Config
{
    pfq_module   = "/opt/PFQ/kernel/pfq.ko",

    pfq_options  = [ "direct_capture=1", "capture_incoming=0", "batch_len=32", "skb_pool_size=1024" ],

    exclude_core = [],

    irq_affinity = ["naive"],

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
                   flowctrl = No,
                   ethopt   = [("-G", "tx", 768),
                               ("-C", "tx-frames-irq", 1024),
                               ("-C", "rx-usecs", 50)]
               },
               Device
               {
                   devname  = "eth3",
                   devspeed = Just 10000,
                   flowctrl = No,
                   ethopt   = [("-G", "tx", 768),
                               ("-C", "tx-frames-irq", 1024),
                               ("-C", "rx-usecs", 50)]
               }
            ]
        }
    ]
}

```

## Example

Load PFQ and configure the system to use 3 hardware queues:

```
root :: ~ -> pfq-load -q 3
Unloading ixgbe...
-> /sbin/rmmod ixgbe
Unloading pfq...
-> /sbin/rmmod pfq
Loading /opt/PFQ/kernel/pfq.ko...
-> /sbin/insmod /opt/PFQ/kernel/pfq.ko direct_capture=1 capture_incoming=0 prefetch_len=8 recycle_len=16000
Unloading vanilla/standard drivers...
Loading /opt/ixgbe/src/ixgbe.ko...
-> /sbin/insmod /opt/ixgbe/src/ixgbe.ko LRO=0,0 DCA=1,1 AtrSampleRate=0,0 RSS=3,3
Activating eth2...
-> /sbin/ifconfig eth2 up
Disabling flow control for eth2...
-> /sbin/ethtool -A eth2 autoneg off rx off tx off
Setting speed (10000) for eth2...
-> /sbin/ethtool -s eth2 speed 10000 duplex full
Activating eth3...
-> /sbin/ifconfig eth3 up
Disabling flow control for eth3...
-> /sbin/ethtool -A eth3 autoneg off rx off tx off
Setting speed (10000) for eth3...
-> /sbin/ethtool -s eth3 speed 10000 duplex full
Setting irq affinity...
-> irq-affinity -f 0  -a round-robin -m TxRx eth2 eth3
Setting binding for device eth2 (Just TxRx):
   irq 90 -> core 0
   irq 91 -> core 1
   irq 92 -> core 2
Setting binding for device eth3 (Just TxRx):
   irq 94 -> core 3
   irq 95 -> core 4
   irq 96 -> core 5
PFQ ready.
```
