Native Definitions
==================

Everything there is to know and other notes to write native definitions.

Introduction
------------

An ActionScript 3.0 definition can be a `Class`, an `Interface`, a variable, a function, a constant, etc.

A native definition is a definition that is implemented either natively in C/C++, or in pure ActionScript 3.0 or a bit of both.

What makes it native is that the implementation is embedded in the runtime (the Redtamarin shell).

Here few properties of a native definition:

  - it is initialised before any user code
  - it is available at all time
  - if there is a bug it will most likely crash the runtime  
    and prevent any user code to run

Naming
------

Any definition must be unique, especially class name.

Even when a class definition is isolated by its package, the class name need to be unique.

For example: a `FileStream` class

You can not have `flash.filesystem.FileStream` and `shell.streams.FileStream`
it will creates a name collision.

Why?  
When we run the `nativegen.py` script to generates glue code for those native definitions
it creates a "shell manifest", so the shell can access from the C/C++ frontend any definitions

see `generated/shell_toplevel.h`   
```cpp
class shell_toplevelClassManifest : public avmplus::ClassManifestBase
{
    friend class avmplus::AvmCore;
    friend class avmplus::IntVectorClass;
    friend class avmplus::UIntVectorClass;
    FLOAT_ONLY(friend class avmplus::FloatVectorClass;)
    FLOAT_ONLY(friend class avmplus::Float4VectorClass;)
    friend class avmplus::DoubleVectorClass;
    friend class avmplus::ObjectVectorClass;
private:
    REALLY_INLINE shell_toplevelClassManifest(avmplus::ScriptEnv* e) : ClassManifestBase(168, e) { }
    REALLY_INLINE static shell_toplevelClassManifest* create(avmplus::ScriptEnv* e) { return new (MMgc::GC::GetGC(e), MMgc::kExact, sizeof(ClassClosure*)*167) shell_toplevelClassManifest(e); }
public:
    //...
    REALLY_INLINE GCRef<avmplus::FileStreamClass> get_FileStreamClass() { return (avmplus::FileStreamClass*)(lazyInitClass(avmplus::NativeID::abcclass_flash_filesystem_FileStream)); }
    //...
    REALLY_INLINE GCRef<avmplus::FileIOStreamClass> get_FileIOStreamClass() { return (avmplus::FileIOStreamClass*)(lazyInitClass(avmplus::NativeID::abcclass_shell_streams_FileIOStream)); }
   //...
};
```





