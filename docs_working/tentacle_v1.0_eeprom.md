# Using eeprom configuration for the usb hub

| CFG_SEL[1] | CFG_SEL[0] (SCL) | Description |
| - | - | - |
| 0 | 0 | Default |
| 0 | 1 | SMBus slave |
| 1 | 0 | Default, but bus powered |
| 1 | 1 | I2C master |

## Problem: Initial boot

`CFG_SEL[1]` is 0 due to 100k pulldown.  
`CFG_SEL[0] (SCL)` is 1 as I2C uses a pullup.

In this configuration, the hub expects a SMBus init-sequence.  
As a consequence, it hangs forever and is never visible to the PC.

## Bootstrap

`CFG_SEL[1]` is 0 due to 100k pulldown.  
`CFG_SEL[0] (SCL)` is 1 as I2C uses a pullup. BUT NOW MANUALLY PULLED TO GND.

In this configuration, the hub enumerates correctly, but as it expects bus power:

```bash
[69340.156888] usb 3-6: new high-speed USB device number 41 using xhci_hcd
[69340.279952] usb 3-6: New USB device found, idVendor=0424, idProduct=2514, bcdDevice= b.b3
[69340.279967] usb 3-6: New USB device strings: Mfr=0, Product=0, SerialNumber=0
[69340.282397] hub 3-6:1.0: USB hub found
[69340.282541] hub 3-6:1.0: 4 ports detected
[69341.177853] usb 3-6.1: new full-speed USB device number 43 using xhci_hcd
[69341.264443] usb 3-6.1: New USB device found, idVendor=2e8a, idProduct=0003, bcdDevice= 1.00
[69341.264460] usb 3-6.1: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[69341.264464] usb 3-6.1: Product: RP2 Boot
[69341.264511] usb 3-6.1: Manufacturer: Raspberry Pi
[69341.264513] usb 3-6.1: SerialNumber: E0C9125B0D9B
[69341.264988] usb 3-6.1: rejected 1 configuration due to insufficient available bus power
[69341.264996] usb 3-6.1: no configuration chosen from 1 choice
```

The limitiation may be overridden using

```bash
echo 1 | sudo tee /sys/bus/usb/devices/3-6.1/bConfigurationValue
```

```bash
[76614.615021] usb 3-6.1: new config #1 exceeds power limit by 400mA
[76614.626747] usb-storage 3-6.1:1.0: USB Mass Storage device detected
[76614.627911] scsi host0: usb-storage 3-6.1:1.0
[76615.670929] scsi 0:0:0:0: Direct-Access     RPI      RP2              3    PQ: 0 ANSI: 2
[76615.671783] sd 0:0:0:0: Attached scsi generic sg0 type 0
[76615.675356] sd 0:0:0:0: [sda] 262144 512-byte logical blocks: (134 MB/128 MiB)
[76615.676419] sd 0:0:0:0: [sda] Write Protect is off
[76615.676429] sd 0:0:0:0: [sda] Mode Sense: 03 00 00 00
[76615.677811] sd 0:0:0:0: [sda] No Caching mode page found
[76615.677820] sd 0:0:0:0: [sda] Assuming drive cache: write through
[76615.722780]  sda: sda1
[76615.723135] sd 0:0:0:0: [sda] Attached SCSI removable disk
```
