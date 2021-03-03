# Community Meeting - Wednesday, March 3, 2021 9AM PT

Attendees: Intel, Eclypsium

Notes:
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

