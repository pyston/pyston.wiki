# Using Pyston

Using Pyston should just be a matter of downloading one of our releases and running the resulting binary instead of `python`.  Please let us know on our [Discord](https://discord.gg/S7gsqnb) if you have any issues.

## Setuptools

Ubuntu ships with an old version of virtualenv which will in turn install an old version of setuptools.  We also bundle the same version of setuptools that stock CPython does, which is also fairly old.  We're going to bundle a newer version of setuptools in an upcoming release, and we may also configure pyston to load Ubuntu's apt-provided packages like the system python will.

For now though, the first thing you'll want to do is upgrade setuptools:
```
pip-pyston install --user --upgrade setuptools
```
This will let you `pip-pyston install` more packages.

If you use the system provided `virtualenv`, you have two options:
1) Run `pip install --upgrade setuptools` in virtualenvs created with the old system virtualenv binary before installing any packages
2) Upgrade virtualenv before running it with `sudo pip install --upgrade virtualenv` (this does not work in user mode)

## C extensions

Pyston has full API compatibility with CPython C extensions, but is configured to rebuild them when installed.  This typically just works, but there are some libraries that don't provide a way to recompile their C extensions (ex mypy, pytorch, tensorflow).  Pyston provides a mechanism for force-loading CPython extensions: pass the `PYSTON_UNSAFE_ABI=1` environment variable to Pyston.  You will need to pass this flag to `pip install` so that we will search for a CPython-compiled package, and then also pass the flag to `pyston` to enabled loading of CPython-compiled modules.  Passing this flag introduces a chance of memory corruption, which while very unlikely is a theoretical possibility, so it should only be used for testing.

## Other flags

We offer a couple environment variables you can use to adjust our heuristics to your workload:
- `JIT_MIN_RUNS`: Ten times the number of function calls before we JIT a function.  Default: 2000
- `JIT_MAX_MEM`: The maximum number of bytes to allocate for JIT'd code.  Default: 100MB