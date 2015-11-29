Windows Setup
=============

Everything you have to install and setup to be able to compile Redtamarin under Windows.


The Basic
---------

We are installing a **Windows 8.1 Pro 64-bit**, you can see a [comparison chart](http://www.thewindowsclub.com/windows-8-1-editions-comparison-chart) but here mainly why we want this version and no other.

  - Install and run desktop apps (x86/x64)  
    the command-line tools produced by Redtamarin would not run under Windows RT
  - Maximum RAM 128GB  
    be able to install at least 8GB of RAM
  - Remote Desktop (host)  
    you can not control a non-pro Windows 8.1
  - 64-bit  
    to build both 32-bit and 64-bit executables

When you install Windows 8.1, be sure to choose a username without spaces.

To remote control the machine
  - from Windows 7, 8, 8.1, 10  
    Remote Desktop (client) is available by default
  - from Mac OS X install  
    [Microsoft Remote Desktop](https://itunes.apple.com/en/app/microsoft-remote-desktop/id715768417?mt=12)
  - from Linux Ubuntu install  
    [rdesktop](http://manpages.ubuntu.com/manpages/saucy/man1/rdesktop.1.html)  
    [GNOME frontend for the rdesktop client](https://apps.ubuntu.com/cat/applications/grdesktop/)

The "optional", install whatever you need as a developer like Windows Update, Google Chrome, Flash Debug version, Adobe AIR, your preferred code editor, etc. 


The Development Stack
---------------------

From that point, we install what we consider the "essential", and yes it will certainly be biased toward specific tools but it's what we're going with because we know it works, if you don't install those for whatever reasons we will not be able to help or support you.

#### Basic

Install [Google Chrome](https://www.google.com/chrome/)  
Windows 10/8/7 64-bit

Install [Sublime Text](http://www.sublimetext.com/2)  
Windows 64 bit


#### Command-line

> For a **Windows command prompt**, I will use  
`C:\> some command`  
you don't type `C:\>`, you only type `some command` and then ENTER.

> For a **Bash shell**, I will use  
`$ some command`  
you don't type `$`, you only type `some command` and then ENTER.


Download [Cygwin](https://www.cygwin.com/)  
this: [setup-x86_64.exe](https://www.cygwin.com/setup-x86_64.exe) (save, do not run)


Now open a command prompt (WINKEY + X + C)  
navigate to the download folder  
`C:\> cd %HOMEPATH%/Downloads`  
copy/paste the following batch script  
(I name it `redsetup.bat` but you can name it whatever)
```batch
@ECHO OFF
REM -- Automates cygwin installation
REM -- for Redtamarin Windows Setup

SETLOCAL

REM -- Change to the directory of the executing batch file
CD %~dp0

REM -- Configure our paths
REM -- by default we use a US mirror in California
REM -- other mirrors can be found https://cygwin.com/mirrors.html
SET SITE=http://mirrors.kernel.org/sourceware/cygwin/
SET LOCALDIR=%LOCALAPPDATA%/cygwin
SET ROOTDIR=C:/cygwin

REM -- These are the packages we will install (in addition to the default packages)
SET PACKAGES=bash,bash-completion,mintty,which,diffutils,patchutils,nano
SET PACKAGES=%PACKAGES%,wget,hostname,openssh
SET PACKAGES=%PACKAGES%,subversion,subversion-tools
SET PACKAGES=%PACKAGES%,git,git-completion,git-svn
SET PACKAGES=%PACKAGES%,mercurial

REM -- Do it!
ECHO *** INSTALLING PACKAGES
setup-x86_64.exe -q -D -L -d -g -o -s %SITE% -l "%LOCALDIR%" -R "%ROOTDIR%" -C Base -P %PACKAGES%

PAUSE
REM -- Show what we did
ECHO.
ECHO.
ECHO cygwin installation updated
ECHO  - %PACKAGES%
ECHO.

REM -- Apt-cyg, an apt-get like tool for Cygwin
REM -- https://github.com/transcode-open/apt-cyg
ECHO installing apt-cyg
set PATH=%ROOTDIR%/bin;%PATH%
%ROOTDIR%/bin/bash.exe -c 'wget -P /bin https://raw.githubusercontent.com/transcode-open/apt-cyg/master/apt-cyg'
%ROOTDIR%/bin/bash.exe -c 'chmod +x /bin/apt-cyg'
ECHO apt-cyg installed

ENDLOCAL
 
PAUSE
EXIT /B 0
```

You will see the Cygwin popup window  
just wait for the download to complete.

After that, type ENTER in the command-prompt  
it will install [apt-cyg](https://github.com/transcode-open/apt-cyg), an apt-get like tool for Cygwin.

Now let's test all that  
still in the command prompt  
go to the root directory  
`C:\> cd /`  
then go into the cygwin directory  
`C:\> cd cygwin`  
run `Cygwin.bat`  
and you should obtain a bash prompt  
```bash
username@machine ~
$ 
```

Type few commands, like `whoami`, `ls -la`, `hostname -I`, etc.  
and oh wait, if you type `clear`  
the screen does not clear and you get the error  
`bash: clear: command not found`

Search for `clear.exe`  
`$ cygcheck -p 'clear.exe'`  
now that you see it's inside the `ncurses` package  
just install this package by typing  
`$ apt-cyg install ncurses`  
wait few seconds for it to install  
type `clear` again, yep it works :)

**Note:**
  - you can run the `redsetup.bat` cygwin install script as many times you want
    - if you never ran it, it will download/install everything
    - if you already ran it, it will download/install nothing
    - if you delete some binaries, it will download/install only the one missing
    - if you ran it long long time ago, it will update the binaries to the latest versions
  - you can even run `redsetup.bat` if you already installed Cygwin
  - from now on we will ONLY use a **Bash shell** and NEVER use the Windows command prompt ever again
  - we will need to install more things along the way and we will mostly use `$ apt-cyg install something` except for special cases

#### Visual Studio

TODO

#### SDK

TODO



Misc.
-----

#### Create a bootable USB to install Windows

Follow the instructions from [How do I create a bootable flash drive for installing Windows?](https://kb.iu.edu/d/bciz).

Under Mac OS X Yosemite I used
> Creating a Windows flash drive installer on an OS X computer
>
>  1. From the Finder, open the Applications folder, and then Utilities.
>
>  2. Open the Boot Camp Assistant, and then click Continue. The next screen should give you a list of options.
>
>  3. UITS recommends making the USB drive installer first. You don't need to install Windows or download the support software at this time, as it will be easier to do both later.
>  To proceed:
>
>	a. Verify that the USB drive you will be writing to is plugged in.
>
>	b. Uncheck the Install Windows 7 or later version and Download the latest Windows support software from Apple options.
>
>	c. Check Create a Windows 7 or later install disk and click Continue.
>
>  4. Your USB drive should be listed in the "Destination disk" area. Use choose to browse to your .iso file; after selecting it, click Continue.
>
>  5. If prompted, confirm your action and/or provide an administrator's password. The process of writing the .iso file to the USB drive can take 20 minutes or longer.

**3b** is extremely important, if you don't uncheck those options the USB will boot but the UEFI boot written will fail.

#### Hardware
This is related to the [Hardware Setup](HardwareSetup) with the Gigabyte GB-BXBT-2807.

To have a painless experience be sure to have the [latest BIOS](http://www.gigabyte.com/products/product-page.aspx?pid=5038#bios), mine had **F7** by default (which was OK)
but others had some issues with earlier version like F2, F4, etc.

In the **BIOS**, you can select either "Windows 7" or "Windows 8", selecting "Windows 8" flawlessly installed Windows 8.1 64-bit.

If you're new to UEFI boot, be sure to plug first your bootable USB key and then go into the BIOS to select it to boot first.

The installation process is straightforward, the Wifi works no need to use an ethernet cable.

Once Windows is installed be sure to install all the drivers, in my case I installed all the [Windows 8.1 64-bit drivers](http://www.gigabyte.com/products/product-page.aspx?pid=5038#driver).

Everything works but without those drivers some devices are seen as unrecognised (yellow mark) in the "Device Manager", for example: installing the Realtek audio drivers did not activate the sound on the HDMI but when I installed the Intel Display drivers the sound then worked while connected in HDMI.

Here some more reference
  - [Gigabyte Brix (GB-BXBT-2807) overview](http://www.gigabyte.com/products/product-page.aspx?pid=5038#ov)
  - [How to setup the Gigabyte Brix (GB-BXBT-2807) Ultra Compact PC](http://www.dodgycoder.net/2014/08/how-to-setup-gigabyte-brix-gb-bxbt-2807.html)
  - Youtube [Gigabyte Brix GB-BXBT-2807 Fanless Mini PC Review - XBMC, Gaming, Windows 8](https://www.youtube.com/watch?v=zNEaDt27De4)  
    where it run Windows 8.1, GameCube emu, XBMC, etc.
  - Youtube [Gigabyte Brix GB-BXBT-2807 Fanless Mini PC - Disk Speed Test / Benhmark](https://www.youtube.com/watch?v=YKOjCUdMafs)  
    "pushing well over 250 megabytes per second in both reads and writes on an Intel 530 SSD"
  - [Geekbench Browser - GIGABYTE GB-BXBT-2807](http://browser.primatelabs.com/geekbench3/645197)

