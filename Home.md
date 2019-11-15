# CHIPSEC

CHIPSEC is a framework for analyzing platform level security of hardware, devices, system firmware, low-level protection mechanisms, and the configuration of various platform components.

It contains a set of modules, including simple tests for hardware protections and correct configuration, tests for vulnerabilities in firmware and platform components, security assessment and fuzzing tools for various platform devices and interfaces, and tools acquiring critical firmware and device artifacts.

CHIPSEC can run on *Windows*, *Linux*, *Mac OS* and *UEFI shell*. Mac OS support is Beta.

**WARNING**
     
    Chipsec should only be used on test systems! 
    
    It should not be installed/deployed on production end-user systems.

    There are multiple reasons for that:

    1. Chipsec kernel drivers provide direct access to hardware resources to
    user-mode applications (for example, access to physical memory). When installed on
    production systems this could allow malware to access privileged hardware resources.

    2. The driver is distributed as source code. In order to load it on Operating System
    which requires kernel drivers to be signed (for example, 64 bit versions of
    Microsoft Windows 7 and higher), it is necessary to enable TestSigning (or equivalent)
    mode and sign the driver executable with test signature. Enabling TestSigning
    (or equivalent) mode turns off an important OS kernel protection and should not be done
    on production systems.

    3. Due to the nature of access to hardware, if any chipsec module issues incorrect access
    to hardware resources, Operating System can hang or panic.

## Installation
CHIPSEC supports Windows, Linux, Mac OS X, DAL and UEFI shell. Circumstances surrounding the target platform may change which of these environments is most appropriate. 

[Windows Installation](https://github.com/chipsec/chipsec/wiki/Installing-CHIPSEC-in-Windows)

[DAL Windows Installation](https://github.com/chipsec/chipsec/wiki/Installing-CHIPSEC-in-DAL-Windows)

[Linux Installation](https://github.com/chipsec/chipsec/wiki/Installing-CHIPSEC-in-Linux)

[MacOS Installation](https://github.com/chipsec/chipsec/wiki/Installing-CHIPSEC-in-MacOS)

[UEFI Shell Installation](https://github.com/chipsec/chipsec/wiki/Creating-a-Bootable-USB-drive-with-UEFI-Shell)

## Using CHIPSEC
CHIPSEC should be launched as Administrator/root  

CHIPSEC will automatically attempt to create and start its service, including load its kernel-mode driver.  If CHIPSEC service is already running then it will attempt to connect to the existing service.

Use `--no-driver` command-line option to skip loading the kernel module.  This option will only work for certain commands or modules.

[Running Chipsec](https://github.com/chipsec/chipsec/wiki/Running-in-Shell)  

## Module & Command Development  
[Architecture Overview](https://github.com/chipsec/chipsec/wiki/Architecture-Overview)  

[Configuration Files](https://github.com/chipsec/chipsec/wiki/Configuration-Files)  

[Common Interfaces](https://github.com/chipsec/chipsec/wiki/Common-Interfaces)

[OS Helpers and Drivers](https://github.com/chipsec/chipsec/wiki/OS-Helpers-and-Drivers)

[Utility Commands](https://github.com/chipsec/chipsec/wiki/Utility-Commands)

[Modules: Tests and Tools](https://github.com/chipsec/chipsec/wiki/Modules)

## Training
[Creating CHIPSEC Modules & Commands](files/training/OSFC_2018_CHIPSEC_Workshop.pdf)

[BSidesPDX 2018 Workshop](https://github.com/chipsec/chipsec/wiki/BSidesPDX-2018-Workshop)

## Community Meetings
Community meetings are held [quarterly](https://github.com/chipsec/chipsec/wiki/Quarterly-Community-Meetings).

## Future Initiatives
[Reorganize Module Directory Structure](https://github.com/chipsec/chipsec/wiki/Reorganize-Module-Directory-Structure)

## Platform Security Assessment 

[Platform Firmware Security Assessment with CHIPSEC - CanSecWest 2014](https://cansecwest.com/slides/2014/Platform%20Firmware%20Security%20Assessment%20wCHIPSEC-csw14-final.pdf)

[Vulnerabilities and CHIPSEC Modules](https://github.com/chipsec/chipsec/wiki/Vulnerabilities-and-CHIPSEC-Modules)
