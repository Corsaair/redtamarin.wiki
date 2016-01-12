Dealing With Compilation Errors
===============================

TODO


Visual Studio
-------------

To target only Visual Studio compilation do this
```c
#ifdef _MSC_VER
    //something concerning MSVC only
#endif
```

#### Disabling warnings

In general, all warnings are treated as errors,
and in some special cases we need to disable just one
or few lines generating a warning.

Disabling warnings for one line
```c
#pragma warning(suppress:1234)
// single line of code where the warning occurs
```

Disabling warnings for multiple lines
```c
#pragma warning(push)
#pragma warning(disable:1234)
// some multiple lines
// where the warning occurs
#pragma warning(pop)
```

Disabling warnings for the whole file
```c
/* header stuff
in general a license */

#include <one.h>
#include <two.h>
//etc.

/**
 * We have avmplus.vcproj compiled with the /W4 warning level
 * which is quite picky.  Disable warnings we don't care about.
 */
#ifdef _MSC_VER
    #pragma warning(disable:1234) //reason of the warning
    #pragma warning(disable:1235) //reason of the warning
    #pragma warning(disable:1236) //reason of the warning
#endif

class SomeThing : public OtherThing
{
    //...
}
```