Our techniques essentially boil down to one main idea: try to spend less time figuring out what to do.

Some ways we do that:
- We JIT the interpreter loop into machine code, so that we no longer have to figure out how to handle each opcode. Some interpreter-only opcodes, such as LOAD_FAST, can be almost completely eliminated.
- We aggressively cache things with the hypothesis that things will be "similar" the next time that thing is needed.
  - For example, we cache the value of global variables, and as long as the globals dictionary was not updated we can directly return the cached value.
  - We also aggressively cache the details of attribute accesses
- There are some places that a single dynamic check can imply many subsequent checks. For example there are many dynamic checks required to add two objects together, but if we suspect that both objects are floats, we can just verify this and then statically-resolve all of the subsequent dynamic checks. This is our "quickening" system.

We also use the latest and greatest build tools which let us be faster even if we're running the same exact C code.

There are also some places where we get to be a bit more aggressive in our optimizations than CPython can be. Sometimes we sacrifice some memory usage for more performance, or sacrifice some portability for more performance. We've also turned off some debugging features since our users always have the option of switching back to CPython to get the debugging features back.