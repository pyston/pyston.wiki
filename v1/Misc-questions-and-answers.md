This page is for miscellaneous questions that people have asked over time, with the hope that the answers might be useful to other people as well.  Sorry for the lack of organization.  Also, feel free to ask questions that you would like to have included on this page.

- Why do we need to pick between a conservative GC or using refcounting?

  Python C extensions are written in raw C code, which makes memory management difficult.  The C extensions are written to a refcounted API, where the extension authors went through the trouble of annotating their code with appropriate incref/decref operations, so one approach is to use refcounting and use those annotations.  Another approach is to use a conservative garbage collector and make sure that we scan all of the extension's memory; this in theory will find all of the GC-managed pointers.  We could in theory try to analyze the C extension code to determine that certain fields will always hold GC pointers or not, but until then we either have to use refcounting like the extensions expect, or use something like a conservative GC that can deal with "uncooperative" programs.

- We mentioned that we use tracing, but are we a traditional loop JIT?

  No, Pyston currently uses tracing to trace out a single bytecode at a time.  Our usage of tracing is an evolution of the [inline cache](https://en.wikipedia.org/wiki/Inline_caching) technique, where the JIT emits small bits of assembly to speed up dynamic operations.  Python dynamic operations are complicated enough that we've had to build out a mini-tracing JIT in order to generate the fast-path assembly.  I think it'd be great if we can extend the region of consideration to more than just a single bytecode though.

- What exactly gets traced?

  We currently trace the execution of each bytecode through the runtime.  We do this until we reach a function we don't know how to trace into (typically, a Python-level function either written in Python or C) or we have to abort the trace.  So we inline through the various C/C++ functions, but it's just for a single bytecode from a single Python function.

- Why does our code do [thing X that doesn't make sense]?

  Probably for no good reason :)  If you see something in the code that seems like it doesn't quite make sense, it's probably either some old code, or part of a system that we thought would go a different way, or something that we held off on cleaning up until we had a better idea of how it should look, etc.  Feel free to ask if you're curious, which also helps us know what we should get back to and clean up.