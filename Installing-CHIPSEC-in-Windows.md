Installation in Windows
====================================================================

CHIPSEC supports Windows, Linux, and UEFI shell. Circumstances surrounding the  target platform may change
which of these environments is most appropriate. When running CHIPSEC as part of a corporate IT management
infrastructure, Windows may be preferred. However, sometimes it may be preferable to assess the platform
security without interfering with the normal operating system. In these instances, CHIPSEC may be run from
a bootable USB thumb drive - either a Live Linux image or a UEFI shell.


Windows
-----------------------

Supports the following client versions:
 - Windows 8 x86 and AMD64
 - Windows 7 x86 and AMD64
 - Windows XP (support discontinued)

Supports the following server versions:
 - Windows Server 2012 x86 and AMD64
 - Windows Server 2008 x86 and AMD64


1. Install Python (http://www.python.org/download/)
   - Tested on 2.7.x and Python 2.6.x
   - E.g. Python 2.7.6 (http://www.python.org/download/releases/2.7.6/)

2. Install additional packages for installed Python release (in any order)
   - (REQUIRED) pywin32: for Windows API support (http://sourceforge.net/projects/pywin32/)
   - (OPTIONAL) WConio : if you need colored console output (http://newcenturycomputers.net/projects/wconio.html)
   - (OPTIONAL) py2exe : if you need to build chipsec executables (http://www.py2exe.org/)
   Note: packages have to match Python platform (e.g. AMD64 package on Python AMD64) 

3. Build chipsec Windows driver (skip this step if you already have chipsec_hlpr.sys driver binary for your version of Windows)
   See instructions in <CHIPSEC_PATH>\\source\\drivers\\win7\\readme

4. Copy chipsec driver (chipsec_hlpr.sys) to proper path in CHIPSEC
   <CHIPSEC_PATH>\\source\\tool\\chipsec\\helper\\win\\win7_<platform.machine> where <platform.machine> is "x86" or "amd64"
   (Default path is <CHIPSEC_PATH>\\source\\tool\\chipsec\\helper\\win\\win7_amd64)

5. Turn off kernel driver signature checks 

   Windows 8 64-bit (with Secure Boot enabled) / Windows Server 2012 64-bit (with Secure Boot enabled):
   - In CMD shell: shutdown /r /t 0 /o
   - Navigate: Troubleshooting > Advanced Settings > Startup Options > Reboot
   - After reset choose F7 "Disable driver signature checks"
   OR
   - Disable Secure Boot in the BIOS setup screen then disable driver signature checks as in Windows 8 with Secure Boot disabled

   Windows 7 64-bit (AMD64) / Windows Server 2008 64-bit (AMD64) / Windows 8 (with Secure Boot disabled) / Windows Server 2012 (with Secure Boot disabled)):
   - Boot in Test mode (allows self-signed certificates)
     * Start CMD.EXE as Adminstrator
     * BcdEdit /set TESTSIGNING ON
     * Reboot
     If doesn't work, run these additional commands:
     * BcdEdit /set noIntegrityChecks ON
     * BcdEdit /set loadoptions DDISABLE_INTEGRITY_CHECKS
   OR
   - Press F8 when booting Windows and choose "No driver signatures enforcement" option to turn off driver signature checks at all


5. Notes on loading chipsec kernel driver:
   - On Windows 7, launch CMD.EXE as Administrator
   - CHIPSEC will attempt to automatically register and start its service (load driver) or call existing if it's already started.
   - (OPTIONAL) You can manually register and start the service/driver. Follow below instructions before running CHIPSEC
     then run it with "--exists" command-line option. CHIPSEC will not attempt to start the driver but will call already running driver.

To start the service (in cmd.exe)
     
```
sc create chipsec binpath="<PATH_TO_CHIPSEC_DIR>\\chipsec\\win\\<YOUR_PLATFORM>\\chipsec_hlpr.sys" type= kernel DisplayName="Chipsec driver"
sc start chipsec
```


Then to stop/delete service: 

```
sc stop chipsec
sc delete chipsec
```
OR
* Open Device Manager
* Right click on computer name > "Add legacy hardware"
* Next > "Install the hardware that I manually select from the list (Advanced)"
* Next > Choose "System devices"
* Next > "Have Disk"
* Select chipsec.inf
