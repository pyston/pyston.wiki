## Contents

- [JIT engine](#jit-engine)
  - [Compiler pipeline](#pipeline)
  - [Execution tiers](#execution)
- [Runtime](#runtime)
  - [Rewriting](#rewriting)
  - [Exception handling](#exception-handling)
  - [Garbage collection](#garbage-collector)
  - [C++ and Python](#interaction-between-c-and-python)
  - [Threading](#threading)

## JIT engine

The JIT engine is one of the two major parts of Pyston, the other being the [runtime](#runtime).  The JIT engine (or "codegen") lives in src/codegen and src/analysis.

### Pipeline

Our compilation pipeline looks roughly like this:

```
Python source -> Python AST -> Python CFG -> execution
```

The "CFG" uses a similar representation as the AST stage, but with many constructs broken into lower-level ones.  In particular
- Control-flow is explicitly represented as jumps between basic blocks
- Every statement represents a single operation; nested expressions are broken apart and intermediate results are assigned to temporaries
- Certain constructs are completely desugared, such as list/generator comprehensions or boolean expressions.

It is similar to a bytecode system except that it reuses the AST data structures for convenience.  We would like at some point to migrate to an actual bytecode system, but for now it works well even if it's a bit messy.

### Execution

We have three execution tiers at the moment:
- An AST interpreter
- A baseline JIT
- An LLVM JIT

The AST interpreter is what it sounds like, and takes the CFG and interprets it statement by statement.  It's pretty inefficient since the CFG data structures were designed for compilation, not for interpretation.  Specifically, while it is semantically similar to a bytecode system, performance-wise it is lacking things such as an efficient contiguous representation, or a register system based on integers rather than strings.  The interpreter lives in src/codegen/ast_interpreter.cpp.

The baseline JIT (or "bjit") is closely tied to the interpreter: it works by taking a basic block at a time and emitting machine instructions corresponding to the work the interpreter did.  It also emits [patchpoints](#rewriting) for these operations.  The implementation lives in src/codegen/baseline_jit.cpp, but is also tightly integrated with the ast interpreter.

The LLVM JIT is the highest tier and provides the best performance, but incurs the cost of running the LLVM compiler.  Its main advantage is that it is able to use the type information collected by the lower tiers, and speculate on the types of various expressions.  It also has a couple other features that in theory could be ported to the baseline jit, but for the moment lead to it being faster.

##### Tracing

Our runtime contains a mini tracing JIT that we use to generate the fast paths for each bytecode.  See the [Rewriting](#rewriting) section for more detail.  We use this ability in both the baseline JIT and the LLVM JIT, but the technology is mostly orthogonal from the method JITs: we also use the tracing JIT directly from the runtime without the method JIT's involvement.  We're still actively evolving this part of the system and hope to come up with some better terminology and abstractions here.

### Tiering

We have a couple ways of moving between the three different tiers.  The most common is that after a function has been executed enough times in one tier, it will switch to the next tier up.  The threshold is 25 executions for the interpreter->bjit, and 1000 executions for the bjit->llvm jit.

We also have the ability to "OSR" out of a function: some functions run for a long time, so we also count the number of loop iterations taken and will tier up if a threshold is hit.  Doing this from the interpreter->bjit is cheap, and we will do this after 25 loop iterations.  Doing this from the bjit->llvm jit is quite expensive, since it requires having a special version of the function available that has an entry point at the appropriate loop backedge.

We also have the ability to *deoptimize* (or "deopt") from the higher tiers to the lower ones.  The bjit never needs this, but the llvm jit can emit speculations that may end up not being true at runtime.  We will emit guards that check the relevant conditions, and if they fail we bail out to the interpreter (which can then tier back up).  We also have the ability to deopt from inside the runtime, but it's currently not used.

# Runtime

The runtime is the second major part of Pyston, the other being the [JIT engine](#jit-engine).  The runtime lives in from_cpython, src/runtime, and src/gc.

Pyston's runtime is based on the CPython runtime, and the vast majority of it is copied directly from CPython's source code with little or no modifications.  The from_cpython directory contains files that were copied in-whole from CPython, but the files in src/runtime also contain many individual methods from CPython.  Staying close to the CPython implementation has made it possible for us to natively support the Python C API (which is just having access to CPython's functions), and have support for many more functions than we could implement ourselves.

If you're interested in working on the Pyston runtime (which is usually where we suggest people start), I'd recommend getting at least some basic familiarity with the CPython codebase.  Our codebase increasingly resembles theirs, and their concepts show up in our codebase.

There are a number of important differences from CPython's runtime though:
- most of the core dispatching functions have been reimplemented to support [rewriting](#rewriting)
- a number of the builtin types have been reimplemented
- we support using [C++ exceptions](#exception-handling) to throw Python exceptions
- we use a [Garbage Collector](#garbage-collector) instead of reference counting
- our [argument passing](#argument-passing) convention is different
- Pyston is written in [C++](#interaction-between-c-and-python) (specifically, C++11)

### Rewriting

We use [inline caches](https://en.wikipedia.org/wiki/Inline_caching) to make dynamic operations fast: the jit (both the bjit and the llvm jit support this) will emit a series of nops that the runtime will fill in (a "patchpoint").  The nop region initially contains only a call to the generic runtime dispatch function, and the runtime will then try to fill in the instructions with a faster sequence that is specialized to the particular values that can occur.

We used to emit fixed code sequences for certain operations, but we quickly wanted to have more unique code sequences than this method would be able to generate.  After some experimentation, we ended up with the current Rewriter: a mini tracing JIT that gets threaded throughout the runtime.  The naming is a bit of a legacy; it was originally intended for simple rewriting of patchpoints with simple code sequences, but now supports pretty complicated tracing scenarios.  We also use the verb "rewriting" mostly synonymously with "tracing"; "adding rewriting" to a function means giving that function the ability to interact with the tracing jit, which typically means that more traces will now succeed rather than failing during the tracing stage.

The rewriting state is explicitly passed around between runtime functions, and a function has to explicitly emit a trace for its behavior.

The rewriter is pretty powerful at this point, but still has a number of significant restrictions.  If you're interested in adding rewriting to anything, please ask in the gitter channel.

##### Rewriter conventions

We pass rewriter state around as a pointer to a RewriterArgs object.  We have different types that correspond to the different kinds of operations; for example, `getattrInternal` takes a GetattrRewriteArgs.  This object contains:
- A pointer to the `Rewriter` object, the actual object that manages the rewrite as a whole.
- Any arguments, passed as abstract `RewriterVar` objects.  In this case, there is just a single argument `obj`, but other rewrite args have more.  For example, SetattrRewriteArgs have `RewriterVar*`s for `obj` and `value`.
- Some output parameters for signalling back to the caller: `bool out_success` should get set to true if the function was able to successfully rewrite itself.  If so, the `RewriteVar` output of the function should get put in `out_rtn`.
- Some ancillary optimization-helping flags: a destination location, and some details about what guards can be eliminated.  I think these are mostly obsoleted by improvements in the rewriter itself (adding a separate pass for allowing simple register allocation; eliminating duplicate guards).

One might notice that there is no value in the rewrite args corresponding to the attribute being looked up!  Any arguments that are not passed as part of rewrite args are assumed to be constant.  So for `getattrInternal`, the caller is responsible for making sure that the attribute argument will be fixed by the time the call to `getattrInternal` is reached.  [For source-level attribute lookups this is already guaranteed, and for getattr() calls the caller will guard on the attribute string before passing it off.]  Similarly, callers of call-like functions (that take CallRewriteArgs) need to ensure that the number of arguments being passed is constant.

On the callee-side, functions will receive a RewriteArgs pointer and then can rewrite themselves as appropriate.  A NULL rewrite_args means that no rewrite is possible and the function will not be able to attempt one.  When the rewrite is successful, the function should fill in `rewrite_args->out_rtn` and set `rewrite_args->out_success` to true.  If the rewrite failed for some reason (typically, by hitting a case we don't support yet), our convention is to set `rewrite_args` to NULL, which in effect aborts the rewrite: out_success will not have gotten set to true, so the caller will not set their out_success to true, all the way up to the top level.

### Exception Handling

Pyston's exception handling is currently under active development, and so is in flux and a bit messy at the moment.  This is because we support two mechanisms for implementing Python exceptions:
- Throwing them as C++ exceptions.
- Using return codes to specify that an exception occurred.

The first method, using C++ exceptions, was the first one implemented in Pyston so they are sometimes called "Pyston exceptions".  The second one is how exceptions are implemented in CPython and what we have to do to interact via the C API, so we call them "c api exceptions" or sometimes "cpython exceptions".

Each function needs to be consistent about how it throws exceptions to its caller.  C++-exception-throwing functions ("Pyston-style functions") must never return NULL and throw all their exceptions via C++ unwinding.  Return-code-returning functions ("capi-style functions") must never throw exceptions and need to instead return a special value (typically `NULL`) to signify that an error occurred.  These functions should be marked as `noexcept` to signal that they use return codes.  There is also a naming convention difference: Pyston-style functions should use camelCase (our preferred style), and capi-style functions should use snake_case (CPython's preferred style).  This helps make it easier to see when an exception-style mismatch is occurring.

When calling a function with a different exception-throwing style than the current one, some translation is needed.  To call a C++-style function from a return-code-based one, the code will typically look like:
```C++
Box* r;
try {
    r = callThrowingFunction();
} except (ExcInfo e) {
    setCAPIException(e);
    return NULL;
}
```

Calling a CAPI style function from a C++ style one looks like

```C++
Box* r = call_returncode_function();
if (!r)
    throwCAPIException();
```

C++ exceptions are faster when no exceptions are thrown (in theory they are "zero cost"), but are very expensive to throw.  We have profiling to determine which statements and functions are likely to throw exceptions, and we make sure to compile those parts of the program using return-code-based exceptions.  This leads to a situation where most of our runtime has to support being called with either exception style.

We support this by templatizing many runtime functions on the `ExceptionStyle` that they get called with.  This works well (we can get the best of both worlds), but leads to pretty messy code with a decent amount of boilerplate.  When dealing with exception-handling, make sure to find similar examples in the codebase to copy from.

#### Custom C++ unwinder

For improved performance, Pyston contains a [custom C++ unwinder](https://github.com/dropbox/pyston/blob/master/docs/UNWINDING.md).  We were able to improve performance by cutting out some features of a normal C++ unwinder, but there are some [restrictions](https://github.com/dropbox/pyston/blob/master/docs/EXCEPTION-SAFETY.md).  The most important ones are:
- exceptions must be thrown and caught by value
- the only acceptable exception type is `ExcInfo`
  - every catch block will catch every exception
- rethrowing (a bare `throw;`) is not supported; throw the caught exception instead.

### Garbage Collector

Pyston uses a *conservative garbage collector* instead of CPython's reference counting.  We use a conservative scanner to identify stack roots, and then precisely scan Python objects.  We support extension-defined objects using the conservative scanner as well, since they are defined using C-level `struct` definitions and we can't know which fields are GC pointers.  (Note: we plan on experimenting with a clang plugin that will detect GC references in the source code and then generating precise scanners for extension objects as well.)  We currently use a stop-the-world mark-and-sweep collector, which can be found in src/gc

### Interaction between C++ and Python

We use C++ classes to represent Python objects, with the base class being `Box`.  This is equivalent to CPython's PyObject* (and indeed we have some hackery to make the two interchangeable), but we can also subclass from Box to get other classes, such as BoxedInt.

It's important to note though that the C++ inheritance tree has no effect on Python-level behavior.  In particular, virtual methods will not get called appropriately; instead, all dynamic information gets put on the Python class object (`Box::cls`).

With some rare exceptions, Box's should never be allocated anywhere but the GC heap.  It's important to note that the GC does not know about C++, so it will *not* call the C++ destructors when objects get freed.  Instead, it will call the Python-level destructor (`cls->tp_dealloc`).  To do cleanup of C++ objects, we can assign a function to `tp_dealloc` that destructs things manually.  If this destructor is "simple" enough, and most C++ destructors are -- we can set `is_safe_tp_dealloc` to get better performance.

### Threading

Pyston uses a global interpreter lock (or "GIL"), similar to CPython.  We [experimented with a GIL-free mode](http://blog.kevmod.com/2014/06/results-of-gil-experiments-in-pyston/), but my (kmod) impression is that this is not solvable given current Python semantics and programs (strong atomicity and memory ordering guarantees).

### Argument passing

Pyston uses an optimized argument-passing strategy (calling convention) from CPython.  CPython's convention is to box up all arguments into a tuple (and keywords into a dict) and pass that to the called function.  This can be quite inefficient in simple cases, when the argument could have been passed directly.

Pyston's calling convention is to pass three arguments in registers, and then the rest of the arguments in an array which is passed as a fourth register.  This means that for the common function call cases, we can directly lower the function call to the corresponding C-style function call.  By not boxing the arguments into a tuple and passing them all through, this saves enough information for the JIT to know where the arguments are and to avoid allocation in most cases.

When declaring a new Python function in C++, be careful that while the first three arguments will get passed as normal C arguments, the rest will be passed as a single arg array.  So your function signature will look something like
```C++
Box* myNewFunction(Box* arg1, Box* arg2, Box* arg3, Box** _args) {
    Box* arg4 = _args[0];
    Box* arg5 = _args[1];
    // do stuff
}
```

This only applies to functions that are used as the implementation of Python functions and so will be called by the runtime directly.  Functions that are only called from other C++ code are free to use whatever other calling convention makes sense.