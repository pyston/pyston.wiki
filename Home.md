# Using Pyston

Using Pyston should just be a matter of downloading one of our releases and running the resulting binary instead of `python`.  Please let us know on our [Discord](https://discord.gg/S7gsqnb) if you have any issues.

## C extensions

Pyston has full API compatibility with CPython C extensions, but is configured to rebuild them when installed.  This typically just works, but there are some libraries that don't provide a way to recompile their C extensions (ex mypy, pytorch, tensorflow).  Pyston provides a mechanism for force-loading CPython extensions: pass the `PYSTON_UNSAFE_ABI=1` environment variable to Pyston.  You will need to pass this flag to `pip install` so that we will search for a CPython-compiled package, and then also pass the flag to `pyston` to enabled loading of CPython-compiled modules.  Passing this flag introduces a chance of memory corruption, which while very unlikely is a theoretical possibility, so it should only be used for testing.

## Other flags

We offer a couple environment variables you can use to adjust our heuristics to your workload:
- `JIT_MIN_RUNS`: Ten times the number of function calls before we JIT a function.  Default: 2000
- `JIT_MAX_MEM`: The maximum number of bytes to allocate for JIT'd code.  Default: 100MB