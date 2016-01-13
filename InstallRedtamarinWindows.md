Install Redtamarin for Windows
==============================

> **IMPORTANT**  
> Redtamarin produce command-line tools and utilities  
> and as such require a sane POSIX environment, before  
> installing Redtamarin you will need to run the  
> "Redtamarin Windows Environment Setup" which will  
> install and setup Cygwin, apt-cyg and wpkg for you.

see [Redtamarin Windows Environment Setup](RedtamarinWindowsEnvironmentSetup)

From the [releases](https://github.com/Corsaair/redtamarin/releases) download `redtamarin_x.y.z_win64.deb`

> If your system is 32-bit download `redtamarin_x.y.z_win32.deb` instead

Open a Cygwin Terminal and use **wpkg** to install Redtamarin  
`$ wkpg -i redtamarin_x.y.z_win64.deb`

from that point you will be able to access  
the following command line tools
  - redshell
    the redtamarin shell
  - redshell_d
    the redtamarin debug shell
  - redshell_dd
    the redtamarin debug-debugger shell
  - redbean
    the redtamarin build tool


Additional Install
------------------

  - `redshell-linux_x.y.z_win64.deb`  
    the Linux redshell runtimes
  - `redshell-macintosh_x.y.z_win64.deb`  
    the Mac OS X redshell runtimes

TODO (explain and provide download links)

Other Install
-------------

  - `as3shebang_x.y.z_win64.deb`  
    the AS3 shell scripts interpreter

TODO (explain the difference between as3shebang and redshell and download links)