When checking for known vulnerabilities, CHIPSEC test modules return standard values that can be interpreted as follows:

| Result  | Meaning  |
|---|---|
| PASSED  | We have detected the **mitigation** to a known vulnerability  |
| FAILED  | We have detected a known **vulnerability**  |
| WARNING  | We have detected something that could be a vulnerability but **manual analysis is required** to confirm. (Inconclusive)  |
| SKIPPED  | N/A because either we did not port the test to this platform or because it does not apply to the system at all  |
| ERROR  | Something went wrong  |


Known vulnerabilities can be mapped to CHIPSEC modules as follows:

| Attack Surface / Vector  | Vulnerability Description  | CHIPSEC Module  | Example  |
|---|---|---|---|
| **Firmware protections in ROM**  |   |   |   |
|   | SMI event configuration is not locked  | common.bios_smi  |   |
|   | SPI flash descriptor is not protected | common.spi_desc  |   |
|   | SPI controller security override is enabled  | common.spi_fdopss  |   |
|   | SPI flash controller is not locked  | common.spi_lock  |   |
|   | Device-specific SPI flash protection is not used | chipsec_util spi write (manual analysis) |   |
|   | SMM BIOS write protection is not correctly used | common.bios_wp |   | 
|   | Flash protected ranges do not protect bios region | common.bios_wp |   | 
|   | BIOS interface is not locked | common.bios_ts |   | 
|   | SMI configuration is not locked (SMI race condition) | common.smi_lock |   | 
| **Runtime protection of SMRAM**  |   |   |   |
|   | Compatability SMRAM is not locked  | common.smm  |   |
|   | SMM cache attack  | common.smrr  |   |
|   | Memory remapping vulnerability in SMM protection  | remap  |   |
|   | DMA protections of SMRAM are not in use  | smm_dma  |   |
|   | Graphics aperture redirection of SMRAM  | chipsec_util memconfig remap  |   |
|   | Memory sinkhole vulnerability  | tools.cpu.sinkhole  |   |
| **Secure/verified boot**  | Incorrect protection of secure boot configuration  |   |   |
|   | Root certificate  | common.bios_wp, common.secureboot.variables  |   |
|   | Key exchange keys and whitelist/blacklist  | common.secureboot.variables  |   |
|   | Controls in setup variable (CSM enable/disable, image verification policies, secure boot enable/disable, clear/restore keys) | chipsec_util uefi var-find Setup  |   |
|   | TE header confusion  | tools.secureboot.te  |   |
|   | UEFI NVRAM is not write protected  | common.bios_wp  |   |
|   | Insecure handling of secure boot disable  | chipsec_util uefi var-list  |   |
| **Persistent firmware configuration**  |   |   |   |
| **Platform hardware configuration**  |   |   |   |
| **Runtime firmware (eg. SMI handlers)**  |   |   |   |
| **Boot time firmware**  |   |   |   |
| **Power state transitions (eg. resume from sleep)**  |   |   |   |
| **Firmware update**  |   |   |   |
| **Network interfaces**  |   |   |   |
| **Misc**  |   |   |   |
