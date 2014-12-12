### Creating the Live USB

##### 1. Download Dependencies

[CHIPSEC](https://github.com/chipsec/chipsec)

[liveusb-creator](https://fedorahosted.org/liveusb-creator/)

Fedora image (such as [Fedora 20 LXDE 64-bit](http://download.fedoraproject.org/pub/fedora/linux/releases/20/Live/x86_64/Fedora-Live-LXDE-x86_64-20-1.iso))

##### 2. Use liveusb-creator do image a USB stick with the desired image. _Include as much persistent storage as possible._

##### 3. Reboot to USB

##### 4. Update and install necessary packages:

`#> yum install kernel kernel-devel python python-devel gcc nasm`

NOTE: The liveusb-creator image may not boot to the latest version of the kernel. Ensure that the kernel headers for the version actually booted are installed in order to build the chipsec kernel module.

##### 5. Copy CHIPSEC to the USB stick (or install git and `git clone https://github.com/chipsec/chipsec`)

### Installing CHIPSEC

##### 6. Build the Linux driver for running system

`cd source/drivers/linux`

`make`

##### 7. Load the CHIPSEC driver on running system

`cd source/drivers/linux`

`sudo bash run.sh`

##### 8. Run CHIPSEC test modules on running system

`cd source/tool`

`sudo python chipsec_main.py`
