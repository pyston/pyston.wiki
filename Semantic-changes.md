## Notable changes

Pyston is API-compatible with stock Python but not ABI-compatible, which means that you will need to recompile extension modules.  This should "just work", but there are some libraries (tensorflow, pytorch) that do not provide automatic ways of recompiling due to the difficulty of building those extensions.  We'll be working with the library maintainers to produce builds for Pyston.

We removed a number of debugging features from Python since they are costly even when not used. These are mostly used to debug the operation of CPython itself, not debug user code, and we believe can be turned off for production use:
- TraceMalloc has been removed
- Allocator hooks have been removed
- PyErr_BadInternalCall has been removed
- _Py_CheckFunctionResult has been removed

We think of Pyston as an "optimized build" in the same way that an optimized binary will be harder to debug than a debug-enabled binary.  If you want the removed features you can use the "debug build" of stock Python because they are interchangeable.

Recursion-limit-checking has been changed to now check the size of the C stack rather than the height of the Python stack. This makes the checking much faster but means that the limit is now approximate. The `sys.{get,set}recursionlimit` functions still take their argument as a number of Python stack frames, but it is internally converted to a number of C bytes that is chosen to provide at least the number of requested stack frames.

## Minor changes

We changed some things that we consider implementation-dependent:
- The number of comparisons done during attribute lookups
- The amount and order of memory allocation calls
- The exact format of certain error messages
- We allow bytecodes to run between settrace callbacks if they cannot cause arbitrary behavior
- gdb macros need to be updated

We have some changes that are theoretically visible but should only matter if you poke around at the Python internals:
- You cannot change the default frame evaluation function, since we use that to insert our JIT
- We added fields to PyCodeObject, PyModuleObject, PyDictObject, and PyHeapTypeObject (we are API compatible but not ABI compatible)
- We assume tp_flags does not change (except for VALID_VERSION_TAG)

&nbsp;

Pyston has slightly different semantics about when external updates to a frame's locals become visible to that frame. In particular this code:

```python
def f():
  x = 0
  print(x, change_x_to_1(), x)
```

prints `0, None, 1` in CPython, and in certain rare cases can print `1, None, 1` in Pyston.