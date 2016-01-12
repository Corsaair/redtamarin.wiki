Dealing With Compilation Errors
===============================

TODO


Visual Studio
-------------

#### Disabling warnings

In general, all warnings are treated as errors,
and in some special cases we need to disable just one
or few lines generating a warning.

```c
#pragma warning(suppress:1234)
// single line of code where the warning occurs
```

```c
#pragma warning(push)
#pragma warning(disable:1234)
// some multiple lines
// where the warning occurs
#pragma warning(pop)
```