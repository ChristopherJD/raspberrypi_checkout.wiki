After building an image, it is useful to ensure that your programs and configurations are part of the root filesystem. This information is a reproduction of this [post](https://askubuntu.com/questions/445979/how-to-mount-sd-card-image-created-with-dd).

1. Navigate to your poky project's build directory where the deployed images are stored. I am assuming you left your project default workspace to be `/home/$USER/Documents/poky`.

	```bash
	cd /home/christopher/Documents/poky/build/tmp/deploy/images/raspberrypi3/
	```
	
1. View the partitions of the created SD card image to determine the offset we need to mount to.

	```bash
	fdisk -u -l rpi-basic-raspberrypi3.rpi-sdimg
	```

	```
	Example Output:

	Disk rpi-basic-raspberrypi3.rpi-sdimg: 612 MiB, 641728512 bytes, 1253376 sectors
	Units: sectors of 1 * 512 = 512 bytes
	Sector size (logical/physical): 512 bytes / 512 bytes
	I/O size (minimum/optimal): 512 bytes / 512 bytes
	Disklabel type: dos
	Disk identifier: 0x004c8d07

	Device                            Boot Start     End Sectors  Size Id Type
	rpi-basic-raspberrypi3.rpi-sdimg1 *     8192   90111   81920   40M  c W95 FAT32 
	rpi-basic-raspberrypi3.rpi-sdimg2      90112 1253375 1163264  568M 83 Linux
	```

	The above output shows that sectors are of 512 bytes given by the line `Units: sectors of 1 * 512 = 512 bytes`. We are interested in mounting the Linux partition at 90112. We can calculate the following offset to mount to 512 * 90112 = 46137344.

1. Create a temporary directory and mount the file system.

	> You may need sudo permissions to mount

	```bash
	mkdir rpi_partition2
	mount -o loop,offset=46137344 rpi-basic-raspberrypi3.rpi-sdimg rpi_partition2/
	```

1. You can now explore the filesystem that will be burned to the SD card :)

	```bash
	cd rpi_partition2
	```
