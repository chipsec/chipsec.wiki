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
| **Secure/verified boot**  |   |   |   |
| **Persistent firmware configuration**  |   |   |   |
| **Platform hardware configuration**  |   |   |   |
| **Runtime firmware (eg. SMI handlers)**  |   |   |   |
| **Boot time firmware**  |   |   |   |
| **Power state transitions (eg. resume from sleep)**  |   |   |   |
| **Firmware update**  |   |   |   |
| **Network interfaces**  |   |   |   |
| **Misc**  |   |   |   |
