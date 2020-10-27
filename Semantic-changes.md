While we aim to be 100% compatible with CPython, there are some very minor things that we changed in Pyston:
- You cannot change the default frame evaluation function, since we use that to insert our JIT
- gdb macros need to be updated
- We make use of co_extra according to spec, but this usage is detectable and triggered a bug in CPython's test suite
- We added fields to PyCodeObject, PyModuleObject, PyDictObject, and PyHeapTypeObject
- We assume tp_flags does not change (except for VALID_VERSION_TAG)

We also changed some things that we consider implementation-dependent:
- The number of comparisons done during attribute lookups
- The amount and order of memory allocation calls
- The exact format of certain error messages
- We allow bytecodes to run between settrace callbacks if they cannot cause arbitrary behavior

The most noticeable compatibility difference between Pyston and CPython is that we changed the compatibility tags out of an abundance of caution, which means that C extensions are forced to recompile.  In theory this should not affect any semantics since we will build extensions with exactly the same behavior as CPython.  But as a practical note, some groups distribute packages that are not what you would get when building them yourself, and you will see this difference with Pyston.  (You will get the same results as if you did `pip install --no-binary` with CPython)