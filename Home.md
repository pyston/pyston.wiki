# Using Pyston

Using Pyston should just be a matter of downloading one of our releases and running the resulting binary instead of `python`, though please see the following section about setuptools.  Please let us know on our [Discord](https://discord.gg/S7gsqnb) if you have any issues.

## Virtual environment

We recommend setting up a virtual environment for using Pyston, though it is also possible to install system-wide pyston packages using `pip-pyston`.

Options in decreasing order of recommendation:
- Create a new virtual environment using `pyston -m venv DIR` then use `DIR/bin/pip` to install packages
- Install your packages using `pip-pyston install --user`
- Run `sudo pip install --upgrade virtualenv` (this does not work in user mode) and then use the updated `virtualenv` to create a new Pyston virtual environment
- Use the system-provided `virtualenv`, but on Ubuntu you may have to run `$env/bin/pip install --upgrade setuptools` if your system virtualenv comes from the `python3-virtualenv` package which is fairly old

`pipenv` should also work though the Pyston authors are unfamiliar with it.

## C extensions

Pyston has full API compatibility with CPython C extensions, but is configured to rebuild them when installed.  This typically just works, but there are some libraries that don't provide a way to recompile their C extensions (ex mypy, pytorch, tensorflow).  Pyston provides a mechanism for force-loading CPython extensions: pass the `PYSTON_UNSAFE_ABI=1` environment variable to Pyston.  You will need to pass this flag to `pip install` so that we will search for a CPython-compiled package, and then also pass the flag to `pyston` to enabled loading of CPython-compiled modules.  Passing this flag introduces a chance of memory corruption, which while very unlikely is a theoretical possibility, so it should only be used for testing.

Our plan is to work with library distributors to produce pre-built packages for Pyston so this workaround will no longer be needed.

## Other flags

We offer a couple environment variables you can use to adjust our heuristics to your workload:
- `JIT_MIN_RUNS`: Ten times the number of function calls before we JIT a function.  Type: integer. Default: 2000
- `JIT_MAX_MEM`: The maximum number of bytes to allocate for JIT'd code.  Type: integer. Default: 100000000 (100MB)

## Other pages

We have a small number of [semantic changes](https://github.com/pyston/pyston/wiki/Semantic-changes) that do not affect general Python usage but we list for completeness.