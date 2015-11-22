Tamarin build documentation
===========================

Copy of [Tamarin build documentation](https://developer.mozilla.org/en-US/docs/Archive/Mozilla/Tamarin/Tamarin_Build_Documentation) on Mozilla Developer Network.

This is for reference only, some instructions do not work anymore and most of the links are dead.

Tamarin source versions
-----------------------

The following instructions are for obtaining and building the Tamarin Central source code. For instructions on Tamarin Tracing, please see Tamarin [Tracing Build Documentation](https://developer.mozilla.org/en/Tamarin_Tracing_Build_Documentation).

Supported platforms
-------------------

Tamarin currently supports the following operating systems and/or architectures.

  - Windows 32 and 64 bit
  - Mac OSX 10.4, 10.5 on PPC
  - Mac OSX 10.5, 10.6 on Intel
  - Linux 32 and 64 bit
  - Solaris 10 on SPARC
  - Android 2.2 on ARM
  - Windows Mobile 6.5
  - MIPS (Linux)
  - SH4 (Linux)


Getting the Tamarin source
--------------------------

The Tamarin source resides in [Mercurial](http://www.selenic.com/mercurial/wiki/) at [Tamarin Central](http://hg.mozilla.org/tamarin-central).  Active development source resides at [Tamarin Redux](http://hg.mozilla.org/tamarin-redux).  In this document replace instances of tamarin-central with tamarin-redux to operate in the redux repository.  Use the following command to create a copy of the Tamarin repository:

```bash
$ hg clone http://hg.mozilla.org/tamarin-central tamarin-central
```

Tips for working with Mercurial can be found [here](https://developer.mozilla.org/en/Mercurial_FAQ).


Building Tamarin
----------------

Building Tamarin will create all the libraries for the AVMPlus and garbage collector (MMgc), and create a standalone executable (shell) for executing files in the ABC file format. Running the shell without any arguments will list the available options. Note that additional command-line arguments are only available in the debug configuration.

The [Tamarin](https://developer.mozilla.org/en/Tamarin) codebase contains a cross-platform build system for Mozilla developers. The cross-platform build system is used for daily automated build testing so it is the most reliable system.

The Tamarin codebase has the ability to build additional code which supports debugging hooks. In the XCode project, this is the Debug_Debugger and Release_Debugger configurations. The Flash Player builds Tamarin with the debugging hooks off for codesize reasons, but the Mozilla client will build Tamarin with the debugging hooks on.


### Cross-platform build (general instructions - non-android)

**Prerequisites:** You need Python 2.5 or later and GNU make 3.81 or later. (**GNU make 3.80 does not work.** Nor does any other brand of make.)

With the right prerequisites, use these commands to build Tamarin:

```bash
$ hg clone http://hg.mozilla.org/tamarin-redux/
$ cd tamarin-redux
$ mkdir objdir-release
$ cd objdir-release
$ python ../configure.py
$ make
...
$ shell/avmshell
shell 1.0 build cyclone
...
```

The AVMPlus executable is avmshell.

Optional Flags:

  - `--enable-debugger` - Debugger build
  - `--enable-debug` - Debug build

For verbose build of Tamarin, you can pass CPPFLAGS to make.

```bash
$ make CPPFLAGS=-DAVMPLUS_VERBOSE
```

#### Additional instructions for non-android cross-platform Tamarin-redux build on OSX 10.6 (Snow Leopard)

(To build Tamarin-central on Mac please see previous cross-platform instructions here: 
[https://developer.mozilla.org/index.php?title=En/Tamarin/Tamarin_Build_Documentation&revision=21](https://developer.mozilla.org/index.php?title=En/Tamarin/Tamarin_Build_Documentation&revision=21))

The bug when building on Snow Leopard ([Bug 537817](https://bugzilla.mozilla.org/show_bug.cgi?id=537817)) has been fixed in the Tamarin-redux repo. The work for that fix also included some changes to the configure.py default behavior to decouple the `--target` switch from sdk choice: 

  - There is a new switch, `--mac-sdk`, that selects the 10.4u, 10.5 or 10.6 sdk. Its options are '104u', '105' or '106' (Note: no '.')
  - If you don't pass the `--mac-sdk` switch you will get no sdk in your build.
  - If you pass `--mac-sdk=104u` you will also get gcc/g++ 4.0.
  - If you pass `--mac-sdk=105` or `--mac-sdk=106` you will get the gcc/g++ default for the machine you're building on.

Example call to build on an x86_64 machine with the 10.5 sdk:

```bash
$ ../configure.py --mac-sdk=105 --target=x86_64-darwin
```

If ASC is not set, you will need to add ASC.jar to the utils directory in Tamarin-redux ([Bug 631641](https://bugzilla.mozilla.org/show_bug.cgi?id=631641)).

  - Download [ftp://ftp.mozilla.org/pub/js/tamarin/builds/asc/latest/asc.jar](ftp://ftp.mozilla.org/pub/js/tamarin/builds/asc/latest/asc.jar)
  - Put it in `utils/`


### Building Tamarin for Android 2.3.3 on Mac

### Using Cross-Platform scripts in CYGWIN on Windows:

### Microsoft Visual Studio

### Apple XCode

### Eclipse (currently Mac only)

### Linux and Unix

Compiling and running applications
----------------------------------

Running Tamarin Tests
---------------------

Building Tamarin Windows Mobile utilities
-----------------------------------------

Tamarin BuildBot
----------------

Tamarin BuildBot TryServer
--------------------------

### How to

### TryServer etiquette

