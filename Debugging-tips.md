## Values in GDB optimized out

Sometimes, a crash only happens in release mode. These are more difficult to debug because a lot of local variables and function arguments show up as `<optimized out>` in GDB. There are a few ways to deal with that:

1) `printf` the variables whose values are useful for debugging. Caveat: this may not be practical in hot sections of the code.

2) Add the `volatile` modifier to variables whose values are useful for debugging. This will prevent the compiler from optimizing them away. Caveat: this is more likely to change the characteristics of the crash than `printf`. In most cases, adding `printf`s will not change the state of the program unless a race condition is involved (which are rare in Pyston). However, `volatile` could prevent certain compiler optimizations from happening, and it may be that the program is crashing because some code interacts poorly with certain optimizations.

3) Read the assembly. Caveat: it can be hard to find the location of variables from the assembly.