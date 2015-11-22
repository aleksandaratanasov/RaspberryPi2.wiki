## Resizing the image on a PC ##
I have seen multiple tutorials on the Internet about how people add free space to their images but none looked easy enough and not extremely tedious to execute.

    redbaron@debian:~/RASPBERRY_PI_SETUP$ sudo fdisk -lu 2015-09-24-raspbian-jessie.img

    Disk 2015-09-24-raspbian-jessie.img: 6 GiB, 6472859648 bytes, 12642304 sectors
    Units: sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disklabel type: dos
    Disk identifier: 0xba2edfb9

    Device                          Boot  Start     End Sectors Size Id Type
    2015-09-24-raspbian-jessie.img1        8192  122879  114688  56M  c W95 FAT32 (LBA)
    2015-09-24-raspbian-jessie.img2      122880 8447999 8325120   4G 83 Linux

Now we can call `dd` to do some low-level magic. Two things are important here for you to remember: *the tool requires `sudo` and also it can basically damage the data on our storage device if we use it incorrectly*. The following command attaches 2GB to the end of your image:

    redbaron@debian:~/RASPBERRY_PI_SETUP$ sudo dd if=/dev/zero bs=1M count=2048 >> 2015-09-24-raspbian-jessie.img
    2048+0 records in
    2048+0 records out
    2147483648 bytes (2.1 GB) copied, 27.5931 s, 77.8 MB/s

What `dd` does here is expand the image. The additional space is unformatted so if we call `fdisk`:

    redbaron@debian:~/RASPBERRY_PI_SETUP$ sudo fdisk -lu 2015-09-24-raspbian-jessie.img

    Disk 2015-09-24-raspbian-jessie.img: 8 GiB, 8620343296 bytes, 16836608 sectors
    Units: sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disklabel type: dos
    Disk identifier: 0xba2edfb9

    Device                          Boot  Start     End Sectors Size Id Type
    2015-09-24-raspbian-jessie.img1        8192  122879  114688  56M  c W95 FAT32 (LBA)
    2015-09-24-raspbian-jessie.img2      122880 8447999 8325120   4G 83 Linux

we see two things - the image has a new size (`8 GiB, 8620343296 bytes, 16836608 sectors`) however the second (last) partition is still the same size. At this point we are done. Or are we? Instead of using `raspi-config` to expand the second parition we can actually mount the image on our PC and do this there.

### Expanding the formatted space in the image on a PC ###

TODO

Source: https://wiki.debian.org/RaspberryPi/qemu-user-static 

## Resizing manually - Increasing the root parition

The problem with `raspi-config` is that when you use its resizing feature it expands the root partition for as much free space as you have.

*Example:* If you have just installed your image on a 16GB SD card you will have less then 2GB of occupied and 14GB of free space. If you use `raspi-config` the second (root) partition will expand and swallow up those 14GB.

This might be a good idea if you want to have the whole free space added to your root partition at the beginning. However this has a few shortcomings:

**Pros:**
* A tool that works out-of-the-box and is already preinstalled on Raspbian

**Cons:**
* No space left for partitioning your SD card in a fashion that suits you
* Backing up the SD card

Especially the second is quite problematic (will get to this in the next section). The other way of resizing things (one of many actually depending on the tool you are using!) is using `fdisk`.

Source: http://raspberrypi.stackexchange.com/questions/499/how-can-i-resize-my-root-partition

TODO

## Backing up

The instructions for writing the Rasbian (or another distro) image to the SD card can be directly taken from the [the official Raspberry Pi documentation](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md). However there are two ways of backing up the contents on your SD card using the `dd` command.

###  `dd` and manually copying files

### `dd` and making a full copy

TODO

### Copy only written data

TODO

**Pros:**
* You don't copy the "extra empty" space. This might not sound as something extraordinary when you copy the data from the SD card to your hard disk or SSD but you will notice a HUGE difference the other way around. After all it does make a difference if you have to copy 4GB instead of 16GB to an SD car

**Cons:**
* Requires calculations of how much you actually want to copy. An easy workaround here is to round up the numbers. For example if you have 1.7GB of actual data on the SD card you can simply create a 2GB image.

### Compressing your image file
The final step is to compress the created image. As we have seen when we download an archive containing an image file (Rasbian's or for another distro) it is several times smaller then the image it stores. For Rasbian we have an archive of approx. 500MB with the actual image being approx. 1.6GB. For Ubuntu's ARM version the difference is even greater - approx. 150MB versus 1.75GB! If you want to keep multiple backups it is a wise decision to compress the backed up SD cards.

The large difference between a compressed and decompressed image file lies in the nature of most of the files in it - text, text aaand...text again. Of course there are also binaries but most of Linux is basically a set of tools and a lot of configuration files. And you might know text and compression go pretty well together. We can use whatever compression algorithm you want/have on your RPi2. For me usually *gzip* with *tar* (hence the *tar.gz* extension) works perfectly fine in most situations and this one here is no exception.

###References and further information:
* [Ultimate `tar` command tutorial with 10 practical examples](http://www.thegeekstuff.com/2010/04/unix-tar-command-examples)