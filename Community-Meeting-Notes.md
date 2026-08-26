# 2025 Q3
Sep 3, 2025

Attendees: Intel, Dell

## Notes:

 * Chipsec 2 release candidate 3 release: https://github.com/chipsec/chipsec/releases/tag/2.0.0-rc3
   * Please let us know if you have any questions, comments or suggestions!
 * If you're an NDA customer with Intel and are struggling with platform support for Chipsec, please reach out to [the chipsec team](mailto:chipsec@intel.com). 


# 2025 Q1
Mar 5, 2025

* This meeting is being recorded. Please keep your mic on mute unless you are talking.
* Recordings of community meetings can be found on YouTube: https://www.youtube.com/@CHIPSEC-OSS/videos

## CHIPSEC 2

See [[CHIPSEC 2.0.0]]

Branch is here:  https://github.com/chipsec/chipsec/tree/dev/chipsec2

Highlights include:
* new config
* new reg access
* new hal (Nathaniel to make error messages say "I'm sorry. I'm afraid I can't do that.")
* **will not carry over the old platform configs to 2.0 (probably start with 11th or 12th gen)** - chipsec 1.x will continue to work and new modules likely don't apply to older generations anyway
* update training, docs, etc after the release
* currently only supports Alder Lake (12th Gen) but more to come soon

Goal to finalize by end of month.

Request to the community: Please try out chipsec 2.0 and give feedback! 

## Bootable Linux Image

* using mkosi with a Fedora image
* https://github.com/chipsec/chipsec/tree/main/live_image

## Questions

### What is the minimum set of calls needed for a windows driver?

abc os helper has a stub for all functions, but doesn't say which is needed

pci read/write needed for identification of platform - in chipsec2 cpuid will be required

you can have one big helper that calls different drivers as needed



# 2024 Q4
Dec 4, 2024

Attendees: Intel, Eclypsium

## Chipsec 2: https://github.com/chipsec/chipsec/wiki/CHIPSEC-2.0.0 
 * If an IP is defined with a vid/did does it get pulled in automatically? WIP

## Any suggestions for what should be in plan for 2025?
 * Please send suggestions or requests either to us directly at chipsec@intel.com or you can submit an issue here on GitHub. 

***

_Discussed after the recording ended_
## Linux Live image for chipsec is in the works. 
 * Targeting an Arch live image. 
 * This will have all pre-requisites to run chipsec inside the live image, so you can boot and run directly.
 * This is planned to be a better alternative to the shell.

# 2024 Q2
Jun 5, 2024

* This meeting is being recorded. Please keep your mic on mute unless you are talking.
* Recordings of community meetings can be found on YouTube: https://www.youtube.com/@CHIPSEC-OSS/videos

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

# 2024 Q1
Mar 6, 2024

* This meeting is being recorded. Please keep your mic on mute unless you are talking.
* Recordings of community meetings can be found on YouTube: https://www.youtube.com/@CHIPSEC-OSS/videos

## Agenda
* Road map?
* 10 Year anniversary! March 12(?) from CanSecWest 2014 🎉

## Release Highlights
* Remove unused functions from logger (`_write_log` and `_save_to_log_file`)
* Finished adding Return Code support
* Updated the variable list in `access_uefisepc` to align with the Variables defined in the UEFI Specification v2.10
* Added Documentation for the Windows PCI Filter Driver
* New `options.py` file that allows you to define variables in the `chipsec/options/cmd_options.ini` file and use them in the framework

## Road Map items (~through Q2)
* Bug Burn (Target to close ~30 bugs over the next few months)
* ACPI Filter driver in windows
* Configuration Updates to be more modular
  * Plan to have a one off meeting to discuss configuration changes once a plan is in place
* Refactoring the `chipsec/chipset.py`

## Return Codes
* Run chipsec_main.py with `-rc`. Please provide feedback on this, particularly if you run in an automated environment!

## Contact
* If you want to reach out to the Intel Chipsec team, feel free to email us at chipsec@intel.com
* If you have general questions Discord is a great place
* Social media: 
  * X (Twitter): @CHIPSEC, @chipsec_R (release notifications)
  * Bluesky: @chipsec.bsky.social
  * GitHub: https://github.com/chipsec/chipsec 

* Next community meeting on Discord June 5, 2024 
  * https://discord.gg/uscKSQKr?event=1214968852593770496

# 2023 Q4
Dec 6, 2023

## Release
* Will do one more release (merging Nov/Dec releases into one) target approx 12/12
* The -m command to run a module was case sensitive and now will not be (ease of use)

## PR1796 Non-UEFI Section Data and issue #1790
* still work in process

## Drafting a module like decode but filtering by module type 
* maybe make this a util command under uefi
* eg. show all the SMM modules
* Question about creating a new entry point (like chipsec_util) for things that would never touch the live system (eg. parsing a spi image file). If one wanted to make that proposal, one would collect the related functions together and propose that new entry point so we can review.

## Return Codes
* includes an ID for the module 
* added a tool to generate IDs based on a hash on the name of the module
* does not automatically detect duplicate module names
* ID gets put into bits of the integer and the other bits are the result/status code
* Partly done now; the next release will complete this
* This is used when you pass -rc in order to make the transition smooth

## Up Next
* focus on resolving open issues 
* Next community meeting on discord Mar 6, 2024


# 2023 Q3
Sep 6, 2023

## Agenda

### Licensing
* Originally GPL to avoid enabling competing products
* No objections to changing as long as someone leads the effort (which would be significant to get concurrence from contributors and delineate a full release under the new license)

### Latest release
* 1.12 updates how configurations are loaded to align with experimental repo
* Continuing to look at better options to create configurations going forward (still a manual process)
* Python changes - Because of EFI shell, we've been on Python 3.6. With Python 3.12, Python will deprecate the setup tools build. Changes are already made and will **force users to use Python 3.7 or newer when running under Windows/Linux**. You will also need setuptools version > 62.0.0 (`pip install --upgrade setuptools`). This change is included in [Release 1.12.1](https://github.com/chipsec/chipsec/releases/tag/1.12.1)

## Other Topics
* We should add testing of `-n` for no-driver decode of spi images
* Check on need for other platform support (AMD, ARM, etc)
* We be moving the regular meeting to discord events. The next one is Dec 6 in the lounge voice channel on Discord: https://discord.com/channels/915666387916193832/915666388511776807



# 2023 Q2
Jun 8, 2023

## Release
 * Some helper refactoring
 * Deprecated exe and OSX support and file helper
 * Upstreamed python 3.6.8 to edk2. Still compile and include in releases.

## Future plans
 * Expose more of the internal error messages
 * Review the experimental repository for possible upstreaming

## Other Topics

Can I run chipsec without a driver? Nathaniel has a PR for this.
 * What happens when functionality is not supported without a driver? Does it tell you that it isn’t supported? There is a NotImplemented error that gets thrown. Look at PR#1838

What about multiple drivers to cover all the areas?
Not looking at this yet. Looking at “swapping” drivers. In your module, you could load one, try it, and load another.

Using the github discussions area as the central hub for announcements and other discussion. 

Request to change spi image parsing. In 1796, trying to modify and come up with a solution. Share any spi images that should get automatically tested in github.com/chipsec/spi-images. John will add Eclypsium team to help add images. 


# 2023 Q1
Mar 1, 2023

New chipsec release today or tomorrow.

	Discussing new features. 

	

PR 1686: Updating third party tool in requirements.txt.
	Create automated tests for PR
		Check if existing github flow ci job.
		We should include automated tests.


	Discuss about creating a chipsec tool repository for separate tools or keep in repo
		Include tiano compress in python?
		License issue of third-party.
Maybe use git submodules.

General improvements: type hints, prints. Logging changes, return codes, remove deprecated functions, api updates.
	Two discussions:
		Addition of return codes:[ https://github.com/chipsec/chipsec/discussions/1642](https://github.com/chipsec/chipsec/discussions/1642)
Remove deprecated logging functions:[ https://github.com/chipsec/chipsec/discussions/1589](https://github.com/chipsec/chipsec/discussions/1589)

Chipsec executable support (dxe executable) apparently brings problems, and is proposed to be removed. Check with Jesse and Mickey whether they still use it. Or anyone else.
Created discussion in https://github.com/chipsec/chipsec/discussions/1705 

Intel innovation team: Chipsec experimental https://github.com/chipsec/ChipsecExperimental  created for innovation.
	There are different branches in general the changes for config parsing. (ideas discussed in https://github.com/chipsec/chipsec/wiki/CHIPSEC-2.0.0) 
	Applying new ideas and rebased from newer chipsec. Idea is to keep discussion and tests in this repository.

Chipsec doesn’t support compression scheme lzma f86  useful to extract or parse uefi images.  Used in HPE images. Is supported in UEFI Tool.  it  is defined guid  in edk2 https://edk2-docs.gitbook.io/edk-ii-build-specification/5_meta-data_file_specifications/52_tools_def_txt
Sample from UEFI Tool: https://github.com/LongSoft/UEFITool/issues/197

Better to use Microsoft Teams for the meeting next time.

# 2022 Q4
Dec 7, 2022

Attendees: intel, eclypsium

## Agenda
 - Intel Innovation followup
 - ChipsecExperimental
 - PR-1604 accepted changes class functionality

## Intel Innovation CHIPSEC Event
 - Brent will post info on a wiki page under "Events & Training" here: https://github.com/chipsec/chipsec/wiki

### ChipsecExperimental
 - Code from Intel Innovation 2022 available in the "innovation2022" branch in https://github.com/chipsec/chipsecexperimental
 - Maintainers can put experimental prototypes there for discussion there without leaving PRs open forever

### PR-1604
 - changed args to chipsec_main and chipsec_util classes so that external calls from python will break
 - we did not do a "deprecated" phase for this
 - will be released in the next minor release (1.10.0) next week
 - will add a release note informing users of potential breaking change for external callers (these should only happen in major or minor releases - not patch releases)



# 2022 Q3
Sep 7, 2022

Attendee List: John L, Nathaniel M, Brent H, Dan S, Mickey S

## Opens:
  * CHIPSEC workshop at Intel's Innovation conference (Sep 27-28 2022): https://www.intel.com/content/www/us/en/events/on-event-series/innovation.html 
  * Presentation on CHIPSEC in UEFI Shell using Python3: https://uefi.org/node/4310 
  * SPI images for decode testing in the private repo
  * Github actions already compiles the drivers for testing purposes. We should be able to integrate these into a release package. Until then, Mickey it copying them here https://github.com/HackingThings/chipsec_drivers
  * LGTM is going EOL. Git Actions should replace this.
  * **lists.01.org is going EOL in the next week or two. Planned to be transferred to the Linux Foundation.**
  * Last release updated Windows driver to avoid deprecated call. New code will not compile in old WDK. Could be updated to check version.
  * ACPI tables issue(s) - look at https://acpica.org/source 





# 2022 Q2
Jun 1, 2022

Attendee List: John L, Dan S, Mickey S, Kevin D, Aaron F, Brent H

## Opens:
* Open REQ for Intel team
  * https://jobs.intel.com/ShowJob/Id/3423985/Cloud-Software-Development-Engineer
* Update on release schedule
  * Future work plan 1.9 logging
    * making some changes
    * still working through some ideas of operating modes
  * Moving toward common coding practices
    * code cleanup
    * remove technical debt
* Changes for supporting other vendors
  * [#1477](https://github.com/chipsec/chipsec/issues/1477)
  * [#1476](https://github.com/chipsec/chipsec/issues/1476)

* Move compression algorithms to hal and python
  * John - can we set up a repo for images to use as a unit test
  * Brent - Create a PR with the changes

* Chipsec 2.0 changelist
  * Have most high level changes identified
  * Brent - setup a community meeting to go over changes

* Can support for other interfaces be used within CHIPSEC?
  * Yes if a helper is created
  * Alternatively can a signed chipsec driver be created or signed shim?
    * Discussion on whether this is achievable within CHIPSEC 2.0 

# 2022 Q1
Mar 2, 2022

Attendees: Intel, Eclypsium, ANSSI

## Agenda Topics 
### Updates
 - 1.8.2 is released with multi-bus updates, txt utility
 - AMD support work still in progress
 - Still working on some UEFI shell issue(s) related to PR #1394. Would be interested in more testing on newer platforms. Just create a new EFI folder and use the branch.

### Future Work Updates
 - Logging changes planned for next (minor) release (maybe 1.9.0). *NOTE:* Possible deprecation of old logging methods in this upcoming release.
 - John will start a Github Discussion on [Linux Driver (Helper) Signing](https://github.com/chipsec/chipsec/discussions/1399). There are some security issues that anyone signing the driver needs to think through. We'll use that channel to discuss and record.
 - Brent will talk through chipsec 2.0 config changes at next meeting
 - John will start a Github Discussion on [LVFS HSI and possible applications to chipsec](https://github.com/chipsec/chipsec/discussions/1400).

### Future Work Planning
* 1.9.0  - Logging changes
* 1.10.0 - Linux helper, Register Error/checking updates
* 1.11.0 - Multi-bus changes/updates
* 1.12.0 - Optional config loading
* 1.??.0 - Tentative Library and HAL changes (TBD)

### GUI 
* Local run and Log parsing & display. Looking to improve ease of use.
* Using tkinter
* need to look at https://github.com/chipsec/chipsec/tree/main/chipsec_tools/log_parser 


# 2021 Q4
Dec 1, 2021

Attendees: Intel, Eclypsium, ANSSI, Stryker, HPE, BCBS

ANSSI is interested in adding AMD support. Added pull requests. (And everyone is excited!)

Rhette is interested in ARM32 in addition to existing CHIPSEC stuff, because of IOT stuff. 

Arun doing open firmware (openBMC, linuxboot, OSFCI).

## Agenda
 - Roadmap Questions
 - Testing CHIPSEC
 - Communication Channels (github, slack, discord?)

## Release
 - We try to keep a monthly cadence. The next one is coming with AMD changes needed to support. Gabriel will take point on AMD support and vulnerability questions.
 - Release planned for end of next week
 - After the release, the default branch name will change to "main".

## Python Support
 - There was effort to publish 3.6.8 for EDK2 libc. That should make it into the upcoming release.

## Result Verbosity
 - We get questions like "This fails. What should I do next?" Aaron/Sara have an effort to improve the language in tests and manual. 
 - The manual will update as part of the release build and the github pages site (chipsec.org) will update. 

## Long term question: CHIPSEC 2.0
 - There's a new branch!
 - Looking at updating the configuration to be by IP rather than by platform. 
 - Will handle multi-bus support.
 - ACTION: Schedule a meeting to present this architecture targeting Q1 2022. Please announce on github and email lists when scheduled.
 - CHIPSEC now supports around 60+ platforms. Which ones do we move over to the new system? Intel is considering 10nm or last two generations.
 - Looking at consistent and streamlining the logging
 - Will we continue to support 1.x after we release 2.0?

## AMD Support
 - Will discuss how to express split-BAR in the XML config
 - Switching to Python3. Would like to add static analysis.

# 2021 Q3
Sep 1, 2021

Attendees: Intel, Eclypsium

## Notes:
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

# 2021 Q2
Jun 2, 2021

Attendees: Intel, Eclypsium

## Notes:
 - Considered enabling the discussion board, but decided we have enough channels already.
 - Working on multi-bus support
 - Requests are mostly for other architecture (AMD + ARM) support. One asking for boothole coverage.
 - need to address false positives. For example, if you read a PCI device or a 0 from MMIO BAR, don't continue using it. PCI read, MMIO BAR, IO BAR, ...??
 - updates around NIST efforts in firmware
 - we have chipsec.org 
   - the 01.org list/link moved to https://lists.01.org/postorius/lists/chipsec.lists.01.org/ (John to edit README) 
   - the google group seems to be configured to deny non-members (John to fix)
   - redirect users@chipsec.org to the google group chipsec-users@googlegroups.com (unfortunately this didn't work... I'll see what else I can do.)

# 2021 Q1
Mar 3, 2021

Attendees: Intel, Eclypsium

## Notes:
* Welcome and Intros
* Current Goal: Trying to get stability and address issues
* Pull Requests looking for input:
  * argparse refactoring, labelled the PRs with "help wanted":
    * These issues change the calling convention to chipsec_util. We want to notify people.
      * **We adopted a convention to keep such potentially braking changes to the second digit of the version number (i.e. the MINOR version).**
      * **We will modify the README.md to notify users about this convention.**
* How should we handle signed drivers? bootloaders?
* Seems confusing to have two twitter accounts for chipsec
* Created a web-based copy of the docs at [chipsec.github.io](https://chipsec.github.io). Still generated manually for now.
  * Will be deprecating wiki pages to move to this
* Deprecation of python2 impact to UEFI shell version. Looking at python3 and threads. 

# 2020 Q3
Jul 22, 2020

Attendees: Intel, Eclypsium, Lenovo, Linux Foundation

## Future Meetings:
* Review previous meeting notes
* Meeting Cadence? We'll try to set these up monthly. Is this time friendly? Please email the list with alternative options.

## Topics:
* Current usage, attention, and goals?
  * Eclypsium: mostly paying attention to image parsing
  * Intel: mostly paying attention to maintenance and platform support/validation
  * Lenovo: security testing

* Problems / Technical Debt
  * is everyone ok with the approval (two approvals to merge) and release process?
  * wiki needs some work
  * generate installation manual from the wiki
  * generate user manual from the wiki
  * generate developers manual from the code + standards/templates/examples - may need stricter coding standards (eg. for imports, when to use cs vs your own HAL module, how should is_supported work?)
  * expected results on the wiki + github issues - what should I look for? general guide (wiki) vs ongoing conversation (issues)
    * when should a test run? 
    * not applicable vs not implemented
  * increased verbosity/review of the output messages
  * python 2.7 used in UEFI shell but need python3... more generally, how should we support shell going forward?
    * what if we just gather registers without python? would that break current validation process?
    * ideas include building into shell application, HSTI, shim, option ROM, DXE, [DAL Applet](https://software.intel.com/content/www/us/en/develop/documentation/dal-developer-guide/top/architecture/architecture-applets.html)?
  * current/future hardware register access is getting locked down earlier in the boot process limiting OS visibility
  * OS security is blocking access to various registers
  * other architecture support
  * SPI decompress could look for vulnerabilities inside the unpacked images (eg. static analysis)
  * Configuration improvement 
    * Starting this for Intel but will need help - will update with a branch
    * (Step 1) Common registers aren't common on most newer platforms. We could break it apart by family. This seems like a quick step to avoid common issues.
    * (Step 2) If you can identify an IP block, we could have common registers at that level.


# 2018 Q4
Nov 14, 2018

Organizations Attending:
* Eclypsium
* Intel
* Google
* Insyde
* TCSL
* Healthcare


## Erik to draft Contribution Guidelines on wiki.
* Time for reviews
* 2 Approvals
* Shouldn’t break (Travis CI, etc)



## Current Focus Areas and Future Roadmap
* Eclypsium
  * New Vulnerabilities & Visibility
    * Eg. Devices
  * Validate Decode Functionality
* Intel
  * Release
  * Cleanup
    * Eg. XML / Logging
    * Common ASM 
  * Reorganize config files and drivers to allow support for other architectures/devices
  * Evangelization
    * Within Intel - working with the Open Source Technology Center and attending a customer-focused security event in December (Stephano)
    * FOSDEM - Specifically the hardware dev room and the distribution room. (Stephano)
    * TianoCore - Mentioning or getting Intro-Level talks to CHIPSEC at various events in 2019. Specifically LinuxFest Northwest, OSCON, etc. (Stephano)
    * BSides PDX - working on posting content
    * CanSec
    * Open Idea: Video Series
    * Slides Posted from OSFC
  * Python3 Support
* Google
  * Mostly a User (and some patching) - not looking at implementing a major feature right now
  * Pain Points - installation/execution process, stability, unit testing
* Insyde
  * User - maybe some debug
  * Pain Points - will come back with things. Please open github issues for what you find.
* TCSL
  * Trying to rebuild whitelist from ATR repo. It hasn’t been updated in 2 years. Looking for help.
    * Want to make the original EFI files (as well as the hash) available so that we can do more.
  * Discuss with Eclypsium offline. Will come back to this meeting with more plans.
    * Insyde could get some interest in providing EFIs.
    * John/Arun can create a wiki page for this project.
* Healthcare
  * Request - optional flag to generate a more verbose report
    * Please open a github issue for this
  * Pain Points - wrapping chipsec into a customer Ubuntu image to boot live. We have to hand that off to engineering to audit. They have to:
    * Turn off secure boot
    * Boot/run on device
    * SSH results
  * We would really like to reduce the time they spend on this.
  * We should point (readme.md) at the LUV project as a bootable live image with CHIPSEC - Erik
    * We could have a CHIPSEC yocto meta-layer. Stephano will start this.
    * LUV also includes FWTS.
  * Pain point around turning off secure boot
    * Maybe work with LUV and leverage Grub/shim so you don’t have to turn off secure boot.



## Intel Open
Trying to check that we have tests for publicly known issues. If you find something we missed, email list or [chipsec@intel.com](mailto:chipsec@intel.com) 


Chipsec-dev mailing list - epic fail by John. Erik will save us.


John - Schedule this meeting Quarterly.