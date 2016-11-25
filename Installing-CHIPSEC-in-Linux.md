Installation in Linux
-----------------------

Tested on:
 - Linux 3.2.6 x32 (Mint/Ubuntu)
 - Linux 2.6.32 x32 (Ubuntu)
 - Fedora 20 LXDE 64bit

Creating a Live Linux image with CHIPSEC:

1. Download things you will need:
   - Download chipsec
   - liveusb-creator: https://fedorahosted.org/liveusb-creator/
   - desired Linux image (e.g. 64bit Fedora 20 LXDE)
2. Use liveusb-creator to image a USB stick with the desired linux image. Include as much persistent storage as possible.
3. Reboot to USB
4. Update and install necessary packages

   on Fedora: ```#> yum install kernel kernel-devel python python-devel gcc nasm```

   on Debian-based distros (eg. Ubuntu): ```#> apt-get isntall linux-headers-*-all python python-devel gcc```

5. Copy chipsec to the USB stick

### Installing CHIPSEC

##### Install the dependencies

You will need to install or update the following dependencies before installing CHIPSEC:

`yum install kernel kernel-devel-$(uname -r) python python-devel gcc nasm`  
or   
`apt-get install build-essential python-dev python gcc linux-headers-$(uname -r) nasm`

You can use CHIPSEC on a desired Linux distribution or create a live Linux image on a USB flash drive and boot to it. For example, you can use [liveusb-creator](https://fedorahosted.org/liveusb-creator/) to create live Fedora image on a USB drive.

You will also need to install `setuptools` package:

`pip install setuptools`

##### Install latest CHIPSEC release from PyPI repository

`pip install chipsec`

Now you can use these commands from any directory to run CHIPSEC:

`sudo chipsec_main`
`sudo chipsec_util`
`sudo python -m chipsec_main`
`sudo python -m chipsec_util`

##### Manually install CHIPSEC package from latest source code

Clone CHIPSEC Git repository and install it as a package:

`git clone https://github.com/chipsec/chipsec`
`python setup.py install`
`sudo chipsec_main`

To use CHIPSEC _in place_ without installing it:

`python setup.py build_ext -i`
`sudo python chipsec_main.py`

Note. To use CHIPSEC without installing it using `setup.py`, just build kernel module and helper components in place:

`make -C ../drivers/linux`
`cp ../drivers/linux/chipsec.ko ../chipsec/helper/linux/`
`make -C ../chipsec/helper/linux/`

For more information about installing and using CHIPSEC, please read [CHIPSEC manual](https://github.com/chipsec/chipsec/blob/master/chipsec-manual.pdf)