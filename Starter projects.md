**This page is updated infrequently.  Before starting, please check to see if the task is still incomplete; if in doubt, or you would like other ideas, please email pyston-dev@pyston.org.**

#### General ways to find things to do
- Pick a relatively-simple program or script and see what it would take to get it working (run pyston_dbg on it and see what breaks).
- Look at currently-disabled tests (`grep "expected: fail" -r ../test/tests`)
- Pick a benchmark you're interested in and [profile it](https://github.com/dropbox/pyston/blob/master/docs/PROFILING)

### Should be straightforward:
- Add LLVM-level optimization hints ("readonly", "readnone", etc) to runtime functions
- Set GMP (our bigint library) to use our GC as its allocator
- More support for old-style classes
- Add more of the CPython C API functions
 - Note: this is usually straightforward but there are some details to get right about about bridging between C API mode and Pyston mode.

### Medium projects:

- More efficient Python-to-SSA conversion
 - currently limited by our simplistic data-flow analysis which, among other things, uses inefficient string-keyed hash tables for everything.
- Passing exceptions through the C API
- Add LTO to the build system (not sure how much this would help)
- eval(), exec()
- Add type recording + speculation to more expression types
- only use a single alloca for all varargs scratch in a single function (analogous to IC scratch)
- Multiple inheritance

### Not really starter projects:

Please email pyston-dev@pyston.org if you're thinking about working on any of these since they require broader changes:

- Figure out a way to automatically type-specialize the standard library
- Adding a real command-line-handling library
- GC improvements (current GC is a very simple mark-and-sweep and often dominates runtime)
- Adding a real parser (current "parser" shells out to a python script to run under CPython) [in progress]
- Adding a new codegen backend that takes LLVM IR and quickly produces unoptimized machine code.
 - Background: LLVM's code generation produces exceptional machine code, but takes a decent amount of time even with no optimizations.  This makes sense for code that gets executed a large number of times, but it'd be nice to have a lower compilation tier for code we only expect to get run once or twice.
 - Example of a similar project, that perhaps could be included instead of writing a new one: https://github.com/mseaborn/tiny-llvm-codegen