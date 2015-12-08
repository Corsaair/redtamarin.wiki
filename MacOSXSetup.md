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

If you never installed such package manager follow our lead (it will be all fine I promise) but if you're already using one of those above there is a high probability that our choice will not please you.

We decided to go with **MacPorts** and support only compilation problems related to MacPorts.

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

Don't try to install and mix different package managers on one system
  - if you have no package manager just install macports
  - if you already have another package manager  
    try to install the same tools  
    (eg. tree, wget, etc.)

Follow [MacPorts install instructions](https://www.macports.org/install.php)  
and install MacPorts for [OS X 10.10 Yosemite](http://downloads.sourceforge.net/project/macports/MacPorts/2.3.4/MacPorts-2.3.4-10.10-Yosemite.pkg).

If you're not familiar at all with MacPorts,  
read [Using MacPorts Quick Start](https://trac.macports.org/wiki/UsingMacPortsQuickStart).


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
`$ sudo port install bash_completion`  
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

**note:**  
You don't need to install `make` with macports as it was already installed by the Command Line Utilities.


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

To obtain something like that
```bash

export EDITOR=nano
export CLICOLOR=1
export TERM=xterm-color
export LSCOLORS=DxFxcxdxBxegedbxHxHcHd
export LS_COLORS="di=01;33;40:ln=01;95;40:so=32;40:pi=33;40:ex=01;91;40:bd=34;46:cd=34;43:su=31;40:sg=01;97;40:tw=01;97;42:ow=01;97;43:"

export PORT_HOME=/opt/local

export PATH=$PORT_HOME/bin:$PORT_HOME/sbin:$PATH

alias ls="ls --color=auto"
alias tree="tree -C"

if [ -f /opt/local/etc/bash_completion ]; then
  . /opt/local/etc/bash_completion
fi
```

Because you have installed macports you should see something like that in your `.profile`
```bash
##
# Your previous /Users/zwetan/.profile file was backed up as /Users/zwetan/.profile.macports-saved_2015-12-07_at_04:53:58
##

# MacPorts Installer addition on 2015-12-07_at_04:53:58: adding an appropriate PATH variable for use with MacPorts.
export PATH="/opt/local/bin:/opt/local/sbin:$PATH"
# Finished adapting your PATH environment variable for use with MacPorts.
```

To apply the changes  
`$ source .profile`

If you don't have `tree` installed  
`$ port install tree`

Now try to do a `ls -la` or a `tree -L 1 /usr` and you should have some nice colors in your terminal.

This is mainly about editing your `.profile` to add environment variables, if you want a custom color scheme use the [LSCOLORS configurator](http://geoff.greer.fm/lscolors/), also look at [Configuring LS_COLORS](http://www.bigsoft.co.uk/blog/index.php/2008/04/11/configuring-ls_colors) and [Colorizing the Terminal](http://krypted.com/tag/lscolors/).

If you can not or struggle to apply such configuration you should stop here, not trying to discourage you but what's coming next is much much more complex and so maybe you should get familiar with the Bash Shell and the Terminal first (you can find tons of tutorial online).

#### About Terminal, Shell and dotfiles

If you use `ssh` to connect to a remote machine,  
it will read your `.profile` because you "login".

Normally, opening the Terminal.app should nto read the `.profile`
because you are already logged in, but Apple default is to open
the terminal as a login shell (If I remember well).

That's good for us as we define all our config etc. in the `.profile`  
so in this case it is already done for us.

Let's check anyway  
  - go to "Terminal / Preferences ..."
  - in the "General" tab check that  
    "Shells open with (*) Default login shell"  
    is indeed selected
  - and in the "Profiles" tab, under "Advanced"  
    be sure that "Declare terminal as:" is set to  
    `xterm-256color`


#### Java

We need Java to run **Ant** and compile with the **Flex SDK**.


##### Java SDK

First check if you have java (it could be there if you upgraded from earlier version of OS X)
`$ java -version`  
if you don't have it it will say  
`No Java runtime present, requesting install.`  
if you click on "More Info" it will redirect you to the Oracle website.

Download a recent Java SDK (minimum Java 1.6)  
[http://java.sun.com/javase/downloads/index.jsp](http://java.sun.com/javase/downloads/index.jsp)  
[http://www.oracle.com/technetwork/java/javase/downloads/index.html](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

For example download [Java SE 8u65 / 8u66 SDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)  
be sure to download the **Mac OS X x64** version  
[Java SE Development Kit 8u66](http://download.oracle.com/otn-pub/java/jdk/8u66-b17/jdk-8u66-macosx-x64.dmg)  
once you clicked "Accept License Agreement",  
click the link and it will download `jdk-8u66-macosx-x64.dmg`.

Install `jdk-8u66-macosx-x64.dmg`.

To be able to use Java from the command-line we need to configure our environment

  - Open a Terminal
  - go to your home directory  
    `$ cd ~` or `$ CD $HOME`
  - check if you have a `.profile`  
    `$ ls -la`
    - if not, create a `.profile`  
      `$ touch .profile`
  - edit it  
    `$ nano .profile`


```bash
export JAVA_HOME=`/usr/libexec/java_home`

export PATH="$JAVA_HOME/bin;$PATH"
```
**note:**  
`/usr/libexec/java_home` is that magic think that will find out the installation path of java  
you can try for yourself: `$ /usr/libexec/java_home`  
also each time you update java it will automatically find the new one

Apply the changes  
`$ source .profile`

Test Java  
`$ java -version`

You should obtain something like  
```bash
java version "1.8.0_66"
Java(TM) SE Runtime Environment (build 1.8.0_66-b17)
Java HotSpot(TM) 64-Bit Server VM (build 25.66-b17, mixed mode)
```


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