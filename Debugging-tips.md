#### (See also: https://github.com/dropbox/pyston/blob/master/docs/TIPS.md)

## Values in GDB optimized out

Sometimes, a crash only happens in release mode. These are more difficult to debug because a lot of local variables and function arguments show up as `<optimized out>` in GDB. There are a few ways to deal with that:

1) `printf` the variables whose values are useful for debugging. Caveat: this may not be practical in hot sections of the code.

2) Add the `volatile` modifier to variables whose values are useful for debugging. This will prevent the compiler from optimizing them away. Caveat: this is more likely to change the characteristics of the crash than `printf`. In most cases, adding `printf`s will not change the state of the program unless a race condition is involved (which are rare in Pyston). However, `volatile` could prevent certain compiler optimizations from happening, and it may be that the program is crashing because some code interacts poorly with certain optimizations.

3) Read the assembly. Caveat: it can be hard to find the location of variables from the assembly.

## Is this macro defined?

It may not always be obvious which branch of an `#if` macro is taken. A quick way to figure this out is to add `#error` in one of the branches, which will cause a compile error if that branch of the `#if` macro is taken.

## Is the value of this macro what I think it is?

To see the value of something in a macro, you can try `static int _foo[VALUE - MACRO]` which will check if `MACRO > VALUE` (error otherwise).

## Is this a segfault?

Segfaults have error code `-11`.

## My destructor is not being called.

First of all, is the class of the object in question a subclass or a parent class? If so, are the destructors `virtual`?

Otherwise, it may be that the object was stack-allocated inside a generator stack. Destructors in generator stacks might not be called, because the stack won't necessary finish executing - the generator could end up garbage-collected and all of the stack `munmap`ed (see `generator.cpp`).