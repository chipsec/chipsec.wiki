# Changes
## Rework configuration loading
* Initialization of the Chipset class creates necessary variables
* init function
  * start helper
  * get cpuid
  * enumerate pci configuration
  * load xml configuration based upon results from pci enumeration and cpuid
  * initialize hal components

## Rework xml configuration to allow device/IP granularity
* Moving to a parent/child xml configuration
  * Parent xml files will be within cfg/VID directory
  * Parent xml files will contain an info section with device ids to match enumerated device ids
  * Parent xml files will contain pci, msr, memory, mm_msgbus, msgbus, and io sections
    * each field within a section will contain high level access information and a pointer to a child configuration file
    * i.e:  

             <pci>

                 <device name="HOSTCTL" bus="0" dev="0x00" fun="0" config="HOSTCTL.hostctl2.xml"/>

             </pci>
  * Parent xml files can be mapped to multiple child xml files
  * Child xml files will be located within the cfg/VID/Device directories
  * Child xml files load registers, controls, locks, io bars, and mmio bars
  * Child xml files are can be mapped to any parent xml as long as configuration matches
* Registers are identified by VID.Device.RegisterName
* Fields are identified by VID.Device.RegisterName.FieldName

## Add register scoping
* Registers will now be referred to by VenderID.Device.RegisterName.(FieldName)
* Allows registers to avoid naming collisions such as when BILD is with ESPI and SPI device
* Modules will be written to cover multiple devices with the same register. Such as PCIe registers. (TODO)

## Multi-bus support added to modules
* Modules will be written to use multi-bus functions opposed to single register functions (TODO)

## CHIPSEC will throw an error if the register is not available
* CONSISTENCY_CHECKING flag within chipset.py will be enabled by default

## Logging changed to be more tightly integrated with Python logging
* log_verbose, log_debug, log_hal apis added
* remove log_*_check apis

## Native mode split from Linux driver
* User can specify via the command line whether to use chipsec driver or native support

## lib directory created (TODO)
* hal will only be used for functionality that needs chipset or helper class calls
* lib will be for functionality that does not directly need chipset or helper class calls

## HAL functions will need to be separated per VID (TODO)
* The change of registers layout and differences in HAL routines cause the need for HAL objects per VID to be created

## Optional configuration loading (TODO)
* There may be instances when custom registers conflict with default registers
* Would like to add functionality which will allow optional loading of the custom registers for use within chipsec_util 

## Modify compression/decompression algorithms to use python libraries
* created a tianocompress library for python3
* brotli is within pip
* lzma is builtin to python3
* refactored the code to use hal functionality for compression/decompression