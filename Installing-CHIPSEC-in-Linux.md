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

Installing CHIPSEC:

6. Build Linux driver for CHIPSEC
   - ```#> cd source/drivers/linux ```
   - ```#> make ```
7. Load CHIPSEC driver in running system
   - ```#> cd source/drivers/linux ```
   - ```#> sudo bash run.sh ```
8. Run CHIPSEC
   - ```#> cd source/tool ```
   - ```#> sudo python chipsec_main.py ``` (or ```#> sudo python chipsec_util.py```)

