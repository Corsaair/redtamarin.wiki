Features and Limitations
========================

All the Pros and Cons of using such thing as Redtamarin.



Features
--------

**What come with the platform `AVM2+AS3`**

  - using the ActionScript 3.0 language
    - low barrier to entry
    - rapid flexible development
    - familiar (C syntax, similar to Java)
    - pervasive (the web wouldn't compile)
  - using AVM2 goodness
    - open source (Tamarin, Avmplus)
    - safe, predictable and efficient
    - cross-platform
      - support multiple architectures  
        Intel, PPC, ARM, etc.
      - support multiple operating systems  
        Windows, macOS, Linux, etc.
      - support 32-bit and 64-bit
    - fast startup speed
      - starts faster than Java
      - starts faster than Node.js
    - memory consumption footprint
      - single redtamarin process is ~5MB
      - less than Java
      - less than Node.js
    - just-in-time compiler
    - garbage collector
    - debugging
    - bytecode
    - Run-time engine
    - used for more than a decade in Flash and Adobe AIR
    - supports AS3
    - supports JS (ECMA-262 3rd ed)
    - support E4X
  - using pre-existing tooling
    - Flash Builder IDE
      - syntax completion from `SWC`
      - compile from the IDE
    - Flex SDK
      - open source
      - compilers (`ASC`, `MXMLC`, `COMPC`)
    - Debuggers
    - Scout CC
  - reuse Flash Platform technology
    - ActionScript Bytecode (ABC)
    - SWF, SWC formats
    - `ByteArray`
      - multiple instances
      - shareable between workers
    - Actionscript Message Format (AMF)
      - fast and extremely efficient
      - binary format
      - serialisation / deseralisation
      - support types
    - Concurrency
      ActionScript Workers
    - etc.

<br/>

**What come with the `Redtamarin`**

  - Cross-platform API
    - C API
    - Redtamarin Native Library API (RNL)
    - AVMGlue API  
      open source implementation of  
      the Flash and Adobe AIR API
  - cross-platform runtime
    - Windows, macOS, Linux
    - 32-bit, 64-bit
  - Tools
    - redshell
    - redtamarin
    - redbean
    - as3shebang
  - CLI support
    - shell scripts
    - interactive shell
    - command-line executables
    - daemons / background services
  - Server-side support
    - CGI
    - FastCGI (planed)
    - Multi-threaded (planed)
    

Limitations
-----------