### Building a Bootable USB drive with UEFI Shell

##### Download the [UDK from Tianocore](http://sourceforge.net/apps/mediawiki/tianocore/index.php?title=UDK2010)

##### Follow the instructions in `DuetPkg/ReadMe.txt` to create a bootable USB with UEFI Shell (DUET)

### Installing CHIPSEC

##### Extract the contents of `__install__/UEFI/chipsec_uefi_[x64|i586|IA32].zip` to the USB drive, as appropriate.

This will create a /efi/Tools directory with Python.efi and /efi/StdLib with subdirectories for dependencies.

##### Copy the contents of CHIPSEC (source/tool) to the USB drive.

##### Reboot to the USB drive (this will boot to UEFI shell).

##### Run CHIPSEC in UEFI Shell:

`fs0:`

`cd source/tool`

`python chipsec_main.py`
