Here an overview of all the libraries.

clib
----
**native** / **embedded** / **cross-platform** / [sources](https://github.com/Corsaair/redtamarin/tree/master/src/as3/C)

The "C library"  
based on the [C standard library](https://en.wikipedia.org/wiki/C_standard_library) which
> [...] is the standard library for the C programming language,  
> as specified in the ANSI C standard.

and [POSIX](https://en.wikipedia.org/wiki/POSIX) (Portable Operating System Interface) which  
> [...] is a family of standards specified by the IEEE Computer Society for maintaining compatibility  
> between operating systems. POSIX defines the application programming interface (API),  
> along with command line shells and utility interfaces, for software compatibility with  
> variants of Unix and other operating systems.

We took the different functions, structures, constants, macros, etc.  
that you can find for ISO C / ANSI C and POSIX, and we  
implemented a good part of them (not all of them) for ActionScript 3.0.

It is a mix of native definitions and AS3 code structure  
[see the sources for yourself](https://github.com/Corsaair/redtamarin/tree/master/src/as3/C).

It is more or less "standard", a lot of things have been adapted to work in the AS3 logic,
but still, if you know **C** or want to port some C functions in AS3.

This **clib** is embedded in the **redshell** runtime so you will have access to it without the need to load an ABC library.

rnlib
-----
**native** / **embedded** / **cross-platform** / [sources](https://github.com/Corsaair/redtamarin/tree/master/src/as3/shell)

The **Redtamarin Native Library** (RNL) is a cross-platform native API.

This library is similar to the "Flash API" or "AIR API" but in the Redtamarin world (eg. the command-line).

This library is defined in the **shell** package and define classes like `Program`, `Domain`, `FileSystem`, `OperatingSystem`, etc.

This **rnib** is embedded in the **redshell** runtime so you will have access to it without the need to load an ABC library.

avmglue
-------
**native** / **embedded** / **cross-platform** / [sources](https://github.com/Corsaair/redtamarin/tree/master/src/as3/flash)

This is our own implementation of the **Flash Platform API**, eg. the "Flash API" and the "AIR API".

This library is defined in the **flash** package and define classes based on their official definitions and signatures (from the Flash/AIR documentation).

This **avmglue** is embedded in the **redshell** runtime so you will have access to it without the need to load an ABC library.

betalib
-------
**actionscript-3** / **embedded** / [sources](https://github.com/Corsaair/betalib)

The beta library is an incubator for ActionScript 3.0 source code to be embedded in future releases of the redtamarin binaries (eg. the redshell).

This **betalib** is embedded in the **redshell** runtime so you will have access to it without the need to load an ABC library.

ansilib
-------
**actionscript-3** / [sources](https://github.com/Corsaair/ansilib)

TODO

httplib
-------
**actionscript-3** / [sources](https://github.com/Corsaair/httplib)

TODO

markdownlib
-------
**actionscript-3** / [sources](https://github.com/Corsaair/markdownlib)

TODO

uaparserlib
-------
**actionscript-3** / [sources](https://github.com/Corsaair/uaparserlib)

TODO

clilib
-------
**actionscript-3** / [sources](https://github.com/Corsaair/clilib)

Command-line utilities library.

In general classes and other helpers to build [CLI](https://en.wikipedia.org/wiki/Command-line_interface) tools.