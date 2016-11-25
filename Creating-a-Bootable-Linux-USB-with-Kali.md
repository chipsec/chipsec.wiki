### Creating the Kali Live USB

[Download Kali linux](https://www.kali.org/downloads/) and install to a USB 

### Installing CHIPSEC

##### Install the dependencies

`apt-get install python python-devel gcc nasm linux-headers-[version]-all`

NOTE: Install the linux headers for the currently running version of the Linux kernel. You can determine this with `uname -r`

`pip install setuptools`

### Installing CHIPSEC

##### Install latest CHIPSEC release from PyPI repository

`pip install chipsec`

##### Install CHIPSEC package from latest source code

Copy CHIPSEC to the USB drive (or install `git`)

`git clone https://github.com/chipsec/chipsec`

`python setup.py install`

##### Run CHIPSEC

`sudo chipsec_main`

or

`sudo chipsec_util`

For more information about installing and using CHIPSEC, please read https://github.com/chipsec/chipsec/blob/master/chipsec-manual.pdf