Welcome to our Development Guide!  It's a work in progress, so if you get started with Pyston and have corrections or updates, please feel free to suggest them or directly edit the page yourself.

# Getting started

We have an [active Gitter IM channel](https://gitter.im/dropbox/pyston), so feel free to jump in and ask questions or for direction.  We're more than happy to chat, but getting started usually follows a similar pattern: following the [installation instructions](https://github.com/dropbox/pyston/blob/master/docs/INSTALLING.md), and then picking some easy tasks:
- Look at our [Github issues](https://github.com/dropbox/pyston/labels/probably%20easy)
- Look at currently-disabled tests (`grep "expected: fail" -r test/tests`)
- Pick a benchmark you're interested in and [profile it](https://github.com/dropbox/pyston/blob/master/docs/PROFILING)

We're also happy to suggest projects to those interested.


## Technical overview

Pyston roughly breaks down into two main components: our JIT engine (which lives in src/codegen and src/analysis, also called "codegen" as a whole) and the associated runtime (from_cpython, src/runtime, and src/gc).

## JIT engine

### Pipeline

Our compilation pipeline looks roughly like this:

```
Python source -> Python AST -> Python CFG -> execution
```

The "CFG" uses a similar representation as the AST stage, but with many constructs deconstructed to lower-level ones.  In particular
- Control-flow is explicitly represented as jumps between basic blocks
- Every statement represents a single operation; nested expressions are broken apart and intermediate results are assigned to temporaries
- Certain constructs are completely desugared, such as list/generator comprehensions or boolean expressions.

It is similar to a bytecode system except that it reuses the AST data structures for convenience.  We would like at some point to migrate to an actual bytecode system, but for now it works well even if it's a bit messy.

#### Execution

We have three execution tiers at the moment:
- An AST interpreter
- A baseline JIT
- An LLVM JIT

The AST interpreter is what it sounds like, and takes the CFG and interprets it statement by statement.  It's pretty inefficient since the CFG data structures were designed for compilation, not for interpretation.  It lives in src/codegen/ast_interpreter.cpp.

The baseline JIT (or "bjit") is closely tied to the interpreter: it works by taking a basic block at a time and emitting machine instructions corresponding to the work the interpreter did.  It also emits [patchpoints](#rewriting) for these operations.  The implementation lives in src/codegen/baseline_jit.cpp, but is also tightly integrated with the ast interpreter.

The LLVM JIT is the highest tier and provides the best performance, but incurs the cost of running the LLVM compiler.  Its main advantage is that it is able to use the type information collected by the lower tiers, and speculate on the types of various expressions.  It also has a couple other features that in theory could be ported to the baseline jit, but for the moment lead to it being faster.

#### Tiering

We have a couple ways of moving between the three different tiers.  The most common is that after a function has been executed enough times in one tier, it will switch to the next tier up.  The threshold is 25 executions for the interpreter->bjit, and 1000 executions for the bjit->llvm jit.

We also have the ability to "OSR" out of a function: some functions run for a long time, so we also count the number of loop iterations taken and will tier up if a threshold is hit.  Doing this from the interpreter->bjit is cheap, and we will do this after 25 loop iterations.  Doing this from the bjit->llvm jit is quite expensive, since it requires having a special version of the function available that has an entry point at the appropriate loop backedge.

We also have the ability to *deoptimize* (or "deopt") from the higher tiers to the lower ones.  The bjit never needs this, but the llvm jit can emit speculations that may end up not being true at runtime.  We will emit guards that check the relevant conditions, and if they fail we bail out to the interpreter (which can then tier back up).  We also have the ability to deopt from inside the runtime, but it's currently not used.

# Runtime

Pyston's runtime is based on the CPython runtime, and the vast majority of it is copied directly from CPython's source code with little or no modifications.  The from_cpython directory contains files that were copied in-whole from CPython, but the files in src/runtime also contain many individual methods from CPython.  Staying close to the CPython implementation has made it possible for us to natively support the Python C API (which is just having access to CPython's functions), and have support for many more functions than we could support ourselves.

If you're interested in working on the Pyston runtime (which is usually where we suggest people start), I'd recommend getting at least some basic familiarity with the CPython codebase.  Our codebase increasingly resembles theirs, and their concepts show up in our codebase.

There are a number of important differences from CPython's runtime though:
- most of the core dispatching functions have been reimplemented to support [rewriting](#rewriting)
- a number of the builtin types have been reimplemented
- we support using [C++ exceptions](#exception_handling) to throw Python exceptions
- we use a [Garbage Collector](#garbage_collector) instead of reference counting

### Rewriting

### Exception Handling

### Garbage Collector