This list was last updated on Nov. 11, 2015, and will probably be hopelessly out of date within a few months.  If you're interested in any of these, please feel free to check with us on our [Gitter channel](https://gitter.im/dropbox/pyston)!

### Performance projects:
* Speculate that int operations tend to not overflow [*medium*]
  * We have the ability to operate on unboxed ints, but most operations have the ability to overflow and we're not speculating that they don't.  (That's probably a safe speculation in general, and I think we have type profiling for this as well.)  This should speed up int-heavy code a lot.
* Use a more efficient bytecode representation, possibly even the CPython one [*hard*]
* Support inlining python functions [*hard*]
* Stack alloc python objects when possible [*hard* in general, maybe some easy cases]
* Eliminate intermediate tuple allocations in expressions like `(1, 2) + (3, 4)` [*easy*]
  * Also, do the same for intermediate string allocations.  I think this shows up when adding more than 2 strings together.
* Investigate using a faster regex library than CPython's builtin one [*medium*]
  * CPython's regex library is pretty slow; PCRE is a strong candidate but the tricky part will be seeing how close to 100% compatible it can get
* Improve performance of dicts with only string keys [*medium*]
  * We already have a fast implementation that we use for attribute dicts, but it's represented as a different Python type.  So the project could be to take that implementation, make it a dict "storage strategy", and then make attribute dicts real dicts again.
* Clang plugin to speed up C extensions [*medium*]
  * We have a few ways that C extensions can opt into new, faster APIs.  (These APIs are supportable in CPython but will only be faster in Pyston.)  Some of them can be done quite mechanically, and might be amenable to some sort of automatic translation.
* Switch from LLVM patchpoints to LLVM safepoints [*easy*]
  * The overall change should be pretty small, but will require updating our version of LLVM to a newer one that supports safepoints.  This could be a pretty interesting way to gain LLVM experience.
* (claimed) Identify + pre-create constant tuples [*easy*]
  * Lots of code has tuple constants like `a = (1, 2)`, which we will re-create each time we hit that line.
* Asynchronous LLVM compilation [*medium*]
  * Our object cache reduces this expense a lot, but for our larger benchmarks we still spend around 5% doing LLVM compilation (20% with the cache disabled).
* Don't box the result of `in` and `not in` expressions [*easy*]
  * Boxing here just means converting a C `true`/`false` to a Python `True`/`False` so it's not that expensive, but usually the next thing that happens is converting back to a C `true`/`false`.  This should be easy to avoid, but is only tough because we included `in`/`not in` behavior with the rest of the comparisons when really they are quite different.
* Statically-allocate builtin constants (None, True, False, int, etc)? [*easy*]
  * They get referenced all the time, so maybe having them be compile-time constants would make that faster.

### Features:
* Better profiling support [*medium*]
  * Maybe something Pyston-specific
  * And/or support the standard Python profiling hooks, to support cProfile
* OSX support [*very hard*]
  * I think this is easier now, but will probably still be a bit soul-crushing.
* (claimed) Numpy support [*medium*?]
  * We have some fledgling numpy support.  Right now it's getting blocked on some fairly straightforward issues, but we have no idea what other issues will get turned up.
* Pygame support [*easy*?]
  * No idea, but adding new libraries is typically straightforward at this point if they don't do anything too crazy.
* Mercurial support [*medium*?]
  * Again, no idea.  Will probably turn into a "mercurial performance" project once basic support is added.
* Your-favorite-library support [*easy*?]
* Support more of the inspect module [*medium*?]
* Support the sys.settrace debugging hook [*medium*]

### Projects that aren't as fleshed out:
* find a better way to implement our frame introspection which does not disable so many llvm optimizations 
* generate better code inside the baseline JIT / maybe try out tracing JIT
* Assuming we move to refcounts:
  * Refcount linter
  * Identify unnecessary refcount operations
* Unicode handling optimizations