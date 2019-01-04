Mac OS X Installation
=====================
   
 **WARNING: MacOS support is currently in Beta release**

## Installing Chipsec
1. Install XCODE form the App Store
    * If you get xcodebuild requires xcode error run `sudo xcode-select -s /Applications/Xcode.app/Contents/Developer` 

2. Install Python 2.7, PIP and setuptools packages. Please see instructions [here](http://docs.python-guide.org/en/latest/starting/install/osx/)

3. Turn the System Integrity Protection (SIP) off. See [Configuring SIP] (https://developer.apple.com/library/mac/documentation/Security/Conceptual/System_Integrity_Protection_Guide/ConfiguringSystemIntegrityProtection/ConfiguringSystemIntegrityProtection.html)

**Installing Manually**

Clone chipsec Git repository and install it as a package:

	``# git clone https://github.com/chipsec/chipsec``

	``# python setup.py install``

	``# sudo chipsec_main``

To use CHIPSEC *in place* without installing it:

	``# python setup.py build_ext -i``

	``# sudo python chipsec_main.py``

.. note:: You can build chipsec.kext on your own and load it using ``kextutil``. Please follow the instructions in ``drivers/osx/README``.

	An alternative to disabling SIP and allowing untrusted/unsigned kexts to load can be enabled by running the following command.

	``# csrutil enable --without kext``

When done, unload the driver and re-enable the System Integrity Protection

	``# kextunload -b com.google.chipsec``