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
  - standalone executable
  - independent executable
  - no-dependencies executable
  - self-running executable
  - self-contained executable

So, what is a projector really?  
It is simply a runtime that embed pre-compiled code and run it by default.

In our case the runtime can be any **redshell** executable  
and pre-compiled code can be any ABC or SWF files using the Redtamarin API.


#### FAQ

**Q: Do I have to compile the AS3 code?**  
A: yes, if you want to run AS3 without compiling the code  
see [shell scripts](ShellScript)

**Q: Can I embed only one ABC file?**  
A: yes

**Q: Can I embed multiple ABC files?**  
A: yes, by combining them in one SWF file

**Q: Can I embed multiple SWF files?**  
A: no

**Q: Can I embed a Flash produced SWF file?**  
A: not with the redshell projectors,  
yes with the Flash Standalone projectors

**Q: Do I need Visual Studio or GCC installed?**  
A: no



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


Misc.
-----

Other languages use more or less the same principle, here a non-exhaustive list compared to our own redtamarin projectors.


| Language | Tool | Open Source | Comment          |
|----------|------|-------------|------------------|
| PHP      | [php2exe](https://code.ivysaur.me/php2exe.html) | yes | support only Windows, need Visual Studio installed |
| PHP      | [bamcompile](http://www.bambalam.se/bamcompile/) | yes | support only Windows, may need extra DLL |
| Python   | [py2exe](http://www.py2exe.org/) | yes | support only Windows |
| Python   | [exxo](https://github.com/mbachry/exxo/) | yes | support only Linux 64-bit (x86_64) |
| Ruby     | [ocra](http://ocra.rubyforge.org/) | yes | support only Windows, may need extra DLL |
| Ruby     | [RubyScript2Exe](http://www.erikveen.dds.nl/rubyscript2exe/index.html) | yes | support only Windows and Linux, Mac OS X is experimental |

Note: our focus is only on command-line executable, but other tools provide [GUI projectors](GUIProjector).