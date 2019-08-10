Once you have built your SD card image, you need to burn it to that SD card.

1. Find your SD card. If you have just plugged it in, the easiest way is to view the logs.

```bash
dmesg | tail
```

or view the different disks on your system.

```bash
fdisk -l
```

2. Use dd (disk destroyer) to copy your image over. I am assuming you have your project in the default location. Replace `/dev/sdx` with the appropriate disk. Ex `/dev/sdb`.

```
cd ~/Documents/poky/build
dd if=tmp/deploy/images/raspberrypi3/rpi-basic-raspberrypi3.rpi-sdimage of=/dev/sdx bs=4M
sync
```

