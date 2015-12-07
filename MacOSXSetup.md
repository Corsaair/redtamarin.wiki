Mac OS X Setup
==============

Everything you have to install and setup to be able to compile Redtamarin under Mac OS X.


The Basic
---------

We are installing a **Mac OS X 10.10 Yosemite**,  
but it should also work with a Mac OS X 10.11 El Capitan (not tested).

Once the system is installed, update  
"Apple" menu (top-left) then "Software Update...".

The "optional", install whatever you need as a developer like Google Chrome, Flash Debug version, Adobe AIR, your preferred code editor, etc. 


The Development Stack
---------------------

From that point, we install what we consider the "essential", and yes it will certainly be biased toward specific tools but it's what we're going with because we know it works, if you don't install those for whatever reasons we will not be able to help or support you.


#### Basic

Install [Google Chrome](https://www.google.com/chrome/)  
For Mac OS X 10.6 or later

Install [Sublime Text 2](http://www.sublimetext.com/2)  
OS X (OS X 10.6 or later is required)

Install Xcode 7.1.1 (or latest version)  
you need an [Apple developer account](https://developer.apple.com/) (free, you just need the Apple ID)  
then go to the [Apple developer downloads](https://developer.apple.com/downloads/)  
sign in with this account and download the following
  - [Xcode 7.1.1](http://adcdownload.apple.com/Developer_Tools/Xcode_7.1.1/Xcode_7.1.1.dmg) (4.2 GB)
  - [Command Line Tools (OS X 10.10) for Xcode 7.1](http://adcdownload.apple.com/Developer_Tools/Command_Line_Tools_OS_X_10.10_for_Xcode_7.1/Command_Line_Tools_OS_X_10.10_for_Xcode_7.1.dmg) (~160MB)

**note:**  
If you are already using another Xcode (like 6.4 or earlier), you can install different Xcodes in parallel, just rename your current `/Applications/Xcode.app` to `/Applications/Xcode 6.4.app`.


#### Command-line

Everything is in place you already have a Terminal and a Bash Shell.

But we are missing a package manager for OS X, and there are more than one to chose from, the more popular are: [Fink](http://www.finkproject.org/), [MacPorts](https://www.macports.org/) and [Homebrew](http://brew.sh/).

If you never installed such package manager follow our lead but if you're already using one of those above there is big chance that our choice will not please you.

We decided to go with **MacPorts** and support only compilation problems related to MacPorts,
and we highly advise you to not mix different package managers on one system.

That said, even if you curse us because you prefer Fink or Homebrew or anything else, you can keep using them but if you run into problems you will have to support yourself.

Why do we chose MacPorts?
  - biggest selection of packages / ports
  - in general very up to date
  - nice [variant system](https://guide.macports.org/#development.variants)  
    that let us customise stuff
  - easy to use as `apt-get`  
    (even if fink feel more debian)
  - the big selection of GCC compilers
  - leave the `/usr/local` alone

Follow [MacPorts install instructions](https://www.macports.org/install.php)  
and install MacPorts for [OS X 10.10 Yosemite](http://downloads.sourceforge.net/project/macports/MacPorts/2.3.4/MacPorts-2.3.4-10.10-Yosemite.pkg).


To open the Terminal, run "/Applications/Utilities/Terminal.app".

You should get a prompt looking like this
```bash
machine:~ username$
```

First let's update our package definitions  
`$ sudo port selfupdate`  
and upgrade outdated packages  
`$ sudo port upgrade outdated`


Now let's install some tools  
`$ sudo port install wget`  
`$ sudo port install tree`  
`$ sudo port install subversion`  
`$ sudo port install git-core +credential_osxkeychain +svn`  
`$ sudo port install mercurial`

If you need to search for a particular package  
`$ port search --name --line --regex '^gcc\d*$'`  
(regex could be whatever you need: `'^gcc\d*$'`, `'^gcc.*$'`, `'.*gcc.*$'`, etc.)  
you'll get some results
```
gcc5	5.2.0	lang	The GNU compiler collection
gcc6	6-20151129	lang	The GNU compiler collection, prerelease BETA
gcc43	4.3.6	lang	The GNU compiler collection
gcc44	4.4.7	lang	The GNU compiler collection
gcc45	4.5.4	lang	The GNU compiler collection
gcc46	4.6.4	lang	The GNU compiler collection
gcc47	4.7.4	lang	The GNU compiler collection
gcc48	4.8.5	lang	The GNU compiler collection
gcc49	4.9.3	lang	The GNU compiler collection
gcc410	5-20140817	lang	this port is only a stub and has been made obsolete by gcc5
```

#### Configuring your environment

TODO

Because you have installed macports you should see something like that in your `.profile`
```bash
##
# Your previous /Users/zwetan/.profile file was backed up as /Users/zwetan/.profile.macports-saved_2015-12-07_at_04:53:58
##

# MacPorts Installer addition on 2015-12-07_at_04:53:58: adding an appropriate PATH variable for use with MacPorts.
export PATH="/opt/local/bin:/opt/local/sbin:$PATH"
# Finished adapting your PATH environment variable for use with MacPorts.
```


#### About Terminal, Shell and dotfiles


#### Java

##### Java SDK

##### Ant

##### Flex SDK


#### GCC

##### Building Tools

#### SDK

TODO

Redtamarin
----------

We want to work from a folder named "work"
  - open the Terminal
  - go to the C drive  
    `$ cd /`
  - create the directory "work"  
    `$ mkdir work`

TODO

Misc.
-----

#### Hardware

This is not related to the [Hardware Setup](HardwareSetup) based on the Gigabyte GB-BXBT-2807.

Because you can install Mac OS X only on Apple hardware then you need some apple hardware.

Any mac would do as long as you can install Mac OS X 10.10, be careful some older mac hardware can not install anything, see [Which Macs can run OS X Yosemite?](http://www.macworld.com/article/2834512/which-macs-can-run-os-x-yosemite.html).

Apple’s list of Macs that will support Yosemite:
  - iMac (Mid-2007 or later)
  - MacBook (13-inch Aluminum, Late 2008), (13-inch, Early 2009 or later)
  - MacBook Pro (13-inch, Mid-2009 or later), (15-inch, Mid/Late 2007 or later), (17-inch, Late 2007 or later)
  - MacBook Air (Late 2008 or later)
  - Mac Mini (Early 2009 or later)
  - Mac Pro (Early 2008 or later)
  - Xserve (Early 2009)

Here we use a Mac Mini (Late 2012) with an Intel i7 (quad core) and 16GB of RAM,
but lower options (2GB of RAM) or older macs should work too (not tested).