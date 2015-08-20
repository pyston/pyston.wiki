1. **Why target Python 2 and not Python 3?**

    Because our employer is on Python 2 and we only have time right now to support one.

1. ** Why not contribute to PyPy instead? **

    We have number of goals that we think are not possible to meet on the PyPy platform: performance consistency and scalability, and first-class extension module support.  Extension support essentially forces the starting point to be the CPython codebase, and our ideas for performance don't seem compatible with their approach.

1. ** Why only Ubuntu? **

    Because that's what we're familiar with and what Dropbox runs.  Our experience is that it's usually pretty easy to get Pyston up and running on other *nix-y platforms, but we're not usually familiar with the package managers and what not.

    Mac OSX support has been attempted a couple times and proved hard; we'd still be very interested in it, but it would take a dedicated contributor a while to work through the issues, and it's not a priority for the project at the moment.

1. ** What's the threading situation? **

    [We use a GIL](Development-Guide#threading)

1. ** Do you support NumPy? **

    We have some [preliminary support](https://github.com/dropbox/pyston/pull/738) but it's not something we use internally so we haven't put much work into it.