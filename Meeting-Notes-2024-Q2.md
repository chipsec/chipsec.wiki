* This meeting is being recorded. Please keep your mic on mute unless you are talking.
* Recordings of community meetings can be found on YouTube: https://www.youtube.com/@CHIPSEC-OSS/videos

# Agenda

## decode image testing (Eclypsium)
* start in the private repo and then an official pull request

## Scanning for SMIs using timing - https://github.com/chipsec/chipsec/pull/2141

## ACPI filter driver for windows not necessary
* use OS native commands first and then do memory scrubbing

## EFI Shell moved to release only (not part of code repo)

## PoC for configuration changes (port from ChipsecExperimental repo)

## Jasper Lake support missing
* Are there other missing Atom platforms?
* interesting test is to try this on Jasper Lake with `-p GML` (partially working)

## still would be nice to have some kind of signed driver 
* goal is to be more productized and usable
* needs a set of specified use cases that give useful info but block malicious use
   * something that you can run without a reboot (but still have some safeguards)
   * especially useful for low-cost atom-based consumer devices
   * bring back something like the RWE driver 
* maybe we can create a Microsoft test-signed driver
* maybe we can get our own shim (maybe we support our own minimal linux iso)

## wiki and docs refer to "Intel System Studio" for the system debugger (DAL) support
* now called Intel Bringup Toolkit (part of OneAPI) and not publicly available


