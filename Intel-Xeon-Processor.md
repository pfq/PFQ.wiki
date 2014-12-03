# Description 

In this page we report the performance of PFQ running on top of an Intel Xeon processor.

## Processor features

Xeon X5650, 6 cores @2.66Ghz, 16GB RM, NIC Intel 10G 82599.

## Software configuration

* To properly enable DCA, load _ioatdma_ kernel module first. 

* The device driver used is the Intel ixgbe-3.22.2, compiled through [pfq-omatic](https://github.com/pfq/PFQ/wiki/PFqOmatic).

* The PFQ kernel module has been configured and loaded with the following config file:

```
# ~/.pfq.conf 

Config
{
    pfq_module   = "/opt/PFQ/kernel/pfq.ko",

    pfq_options  = [ "direct_capture=1", "capture_incoming=0", "batch_len=32", "recycle_len=256" ],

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

## Test Single Thread

* traffic generated: 60 bytes long UDP packets (+ethernet CRC), at 14.8Mpps
* capture tool: user/tool/pfq-counter

  RSS    |     setup      |         command line            |   capture (Mpps) 
---------|----------------|---------------------------------|-----------------
   1     | pfq-load -q1   | pfq-counters -c 64 -t 0.5.eth2  |     5.72 Mpps
   2     | pfq-load -q2   | pfq-counters -c 64 -t 0.5.eth2  |    10.6 Mpps
   3     | pfq-load -q3   | pfq-counters -c 64 -t 0.5.eth2  |    14.8 Mpps
   4     | pfq-load -q4   | pfq-counters -c 64 -t 0.5.eth2  |    14.8 Mpps

