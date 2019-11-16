# Architecture Overview

![CHIPSEC Architecture](https://github.com/chipsec/chipsec/wiki/files/images/architecture.png)

## Modules & Tools  

Implementation of tests or other functionality for chipsec_main  

## Configuration Files  

Provide a human readable abstraction for registers in the system  

## Commands
Implement functionality of chipsec_util  

## HAL  

Useful abstractions for common tasks such as accessing the SPI  

## OS Helpers & Drivers  

Provides a translation layer to convert a common interface to OS specific driver calls  

## CHIPSEC_MAIN Program Flow
1. Select [OS Helpers and Drivers](https://github.com/chipsec/chipsec/wiki/OS-Helpers-and-Drivers)
    1. Load Driver (optional)
1. [Detect Platform](https://github.com/chipsec/chipsec/wiki/Platform-Detection)
1. Load [Configuration Files](https://github.com/chipsec/chipsec/wiki/Configuration-Files)
1. Load Modules
1. Run Loaded Modules
1. Report Results
1. Cleanup

## CHIPSEC_UTIL Program Flow
1. Select [OS Helpers and Drivers](https://github.com/chipsec/chipsec/wiki/OS-Helpers-and-Drivers)
    1. Load Driver (optional)
1. [Detect Platform](https://github.com/chipsec/chipsec/wiki/Platform-Detection)
1. Load [Configuration Files](https://github.com/chipsec/chipsec/wiki/Configuration-Files)
1. Load Utility Commands
1. Run Selected Command
1. Cleanup

