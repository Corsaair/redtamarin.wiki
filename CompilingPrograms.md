Compiling Programs
==================

Redtamarin is not a compiler.

The Redtamarin shell or **redshell** can interpret 3 types of file
- **ABC** files  
  ActionScript ByteCode binaries
- **SWF** files  
  Shockwave Flash binaries
- **ActionScript 3.0** files  
  raw AS3 source code (not compiled)


Obtain a Compiler
-----------------

You will need to download and install either
- the **Redtamarin SDK**
- the **Adobe Flex SDK**
- the **Apache Flex SDK**
- the **Adobe AIR SDK**

All those SDK and compilers depends on Java so you will need to have Java installed.

### The Redtamarin SDK

Our SDK provide `asc.jar` and `asc2.jar` as well as the **redbean** command-line tool.

Those are the strict minimum and the easiest tools to compile for redtamarin under Windows, Mac OS X and Linux.

[Download Redtamarin SDK](http://download.redtamarin.com/).

**note:**  
`asc.jar` is a special old version used during the development of `tamarin-redux`  
that is more convenient for us to compile native libraries.  
[ftp://ftp.mozilla.org/pub/js/tamarin/builds/asc/latest/asc.jar](ftp://ftp.mozilla.org/pub/js/tamarin/builds/asc/latest/asc.jar) (not available anymore)  
[https://ftp.mozilla.org/pub/js/tamarin/builds/asc/latest/asc.jar](https://ftp.mozilla.org/pub/js/tamarin/builds/asc/latest/asc.jar)  
`asc2.jar` is a ASC v2 taken from the CrossBridge project.  
[crossbridge/tools/lib/](https://github.com/adobe-flash/crossbridge/tree/master/tools/lib)


### The Adobe Flex SDK

The project started in 2006 and then Flex was donated to the Apache Software Foundation at the end of 2011.

You can still find the Flex SDK v4.6 on Adobe site, as it is the one installed by default with Flash Builder 4.6, 4.7, etc.

[Download Adobe Flex SDK](http://www.adobe.com/devnet/flex/flex-sdk-download.html).

### The Apache Flex SDK

Since 2011, after an incubation period, the Flex project is officially maintained by the Apache Foundation.

[Download Apache Flex SDK](http://flex.apache.org/download-binaries.html).

### The Adobe AIR SDK

Adobe keep developing and releasing a AIR SDK which contains the ActionScript Compiler 2.0.

[Download Adobe AIR SDK](http://www.adobe.com/devnet/air/air-sdk-download.html).

Compiling with Java
-------------------

You can reuse any `asc.jar` from any SDK, any should work by default.

But depending on which SDK you use the ASC may have slightly different options and/or capabilities (which would only matter if you do super duper advanced stuff).

The ActionScript Compiler can be invoked in different ways

`$ java -jar asc.jar [options] myfile.as`

`$ java -classpath asc.jar macromedia.asc.embedding.ScriptCompiler [options] myfile.as`

Here some examples:

`$ java -jar asc.jar -AS3 -import builtin.abc -import toplevel.abc helloworld.as`

`$ java -jar asc.jar -abcfuture -builtin -apiversioning -import builtin.abc shell_toplevel.as Domain.as ByteArray.as ...`

`$ java -ea -DAS3 -DAVMPLUS -classpath asc.jar macromedia.asc.embedding.ScriptCompiler -abcfuture -builtin -apiversioning -import builtin.abc -out shell_toplevel shell_toplevel.as Domain.as ByteArray.as ...`

Some functionalities can be only activated using the ASC 2.0, for example if you need to use fastmem op (see [Faster byte array operations with ASC2](http://www.adobe.com/devnet/air/articles/faster-byte-array-operations.html)).


Important Things to Know
------------------------

TODO
