All about projectors or static binaries.

Introduction
------------

A projector allow you to build your ActionScript 3.0 source code into a portable one-file binary and deploy it by just copying it to the target machine.

The binary only dependency is libc (or msvcrt) and doesn't require Redtamarin to be installed on the machine.

Redtamarin projectors support the following architectures
  - Windows 32-bit (win32)
  - Windows 64-bit (win64)
  - Mac OS X 32-bit (darwin-i386)
  - Mac OS X 64-bit (darwin-amd64)
  - Linux 32-bit (i386)
  - Linux 64-bit (amd64)

Other names for "projector"
  - static binary
  - one-file binary
  - independent executable
  - no-dependencies executable
  - self-contained executable

So, what is a projector really?  
It is simply a runtime that embed pre-compiled code and run it by default.

In our case the runtime can be any **redshell** executable  
and pre-compiled code can be any ABC or SWF files using the Redtamarin API.


#### FAQ

**Q: Do I have to compile the AS3 code?**  
A: yes, if you want to run AS3 without compiling the code  
see [shell scripts](ShellScript)

**Can I embed only one ABC file?**  
A: yes

**Can I embed multiple ABC files?**  
A: yes, by combining them in one SWF file

**Can I embed multiple SWF files?**  
A: no

**Can I embed a Flash produced SWF file?**  
A: not with the redshell projectors,  
yes with the Flash Standalone projectors





History
-------


How it Works with Flash
-----------------------


How it Works with Redtamarin
----------------------------


Compiler Support
----------------


Redtamarin Runtime Support
--------------------------


Tooling
-------

redbean
