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
    "Windows 7" for "Microsoft"  
    "Mac OS X" for "Apple"  
    "Ubuntu" for "Linux"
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

use `C:\> ver`
```bash

Microsoft Windows [Version 6.3.9600]

```

Build version to Windows name

| name                        | release version | build         | ver output | operating system |
|-----------------------------|-----------------|---------------|------------|------------------|
| Windows 10                  | NT 10.0         | NT 10.0.10586 | 10.0.10586 | Windows 10 Fall Update |
| Windows 10                  | NT 10.0         | NT 10.0.10565 | 10.0.10565 | Windows 10 Insider Preview |
| Windows 10                  | NT 10.0         | NT 10.0.10525 | 10.0.10525 | Windows 10 Insider Preview |
| Windows 10                  | NT 10.0         | NT 10.0.10240 | 10.0.10240 | Windows 10 RTM   |
| Windows 10                  | NT 10.0         | NT 10.0.10166 | 10.0.10166 | Windows 10 Insider Preview |
| Windows 10                  | NT 10.0         | NT 10.0.10049 | 10.0.10049 | Windows 10 Technical Preview 6 |
| Windows 10                  | NT 10.0         | NT 10.0.10041 | 10.0.10041 | Windows 10 Technical Preview 5 |
| Windows 10                  | NT 10.0         | NT 10.0.9926  | 10.0.9926  | Windows 10 Technical Preview 4 |
| Windows 10                  | NT 10.0         | NT 6.4.9879   | 6.4.9879   | Windows 10 Technical Preview 3 |
| Windows 10                  | NT 10.0         | NT 6.4.9860   | 6.4.9860   | Windows 10 Technical Preview 2 |
| Windows 10                  | NT 10.0         | NT 6.4.9841   | 6.4.9841   | Windows 10 Technical Preview 1 |
| Windows 8.1                 | NT 6.3          | NT 6.3.9600   | 6.3.9600   | Windows 8.1 Update 1  Windows Server 2012 R2 |
| Windows 8.1                 | NT 6.3          | NT 6.3.9200   | 6.3.9200   | Windows 8.1 Update 1  Windows Server 2012 R2 |
| Windows 8                   | NT 6.2          | NT 6.2.9200   | 6.2.9200 | Windows 8  Windows Server 2012 |
| Windows Server 2012         | NT 6.2          | NT 6.2.8102   | 6.2.8102 | Windows Server 2012 Developer Preview |
| Windows Home Server 2011    | NT 6.1          | NT 6.1.8400   | 6.1.8400 | Windows Home Server 2011 |
| Windows 7                   | NT 6.1          | NT 6.1.7601   | 6.1.7601 | Windows 7 SP1  Windows Server 2008 R2 SP1 |
| Windows 7                   | NT 6.1          | NT 6.1.7600   | 6.1.7600 | Windows 7  Windows Server 2008 R2 |
| Windows Vista               | NT 6.0          | NT 6.0.6002   | 6.0.6002 | Windows Vista SP2  Windows Server 2008 SP2 |
| Windows Vista               | NT 6.0          | NT 6.0.6001   | 6.0.6001 | Windows Vista SP1  Windows Server 2008 SP1 |
| Windows Vista               | NT 6.0          | NT 6.0.6000   | 6.0.6000 | Windows Vista |
| Windows&nbsp;XP&nbsp;Professional&nbsp;x64 | NT 5.2          | NT 5.2.3790   | 5.2.3790 | Windows XP Professional x64 Edition  Windows Server 2003  Windows Server 2003 SP1  Windows Home Server |
| Windows XP                  | NT 5.1          | NT 5.1.2600   | 5.1.2600 | Windows XP  Windows XP SP1  Windows XP SP2  Windows XP SP3 |
| Windows 2000 Professional   | NT 5.0          | NT 5.0.2195   | 5.0.2195 | Windows 2000 Professional |
| Windows 2000                | NT 5.0          | NT 5.00.2195  | 5.00.2195 | Windows 2000 |
| Windows ME                  | NT 4.9          | NT 4.90.3000  | 4.90.3000 | Windows ME |
| Windows 98 SE               | NT 4.1          | NT 4.10.2222  | 4.10.2222 | Windows 98 SE |
| Windows 98                  | NT 4.1          | NT 4.10.1998  | 4.10.1998 | Windows 98 |



see
  - [List of Microsoft Windows versions](https://en.wikipedia.org/wiki/List_of_Microsoft_Windows_versions)
  - [List of Microsoft codenames](https://en.wikipedia.org/wiki/List_of_Microsoft_codenames)
  - [ver (command)](https://en.wikipedia.org/wiki/Ver_(command))
  - [MSDN GetVersionEx function](https://msdn.microsoft.com/en-us/library/ms724451(VS.85).aspx)  
    available from Windows 2000  
    deprecated after Windows 8.1
  - [MSDN Version Helper functions](https://msdn.microsoft.com/en-us/library/dn424972(v=vs.85).aspx)
  - [Part 1: Overcoming Windows 8.1's deprecation of GetVersionEx and GetVersion APIs](http://www.codeproject.com/Articles/678606/Part-Overcoming-Windows-s-deprecation-of-GetVe)
  - [Part 2: Overcoming Windows 8.1's deprecation of GetVersionEx and GetVersion APIs](http://www.codeproject.com/Articles/678668/Part-Overcoming-Windows-s)
  - [comment on RtlGetVersion function](http://www.codeproject.com/Articles/678606/Part-Overcoming-Windows-s-deprecation-of-GetVe?msg=5080848#xx5080848xx)
  - [MSDN RtlGetVersion routine](http://msdn.microsoft.com/en-us/library/windows/hardware/ff561910%28v=vs.85%29.aspx)  
    available from Windows 2000
  - [Process Environment Block](https://en.wikipedia.org/wiki/Process_Environment_Block)

#### Detection under Mac OS X

Parsing the `SystemVersion.plist` file  

`$ cat /System/Library/CoreServices/SystemVersion.plist`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>ProductBuildVersion</key>
	<string>14F27</string>
	<key>ProductCopyright</key>
	<string>1983-2015 Apple Inc.</string>
	<key>ProductName</key>
	<string>Mac OS X</string>
	<key>ProductUserVisibleVersion</key>
	<string>10.10.5</string>
	<key>ProductVersion</key>
	<string>10.10.5</string>
</dict>
</plist>
```

use `$ sw_vers`
```bash
ProductName:	Mac OS X
ProductVersion:	10.10.5
BuildVersion:	14F27
```

use `$ sysctl kern.osrelease`  
returns `kern.osrelease: 14.5.0`

use `$ sysctl kern.osversion`  
returns `kern.osversion: 14F27`


Darwin version to OS X release

| Darwin version | OS X version | codename   |
|----------------|--------------|------------|
| 15.x.x         | 10.11.x      | El Capitan |
| 14.x.x         | 10.10.x      | Yosemite   |
| 13.x.x         | 10.9.x       | Mavericks  |
| 12.x.x         | 10.8.x       | Mountain Lion |
| 11.x.x         | 10.7.x       | Lion       |
| 10.x.x         | 10.6.x       | Snow Leopard |
|  9.x.x         | 10.5.x       | Leopard    |
|  8.x.x         | 10.4.x       | Tiger      |
|  7.x.x         | 10.3.x       | Panther    |
|  6.x.x         | 10.2.x       | Jaguar     |
|  5.x.x         | 10.1.x       | Puma       |


see
  - [Mac OS X versions](https://en.wikipedia.org/wiki/OS_X#Versions)
  - [Cocoa Dev Central - Checking the User's Mac OS X Version](http://cocoadevcentral.com/articles/000067.php)
  - [How do I determine the OS version at runtime in OS X or iOS (without using Gestalt)?](http://stackoverflow.com/questions/11072804/how-do-i-determine-the-os-version-at-runtime-in-os-x-or-ios-without-using-gesta)

#### Detection under Linux

Parsing the release files, here some examples with Ubuntu

`$ cat /etc/*release`
```bash
DISTRIB_ID=Ubuntu
DISTRIB_RELEASE=14.04
DISTRIB_CODENAME=trusty
DISTRIB_DESCRIPTION="Ubuntu 14.04.3 LTS"
NAME="Ubuntu"
VERSION="14.04.3 LTS, Trusty Tahr"
ID=ubuntu
ID_LIKE=debian
PRETTY_NAME="Ubuntu 14.04.3 LTS"
VERSION_ID="14.04"
HOME_URL="http://www.ubuntu.com/"
SUPPORT_URL="http://help.ubuntu.com/"
BUG_REPORT_URL="http://bugs.launchpad.net/ubuntu/"
```

`$ cat /etc/lsb-release`
```bash
DISTRIB_ID=Ubuntu
DISTRIB_RELEASE=14.04
DISTRIB_CODENAME=trusty
DISTRIB_DESCRIPTION="Ubuntu 14.04.3 LTS"
```

`$ cat /etc/os-release`
```bash
NAME="Ubuntu"
VERSION="14.04.3 LTS, Trusty Tahr"
ID=ubuntu
ID_LIKE=debian
PRETTY_NAME="Ubuntu 14.04.3 LTS"
VERSION_ID="14.04"
HOME_URL="http://www.ubuntu.com/"
SUPPORT_URL="http://help.ubuntu.com/"
BUG_REPORT_URL="http://bugs.launchpad.net/ubuntu/"
```

see
  - [List of Ubuntu releases - Table of versions](https://en.wikipedia.org/wiki/List_of_Ubuntu_releases#Table_of_versions)
  - [How can I reliably get the operating system's name?](http://unix.stackexchange.com/questions/92199/how-can-i-reliably-get-the-operating-systems-name)
  - [Linux Mafia - Linux release files](http://linuxmafia.com/faq/Admin/release-files.html)
  - [Detecting Underlying Linux Distro](http://www.novell.com/coolsolutions/feature/11251.html)