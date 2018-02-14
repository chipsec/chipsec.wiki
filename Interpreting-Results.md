### DRAFT (work in progress) 

In order to improve usability, we are reviewing and improving the messages and meaning of information returned by CHIPSEC. 

### Results

Currently, the SKIPPED return value is ambiguous. The proposed **new** definition of the return values is listed below:

| Result  | Meaning  |
|---|---|
| PASSED  | We have detected the **mitigation** to a known vulnerability  |
| FAILED  | We have detected a known **vulnerability**  |
| WARNING  | We have detected something that could be a vulnerability but **manual analysis is required** to confirm. (Inconclusive)  |
| SKIPPED_NOT_IMPLEMENTED  | CHIPSEC currently has not implemented support for this test on this platform. |
| SKIPPED_NOT_APPLICABLE | The issue checked by this module is not applicable to this platform. This result can be ignored. |
| ERROR  | Something went wrong in the execution of CHIPSEC |


### Automated Tests
Each test module can log additional messaging in addition to the return value. In an effort to standardize and improve the clarity of this messaging, the mapping of result and messages is defined below:

| Test | PASSED Message | FAILED Message | WARNING Message | Notes
|---|---|---|---|---|
| memconfig | All memory map registers seem to be locked down | Not all memory map registers are locked down | N/A | |
| remap | Memory Remap is configured correctly and locked | Memory Remap is not properly configured/locked. Remaping attack may be possible. | N/A | |
| smm_dma| TSEG is properly configured. SMRAM is protected from DMA attacks. | "TSEG is properly configured, but the configuration is not locked." or  "TSEG is not properly configured. Portions of SMRAM may be vulnerable to DMA attacks" | TSEG is properly configured but can't determine if it covers entire SMRAM | |
| common.bios_kbrd_buffer | PASSED | FAILED | WARNING | notes |
| common.bios_smi | PASSED | FAILED | WARNING | notes |
| common.bios_ts | PASSED | FAILED | WARNING | notes |
| common.bios_wp | PASSED | FAILED | WARNING | notes |
| common.ia32cfg | PASSED | FAILED | WARNING | notes |
| common.rtclock | PASSED | FAILED | WARNING | notes |
| common.smm | PASSED | FAILED | WARNING | notes |
| common.smrr | PASSED | FAILED | WARNING | notes |
| common.spi_access | PASSED | FAILED | WARNING | notes |
| common.spi_desc | PASSED | FAILED | WARNING | notes |
| common.spi_fdopss | PASSED | FAILED | WARNING | notes |
| common.spi_lock | PASSED | FAILED | WARNING | notes |
| common.cpu.spectre_v2 | PASSED | FAILED | WARNING | notes |
| common.secureboot.variables | PASSED | FAILED | WARNING | notes |
| common.uefi.access_uefispec | PASSED | FAILED | WARNING | notes |
| common.uefi.s3bootscript | PASSED | FAILED | WARNING | notes |

### Tools
CHIPSEC also contains tools such as fuzzers, which require a knowledgeable user to run. We can examine the usability of these tools as well. 
