**NOT FOR LINUX**.
This is for **FreeBSD 12.2-RELEASE/armv6** foundation-official "RPI-B" sd card image on **Raspberry Pi B+** (Raspberry Pi 1 B+).
May not applicable to pre-12.

I'm not sure but it seems that DS1307 VCC requires 5V (not 3.3V) when the battery cell is connected to VBAT. Check the datasheet.

I would like to show my greatest appreciation to Phishfry's [this post](https://forums.freebsd.org/threads/rtc-on-raspberrypi3.63448/) in 2017

# Put ds1307.dtbo in /boot/msdos/overlays/
```
root@:~ # fetch -o /boot/msdos/overlays https://github.com/seiyo/freebsd-rpi-b-ds1307/raw/main/ds1307.dtbo
...
```

## Or make your own from .dtso
```
root@:~ # dtc -O dtb -o /boot/msdos/overlays/ds1307.dtbo -b 0 -@ /boot/msdos/overlays/ds1307.dtso
```

# And activate them in /boot/msdos/config.txt
```
...
dtparam=i2c_arm=on
dtoverlay=ds1307
```
`dtparam=i2c` and `dtparam=i2c_arm=on` are same. See [https://github.com/raspberrypi/firmware/blob/master/boot/overlays/README](https://github.com/raspberrypi/firmware/blob/master/boot/overlays/README).

# Then reboot
```
root@:~ # dmesg
...
ds13070: <Dallas DS1307 RTC> at addr 0xd0 on iicbus0
ds13070: registered as a time-of-day clock, resolution 1.000000s
...
```
`ds1307_load="YES"` line on loader.conf(5) is not necessary.