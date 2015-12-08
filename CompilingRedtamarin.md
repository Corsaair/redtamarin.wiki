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

If you want to prepare a machine to compile and test Redtamarin
follow our detailed setup
  - [Hardware Setup](HardwareSetup)
  - [Windows Setup](WindowsSetup)
  - [Mac OS X Setup](MacOSXSetup)
  - [Linux Ubuntu Setup](LinuxUbuntuSetup)


How To Build
------------

TODO


Workflow
--------

TODO