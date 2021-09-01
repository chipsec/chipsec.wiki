Attendees: Intel, Eclypsium

Notes:
* Expand membership list to invite others as contributors. 
  * Three levels: Admin, maintainers, contributors. How should we add new contributors?
  * John to take point in nomination process for adding users to contribution team, Nathaniel to post initial names to nominate. 

* Are there any trends or gaps we see in public? New modules that should be added?  
  * John to reach out to @XenoKovah to see if there's any way to collaborate. 
  * `Transient execution` could do more. More `ME` stuff, take version number and match it to CVEs, possible issue in Windows with active driver. `Microcode` version verification, does FW test suite do this? Not sure about the ROI on these items though. 

* Do we want to package Chipsec with a minimal Linux image? Create our own image? Or hitch our wagon onto a know distro live image?
  * Customers may determine the best course of action. 
  * HSTI? (Hardware Security Test Interface from Microsoft) Consider adding an HSTI chipsec module/Utility to read and dump the info?

* Someone is working on Python3 for UEFI shell, planning on intercepting it when it's released soon(tm). 

* Should we integrate with LVFS? 
  * Discussion around decompressing BIOS binaries. 
  * John L to talk to Alex. 

* Chipsec will be renaming the "Master" branch to "Main". Request to align it with minor release. 

* Chipsec 2.0.0 is in the works on the dev-2.0.0 protected branch. Main change is refactoring configurations to be IP centric instead of Platform centric. Will not be backwards compatible. 

* We seem to have lost access to the google group chipsec-users@googlegroups.com. John to attempt to recover. Considering alternatives if we are unable to do so.


