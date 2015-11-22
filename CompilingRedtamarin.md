Compiling Redtamarin
====================

As a whole Redtamarin compile a lot of different things
  - the ABC files: `builtin.abc`, `shell_toplevel.abc` and `redtamarin.abc`
  - the Component/SWC file: `redtamarin.swc`
  - the documentation (asdoc)
  - the C/C++ sources
  - etc.

Building Tamarin
----------------

The original build is explained here: [Tamarin build documentation](https://developer.mozilla.org/en-US/docs/Archive/Mozilla/Tamarin/Tamarin_Build_Documentation).

We are still using it, so you will need those dependencies:
  - Python 2.5 or later
  - GNU make 3.81 or later  
    (GNU make 3.80 does not work. Nor does any other brand of make.)

Building Redtamarin
-------------------

The Redtamarin build is based on [Ant](http://ant.apache.org/) and drive many different build systems.

**Dependencies and prerequisites:**

  - Java 1.6 or later
  - Python 2.5 or later
  - Ant 1.8 or later
  - GNU make 3.81 or later
  - Git and/or Subversion/Svn
  - `asc.jar` and `asc2.jar`  
    (included in `src/utils/`)
  - Adobe or Apache Flex SDK
  - a 64-bit Operating System  
    the build will work under a 32-bit OS  
    but you will not be able to build the 64-bit targets.
  - one or more Operating System Setup


**Windows Setup:**

  - Windows 7 64-bit  
    Windows 8/8.1 64-bit should work too
  - [Cygwin](http://www.cygwin.com/)
  - Microsoft Visual Studio
    - [Visual C++ 2008 Express Edition](https://go.microsoft.com/?linkid=7729279)
    - Visual C++ 2010 Express Edition (can not find a link)
    - [Visual Studio Community 2015](https://www.visualstudio.com/downloads/download-visual-studio-vs) (untested for now, need to update)
  - configure cygwin bash, edit your `.bash_profile`  
    ```bash
# NOTE: The INCLUDE, LIB and LIBPATH must contain windows path information and separator and not cygwin paths.
VS_HOME_PATH="/c/Program Files/Microsoft Visual Studio 9.0"
VS_HOME="c:\Program Files\Microsoft Visual Studio 9.0"

export PATH="$VS_HOME_PATH/Common7/IDE:$VS_HOME_PATH/VC/bin:$VS_HOME_PATH/Common7/Tools:$VS_HOME_PATH/VC/VCPackages:$PATH"
export INCLUDE="$VS_HOME\VC\atlmfc\include;$VS_HOME\VC\include;C:\Program Files\Microsoft SDKs\Windows\v6.0A\Include;"
export LIB="$VS_HOME\VC\atlmfc\lib;$VS_HOME\VC\lib;C:\Program Files\Microsoft SDKs\Windows\v6.0A\Lib"
export LIBPATH="$VS_HOME\VC\atlmfc\lib;$VS_HOME\VC\lib;C:\Program Files\Microsoft SDKs\Windows\v6.0A\Lib"
```
  - you have to run the build from cygwin bash  
    a normal DOS prompt will not work  
    a PowerShell prompt will not work


**Mac OS X Setup:**

  - Mac OS X 10.10  
    Mac OS X 10.11 should work too
  - Xcode 7.1
  - Command Line Tools (OS X 10.10) for Xcode 7.1


**Linux Ubuntu Setup:**

  - Linux Ubuntu 14.04 LTS  
    later version of Ubuntu should work too
  - build-essential  
    `$ sudo apt-get install build-essential`

How To Build
------------

TODO
