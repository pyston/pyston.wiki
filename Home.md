# Using Pyston

Using Pyston should just be a matter of downloading one of our releases and running the resulting binary instead of `python`, though please see the following section about setuptools.  Please let us know on our [Discord](https://discord.gg/S7gsqnb) if you have any issues.

## Known issue: setuptools

We discovered late in the packaging process that there are some issues with setuptools which can cause issues with installing new packages; we will fix this in an upcoming point release.  If you see an AttributeError about "install_layout", you have hit the issue.

Fixes, in decreasing order of recommendation:
- Create a new virtual environment using `pyston -m venv DIR`
- Run `pip-pyston install --user --upgrade setuptools` and then install your packages using `pip-pyston install --user`
- Run `sudo pip install --upgrade virtualenv` (this does not work in user mode) and then use the updated `virtualenv` to create a new Pyston virtual environment
- Use the standard Ubuntu `virtualenv` but run `pip install --upgrade setuptools` in every environment you create

Background: Ubuntu ships with an old version of virtualenv which will in turn install an old version of setuptools.  Additionally, we did not change CPython's behavior of bundling an old version of setuptools, so by default `pip-pyston` will use this old bundled version.  Our plan is to bundle a newer version of setuptools in an upcoming release, and we may also include some of Ubuntu's CPython patches that they use to work around this issue.

## C extensions

Pyston has full API compatibility with CPython C extensions, but is configured to rebuild them when installed.  This typically just works, but there are some libraries that don't provide a way to recompile their C extensions (ex mypy, pytorch, tensorflow).  Pyston provides a mechanism for force-loading CPython extensions: pass the `PYSTON_UNSAFE_ABI=1` environment variable to Pyston.  You will need to pass this flag to `pip install` so that we will search for a CPython-compiled package, and then also pass the flag to `pyston` to enabled loading of CPython-compiled modules.  Passing this flag introduces a chance of memory corruption, which while very unlikely is a theoretical possibility, so it should only be used for testing.

Our plan is to work with library distributors to produce pre-built packages for Pyston so this workaround will no longer be needed.

## Other flags

We offer a couple environment variables you can use to adjust our heuristics to your workload:
- `JIT_MIN_RUNS`: Ten times the number of function calls before we JIT a function.  Type: integer. Default: 2000
- `JIT_MAX_MEM`: The maximum number of bytes to allocate for JIT'd code.  Type: integer. Default: 100000000 (100MB)

## Other pages

We have a small number of [semantic changes](https://github.com/pyston/pyston/wiki/Semantic-changes) that do not affect general Python usage but we list for completeness.