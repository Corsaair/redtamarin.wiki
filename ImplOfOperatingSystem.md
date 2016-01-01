Implementation Of OperatingSystem
=================================

There are different way and extend to detect the current Operating System, here we document how we do it.

Basics
------

From our compilations directives in C/C++  
eg. `AVMSYSTEM_UNIX`, `AVMSYSTEM_MAC` and `AVMSYSTEM_WIN32`  
see [system-selection.h](https://github.com/Corsaair/redtamarin/blob/master/src/platform/system-selection.h)

we define the "platform" in `Runtime.platform` which can be  
either "linux", "macintosh" or "windows"

This is directly related to the [Supported Operating System](SupportedOperatingSystem),  
if we were adding more systems then we would need to add more platforms.

For example: if we decided to support Symbian  
we would use `AVMSYSTEM_SYMBIAN` to add the platform "symbian"

**rules**
  - the platform name should be 1 word, no spaces  
    reason why we favoured "macintosh" over "mac os x"
  - the platform name should be all lower case  
    no camel case, no mix of upper and lower case
  - no number in the platform name  
    unless the number is really part of the operating system name  
    for ex: "xbox360" would be ok


Advanced
--------

We want more than just the **platform** name, we want also
  - the system name  
    the OS kernel name
  - the system release  
    the current release level of the OS
  - the system version  
    the current version level of this release of the OS
  - the vendor  
    name of the vendor (commercial)  
    or distributor (non-commercial) of this OS
  - the vendor name  
    name of the OS provided by the vendor/distributor
  - the vendor version  
    version of the OS provided by the vendor/distributor
  - the vendor description  
    description of the OS provided by the vendor/distributor  
    or empty string if not defined
  - the system codename  
    codename of this OS  
    or empty string if not known

here some examples:
  - system names  
    TODO
  - system releases  
    TODO
  - system versions  
    TODO
  - vendors
    "Microsoft" for "windows"  
    "Apple" for "macintosh"  
    "Linux" for "linux"
  - vendor names  
    TODO
  - vendor versions  
    TODO
  - vendor descriptions  
    "Microsoft Windows 7 Home Premium (Vienna 6.1 build 2600)"  
    "Apple Mac OS X 10.10.5 (Yosemite build 14F27)"  
    "Linux Ubuntu 14.04.3 LTS (Trusty Tahr)"
  - codenames  
    "Vienna" for "Windows 7"  
    "Yosemite" for "Mac OS X 10.10"  
    "Trusty Tahr" for "Ubuntu 14.04"


#### Detection under Windows

TODO

#### Detection under Mac OS X

TODO

#### Detection under Linux

TODO