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

Redtamarin is meant to run on the command-line and so we need to find a common ground of what kind of command line interface (CLI) we want to support.

Under **Mac OS X** and **Linux** we have [POSIX](https://en.wikipedia.org/wiki/POSIX),
the **Portable Operating System Interface** standards which define
> the application programming interface (API),  
> along with command line shells and utility interfaces,  
> for software compatibility with variants of Unix and other operating systems

One of the core API of Redtamarin implements most of those POSIX API, see the [clib](https://github.com/Corsaair/redtamarin/wiki/Libraries#clib).

Following this logic we need and want to support the same POSIX features but at the shell level,
and Windows "defaults" need to be replaced.

This is why we will use Cygwin by default under Windows, not only for development but also for the final user (which is basically a developer who want to use ActionScript 3.0 on the command-line).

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

#### Terminal

Windows use by default the "Command Prompt" as **terminal** (or console)  
and `cmd.exe` ([Wikipedia entry about cmd.exe](https://en.wikipedia.org/wiki/Cmd.exe)) as its **shell** (command line interpreter), and thanks but no thanks.

We have already decided that we will ALWAYS use the Bash Shell, but for convenience and usability we want also to replace the Windows Command Prompt with a proper [Terminal emulator](https://en.wikipedia.org/wiki/Terminal_emulator), and for that we have many options.

##### cmd.exe

Open a Windows Command Prompt (eg `cmd.exe`)  
go to the cygwin directory  
`C:\> cd /`  
`C:\> cd cygwin`  
run `Cygwin.bat`

From that point we are in Bash Shell but many things are missing
  - no support for UTF-8
  - no support for ANSI (escape codes, colors, etc.)
  - no support for scrolling, copy/paste, etc.
  - this is the worst command-line experience you can get

Here a list of alternatives, see this article  
[What are the best terminal emulators for Windows?](http://www.slant.co/topics/1552/compare/~cmder_vs_conemu_vs_mintty)

##### Mintty

This is the default terminal installed with Cygwin and what we consider our strict minimum.

You will find it in the Windows Apps screen under the category "Cygwin"
and named as "Cygwin64 Terminal", you can run it from there or right-click it and "pin it" to the taskbar.

You will differentiate it from the default command prompt by its "Cygwin icon" on the top left.

Once launched, right-click on the menu bar and select "Options...", in the "Terminal" properties change the "Type" to "xterm-256color", this is to be able to display ANSI colors, all other options are for you to decide.

By default, Mintty will directly starts the Bash Shell in your home directory (eg. `/home/username`) you will be able to copy/paste and other nice scrolling options etc.

See the Mintty wiki for [Tips on setting up mintty and related programs](https://github.com/mintty/mintty/wiki).

##### ConEmu

Download it from its [Github releases page](https://github.com/Maximus5/ConEmu/releases), for example download `ConEmuSetup.151126.exe` and install.

During the setup we advise to use this startup task `{Bash::CygWin bash x64 (1)}`, for color scheme if you don't know use "Ubuntu" (it can be changed later).

Have a look at the [screencasts](https://conemu.github.io/en/Screencasts.html) to see a lot of powerful options.

For example, it will support tabs, nice colors and scrolling with the middle mouse button.

##### Cmder

Based on ConEmu and [clink](https://mridgers.github.io/clink/), you can download it from the [main page](http://cmder.net/), select "Download mini" (as we do not want to mix the git installed by Cygwin and [the git for windows](https://git-for-windows.github.io/)).

Unzip the file and place it in your `C:\Program File>`, to have shortcut right-click on the cmder.exe or also you can "pin it" to the taskbar.

It's like ConEmu but with the menu set on the bottom, and some customisation on the icon, the color scheme, the font etc.

The default install does not show all the "startup task", so right click the menubar and select "Settings...", then navigate to "Startup" then "Tasks" and click "Add default tasks..." answer "Yes" and from 3 default tasks you will get 11 and among them the one we want `{Bash::CygWin bash x64 (1)}`.

Now go back to "Startup" and in "Specified named task" select `{Bash::CygWin bash x64 (1)}`.

##### What do we ask from a Terminal?

  - support POSIX
    - the Bash Shell  
      and the logic to configure it with  
      `.profile`, `.bash_profile`, `.bash_rc`, etc.
    - the [Filesystem Hierarchy Standard](https://en.wikipedia.org/wiki/Filesystem_Hierarchy_Standard) (FHS)  
      so we have standards to where/how/etc.  
      to install command-line tools, scripts, etc.
  - support an easy way to install/remove/etc.  
    other command-line tools
    - under Windows with Cygwin we can use `$ apt-cyg install something`
    - under Mac OS X we can use `$ port install something`
    - under Linux Ubuntu we can use `$ apt-get install something`
  - support a "common" way to package tools for distribution
    - under Windows with Cygwin we can use `wpkg`
    - under Mac OS X we can use `pkgbuild`
    - under Linux Ubuntu we can use `dpkg`
  - support UTF-8
  - support ANSI colors
  - support copy/paste, scrolling, etc.

#### Configuring your environment

  - Open a Terminal
  - go to your home directory  
    `$ cd ~` or `$ CD $HOME`
  - check if you have a `.profile`  
    `$ ls -la`
    - if not, create a `.profile`  
      `$ touch .profile`
  - edit it  
    `$ nano .profile`

Right after `export LANG=$(locale -uU)` add
```bash
...
export LANG=$(locale -uU)

export EDITOR=nano
export CLICOLOR=1
export TERM=xterm-color
export LSCOLORS=DxFxcxdxBxegedbxHxHcHd
export LS_COLORS="di=01;33;40:ln=01;95;40:so=32;40:pi=33;40:ex=01;91;40:bd=34;46:cd=34;43:su=31;40:sg=01;97;40:tw=01;97;42:ow=01;97;43:"

alias ls="ls --color=auto"
alias tree="tree -C"

# This file is not read by bash(1) if ~/.bash_profile or ~/.bash_login
# exists.
#
# if running bash
if [ -n "${BASH_VERSION}" ]; then
  if [ -f "${HOME}/.bashrc" ]; then
    source "${HOME}/.bashrc"
  fi
fi
```

To apply the changes  
`$ source .profile`

If you don't have `tree` installed  
`$ apt-cyg install tree`

Now try to do a `ls -la` or a `tree -L 1 /usr` and you should have some nice colors in your terminal.

This is mainly about editing your `.profile` to add environment variables, if you want a custom color scheme use the [LSCOLORS configurator](http://geoff.greer.fm/lscolors/), also look at [Configuring LS_COLORS](http://www.bigsoft.co.uk/blog/index.php/2008/04/11/configuring-ls_colors) and [Colorizing the Terminal](http://krypted.com/tag/lscolors/).

If you can not or struggle to apply such configuration you should stop here, not trying to discourage you but what's coming next is much much more complex and so maybe you should get familiar with the Bash Shell and the Terminal first (you can find tons of tutorial online).

#### Java and Flex SDK

TODO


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

