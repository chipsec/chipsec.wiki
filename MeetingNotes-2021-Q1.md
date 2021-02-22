# Community Meeting - Wednesday, March 3, 2021 9AM PT

Attendees: 

Topics:
* Welcome and Intros

* Problems / Technical Debt
  * wiki needs some work
    * generate installation manual from the wiki
    * generate user manual from the wiki
    * generate developers manual from the code + standards/templates/examples - may need stricter coding standards (eg. for imports, when to use cs vs your own HAL module, how should is_supported work?)
    * expected results on the wiki + github issues - what should I look for? general guide (wiki) vs ongoing conversation (issues)
      * when should a test run? 
      * not applicable vs not implemented
  * python 2.7 used in UEFI shell but need python3... more generally, how should we support shell going forward?
    * what if we just gather registers without python? would that break current validation process?
    * ideas include building into shell application, HSTI, shim, option ROM, DXE, [DAL Applet](https://software.intel.com/content/www/us/en/develop/documentation/dal-developer-guide/top/architecture/architecture-applets.html)?
  * current/future hardware register access getting locked down
    * lockdown earlier in boot
    * OS security is blocking access to various registers
  * other architecture support
  * Configuration improvement 
    * Starting this for Intel but will need help - will update with a branch
    * (Step 1) Common registers aren't common on most newer platforms. We could break it apart by family. This seems like a quick step to avoid common issues.
    * (Step 2) If you can identify an IP block, we could have common registers at that level.