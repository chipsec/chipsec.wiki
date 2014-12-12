### Creating the Kali Live USB

[Download Kali linux](https://www.kali.org/downloads/) and install to a USB 

### Installing CHIPSEC

##### Install the dependencies

`apt-get install python python-devel gcc nasm linux-headers-[version]-all`

NOTE: Install the linux headers for the currently running version of the linux kernel. You can determine this with `uname -r`


##### Copy CHIPSEC to the USB stick (or install git and `git clone https://github.com/chipsec/chipsec`)

### Installing CHIPSEC

##### Build the Linux driver for running system

`cd source/drivers/linux`

`make`

##### Load the CHIPSEC driver on running system

`cd source/drivers/linux`

`sudo bash run.sh`

##### Run CHIPSEC test modules on running system

`cd source/tool`

`sudo python chipsec_main.py`
