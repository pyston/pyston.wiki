This is a list of open projects; ideally they should be converted to Issues so that they can be tracked instead of this page simply falling out of date.  For anything that is not an Issue (ie not trackable), feel free to email pyston-dev@pyston.org to see what the progress is and get started.

#### General ways to find things to do
- Pick a relatively-simple program or script and see what it would take to get it working.
- Look at currently-disabled tests (`grep "expected: fail" -r ../test/tests`)
- Pick a benchmark you're interested in and [profile it](https://github.com/dropbox/pyston/blob/master/docs/PROFILING)

### Should be straightforward:
- Add "delete" statements.
 - `delete a[idx]` should be pretty easy
 - `delete a.x` is somewhat harder
 - `delete a` is probably the hardest
- `a in c` expressions
- Type-specialize more of the stdlib
 - The inline cache rewriter can determine a specific specialization of a function to use, but right now the specializations only exist for some methods.  Check out `runtime/int.cpp` for some examples: at the time of writing, `__add__` is type specialized and the rewriter can pick an 'int+int' version, but `__eq__` is not and will always do some class checking even if the rewriter knows both sides are ints.
- Add more import functionality
 - Importing from packages
 - Relative imports
 - import *
- [lambdas](https://github.com/dropbox/pyston/issues/40)
 - `lambda [arg expr]: [value expr]` is syntactic sugar for `def f([arg expr]): return [value expr]`, and so can be handled using the existing function def handling code.
- repr (backtick) expressions
- set, dict comprehensions
- only use a single alloca for all varargs scratch in a single function (analogous to IC scratch)
- [Improve Machine Function Naming](https://github.com/dropbox/pyston/issues/37)
- getattr(), setattr() [might be implemented already]

### Medium projects:

- Convert more of the runtime to use Rewriter2 instead of Rewriter
 - Rewriter2 is easier to use, produces better code, and best of all doesn't break debug info
- Add LTO to the build system (not sure how much this would help)
- eval(), exec()
- Add type recording + speculation to more expression types

### Not really starter projects:

Please email pyston-dev@pyston.org if you're thinking about working on any of these since they require broader changes:

- Closures
- Class inheritance
- Adding a real command-line-handling library
- Function parameter handling (keywords, defaults, *args, **kw)
- GC improvements (current GC is a very simple mark-and-sweep and often dominates runtime)
- Adding a real parser (current "parser" shells out to a python script to run under CPython)
- Adding a new codegen backend that takes LLVM IR and quickly produces unoptimized machine code.
 - Background: LLVM's code generation produces exceptional machine code, but takes a decent amount of time even with no optimizations.  This makes sense for code that gets executed a large number of times, but it'd be nice to have a lower compilation tier for code we only expect to get run once or twice.
 - Example of a similar project, that perhaps could be included instead of writing a new one: https://github.com/mseaborn/tiny-llvm-codegen