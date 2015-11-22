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

#### Public sdk/ndk Setup

To build Tamarin for Android you will need an sdk/ndk. The setup procedure below creates an android sdk/ndk entirely from publicly available sources. This sdk/ndk *must* be used if you've cloned tamarin at changeset 5844:92ad3ca84a0b or later and will be using the cross-compile build method.

Steps to create a public sdk/ndk tree on a Mac:

  - Create an sdk/ndk top folder under your main volume named /android-public.
  - Download the Android 2.3.3 Mac sdk zip file from [http://developer.android.com/sdk/index.html](http://developer.android.com/sdk/index.html).  
    Unzip to your sdk/ndk top folder.  
    Make sure it's named 'android-sdk-mac_86'.
  - Download the r5b Mac ndk zip file from [http://developer.android.com/sdk/ndk/index.html](http://developer.android.com/sdk/ndk/index.html).  
    Unzip to your sdk/ndk top folder.  
    Rename this folder to 'android-ndk'.
  - Run the Android SDK/AVD Manager at `/android-public/android-sdk-mac_86/tools/android`  
    and add Android SDK Platform-tools (to get adb),  
    SDK Platform Android 2.3.3,  
    and API 10 (samples and docs are optional).  
    If you have trouble starting the app try this:  
    `$ export ANDROID_SWT=$ANDROID_BUILD_TOP/android-sdk-mac_86/tools/lib/x86_64`  
    where `$ANDROID_BUILD_TOP` is the full path to your sdk/ndk top folder
  - Get the openssl-0.9.8r.tar (openssl-1.0.0c.tar.gz won't work) openssl files  
    from http://www.openssl.org (use the Source link on the left).  
    Unzip the file and put the /openssl main folder under your sdk/ndk top folder.  
    Make sure its name is just "openssl".  
    Then build as follows:
    - Replace the Makefile in the main folder with the one attached to this page.
    - Change the variable `ANDROID_DEVICE` in the makefile (near line 65) to point to your sdk/ndk top folder.
    - Find the two instances of "android-ndk" and make sure they match your ndk's name (they should already).
    - In a terminal window change to your /openssl folder and run make build_libs to create the necessary 'libcrypto.a' and 'libssl.a' static libraries.  
    Alternatively, run make, in which case the process will complete with errors when it tries to create the shared lib crt0.o:  
    ```bash
$ /android-public/android-ndk/toolchains/arm-eabi-4.4.0/prebuilt/darwin-x86/bin/../lib/gcc/arm-eabi/4.4.0/../../../../arm-eabi/bin/ld: crt0.o: 
No such file: No such file or directory collect2: ld returned 1 exit status 
make[2]: *** [link_app.] Error 1 
make[1]: *** [openssl] Error 2 
make: *** [build_apps] Error 1
```  
    You can ignore these errors. The necessary static files 'libcrypto.a' and 'libssl.a' are made correctly and are present in the /openssl folder.  
    More information on why this happens on Mac OS is here: http://developer.apple.com/library/mac/#qa/qa2001/qa1118.html
  - Create a /frameworks/base/opengl/include/EGL folder under your sdk/ndk top folder.  
    Get the ersion 1.4 EGL header files (egl.h, eglext.h and eglplatform.h) from http://www.khronos.org/registry/egl/ and save or copy them there. 

#### Build Tamarin Release Shell

  - Get tamarin-redux
  - Export the following variables into the environment  
```bash
$ export ANDROID_TOOLCHAIN=<full path to your android sdk/ndk top folder>
$ export ANDROID_NDK=$ANDROID_TOOLCHAIN/android-ndk
$ export ANDROID_NDK_BIN=$ANDROID_NDK/toolchains/arm-linux-androideabi-4.4.3/prebuilt/darwin-x86/bin
$ export ANDROID_SDK=$ANDROID_TOOLCHAIN/android-sdk-mac_86
$ export PATH=$PATH:$ANDROID_SDK/platform-tools:$ANDROID_NDK_BIN
```
  - Example commands to build Tamarin:  
```bash
$ hg clone http://hg.mozilla.org/tamarin-redux  
$ cd tamarin-redux  
$ mkdir objdir-release  
$ cd objdir-release  
$ ../configure.py --arm-arch=armv7-a --target=arm-android  
$ make
```  
  To make a debug shell use this command:  
    `$ ../configure.py --enable-debug --arm-arch=armv7-a --target=arm-android`


### Using Cross-Platform scripts in CYGWIN on Windows:

**Prerequisites:** You need Python 2.5 or later and GNU make 3.81 or later. (**GNU make 3.80 does not work.** Nor does any other brand of make.)

**Setup:**

  - If you normally work in a cygwin mounted place (eg /home/user/...) then you must cd around to the cygdrive path equivalent (eg /cygdrive/c/cygwin/home/user/).
  - Setup the shell environment with the following environment variables:  
```bash
# NOTE: The INCLUDE, LIB and LIBPATH must contain windows path information and separator and not cygwin paths.
VS_HOME_PATH="/cygdrive/c/Program Files/Microsoft Visual Studio 9.0"
VS_HOME="c:\Program Files\Microsoft Visual Studio 9.0"

export PATH="$VS_HOME_PATH/Common7/IDE:$VS_HOME_PATH/VC/bin:$VS_HOME_PATH/Common7/Tools:$VS_HOME_PATH/VC/VCPackages:$PATH"
export INCLUDE="$VS_HOME\VC\atlmfc\include;$VS_HOME\VC\include;C:\Program Files\Microsoft SDKs\Windows\v6.0A\Include;"
export LIB="$VS_HOME\VC\atlmfc\lib;$VS_HOME\VC\lib;C:\Program Files\Microsoft SDKs\Windows\v6.0A\Lib"
export LIBPATH="$VS_HOME\VC\atlmfc\lib;$VS_HOME\VC\lib;C:\Program Files\Microsoft SDKs\Windows\v6.0A\Lib"
```  
  With the above setup you should now be able to build:  
```bash
$ hg clone http://hg.mozilla.org/tamarin-central/
$ cd tamarin-central
$ mkdir objdir-release
$ cd objdir-release
$ python ../configure.py 
$ make
...
$ shell/avmshell.exe
shell 1.0 build cyclone
...
```


### Microsoft Visual Studio

Visual Studio 2008 (VS2008) is the preferred Windows build environment. Visual Studio 2003 and 2005 are no longer supported.

To build Tamarin:

  1. copy tamarin/platform/win32/armasm.rules to c:/Program Files/Microsoft Visual Studio 9.0/VC/VCProjectDefaults
  2. Build "builtin.h" following the instructions below in the section "Compiling and running applications"
  3. Do the same for shell_toplevel.h, starting in avmplus/shell, using the command "python shell_toplevel.py"
  4. open the Tamarin project file [platform/win32/avmplus2008.sln](http://hg.mozilla.org/tamarin-central/?file/tip/platform/win32/avmplus2008.sln).
  5. Choose your desired configuration and target, and build.
  6. Note: now that bug 478714 has been fixed, the name of the (shell) executable will always be "avm.exe" no matter which build configuration you select. The avm.exe file will be found in a directory reflecting your configuration choice. For example, if you chose the win32 Debug_Debugger configuration your build will be under \tamarin-redux\platform\win32\obj_9\shell\Debug_Debugger by default. Building the x64 Release_Debugger configuration will create avm.exe under \tamarin-redux\platform\win32\x64\Release_Debugger. Note the "\obj9" directory under \platform\win32 for the win32 builds and "\x64" directory under \platform\win32 for 64-bit builds; this looks a little odd but preserves previous behavior as much as possible to avoid initial disruption from the shell rename fix.

You must install VS2008 with x64 support to build the 64-bit configurations.

If you installed the Windows Mobile 6 SDK, you can build for Windows Mobile (ARM) targets.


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

