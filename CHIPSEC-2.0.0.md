# Changes
## Rework xml configuration to allow device/IP granularity opposed to monolithic files
* Remove Common.xml
* Parent xml files based upon an identifiable characteristic (remain CPU VID/DID, PCH VID/DID for time being)
* Parent xml files will point to child xml files for IP/devices
* Child xml files are can be mapped to any parent xml as long as configuration matches

## Add register scoping
* Registers will now be referred to by VenderID.Device.Register.(Field)
* Allows registers to avoid naming collisions such as when BILD is with ESPI and SPI device
* Allows tests to be written to cover multiple devices with the same register. Such as PCIe registers.

## Multi-bus support added to modules
* Modules will be changes to use multi-bus reads opposed to single register reads

## CHIPSEC will throw an error if the register is not available
* CONSISTENCY_CHECKING flag within chipset.py will be enabled by default
