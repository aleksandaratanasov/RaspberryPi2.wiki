## Resizing manually - Increasing the root parition

The problem with **raspi-config** is that when you use its resizing feature it expands the root partition for as much free space as you have.

*Example:* If you have just installed your image on a 16GB SD card you will have less then 2GB of occupied and 14GB of free space. If you use **raspi-config** the second (root) partition will expand and swallow up those 14GB.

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

The instructions for writing the Rasbian (or another distro) image to the SD card can be directly taken from the [the official Raspberry Pi documentation](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md). However there are two ways of backing up the contents on your SD card using the `dd` command:

### Manually copying files

### Fully copy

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