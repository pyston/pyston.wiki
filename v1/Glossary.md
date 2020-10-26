# Acronyms

| Acronym        | Stands for...           | Context |
| -------------- |:-----------------------:|:--------|
| AST | Abstract Syntax Tree | Standard concept in compiler technology: https://en.wikipedia.org/wiki/Abstract_syntax_tree
| CFG | Context-Free Grammar | Standard concept in compiler technology. Defines whether a string of tokens is grammatically valid code. In our codebase, the acronym CFG typically is not used for this meaning.
| CFG | Control Flow Graph | Common concept in compiler technology (SSA): https://en.wikipedia.org/wiki/Control_flow_graph
| EH | Exception handling |  Used in terms such as "EH tables".
| GIL | Global Interpreter Lock | A locking mechanism in CPython that has made efforts to introduce parallelism to Python very challenging.  Pyston uses this strategy as well.
| HC | Hidden Class | Useful optimization technique in JIT compilers for running languages where instances of classes can have distinct sets of instance attributes.  (This includes Python, as well as other languages such as JavaScript).  A hidden class represents the structure of the instance, and is usually designed in a way so that most instances can share the same hidden class object.  Then, later operations can be based on the hidden class of the operands and not need to reinspect the full object's structure.  For Python, this also means that we can often treat instances of different classes using a single fastpath.
| IC | Inline Cache | Useful optimization technique in JIT compilers: https://en.wikipedia.org/wiki/Inline_caching
| MC | Machine Code | Mostly use in the name of the `src/asm_writing/mc_writer.h` file, which is the file that writes out machine code.
| MRO | Method Resolution Order | The MRO of a class defines the order in which its base classes get checked during attribute lookups.  It's defined by the inheritance hierarchy.
| OSR | On Stack Replacement | Change the implementation of a function while the function is running. This usually requires more than just changing the instructions. For example, the two different implementations may expect local variables to at different locations on the stack or in different registers. OSR logic needs to do the work of copying these values.  In Pyston, OSR does not actually replace stack frames but simply puts them on top of the previous ones, so some of these restrictions are relaxed.
| SSA | Single Static Assignment | Useful technique in compiler technology that we use: https://en.wikipedia.org/wiki/Static_single_assignment_form  Our CFG uses string names, but LLVM uses SSA for their representation.

# Terms

| Term           | Usage                    |
| -------------- | -------------------------|
| Ambiguous      | See "Conservative"
| Arena          | Continuous segment of the heap. The heap is segmented for optimization purposes. SmallArena, LargeArena and HugeArena contain objects of different sizes and have different allocation methods.
| Baseline JIT | This is the first optimization tier - it compiles Python code to assembly very quickly, but the compilation is very basic and has little optimizations (unlike LLVM which is fast to execute but slow to compile).
| Calling Convention | Common concept in compiler implementation. It is a contract between the caller and callee (of a function) that defines how information (e.g. arguments) is structured when passed. See https://en.wikipedia.org/wiki/Calling_convention
| Call Site | A place where a function call happens.  Most Python operations get implemented using C function calls, so the precise definition of a callsite can depend on context.
| Conservative   | In the context of garbage collection, when we aren't sure whether a value represent a valid pointer or an integer whose bit representation is the same as a valid pointer.
| CPython | The default Python implementation. An interpreter implemented in C. CPython has a C API which allows the creation of modules written in C and used from CPython code. Pyston attempts to support that API.
| Descriptor     | [Standard Python term](https://docs.python.org/2/howto/descriptor.html).  Python objects can specify custom rules for how they behave as attributes of an object.  For instance, function objects are descriptors that specify that when looked up, they get bound into instance methods.  Many other Python types make use of this feature.
| Finalizer      | Method that gets called when an object is garbage collected. Source of a lot of tricky edge cases (see below). https://en.wikipedia.org/wiki/Finalizer  Note: this is slightly different from the idea of a [Destructor](https://en.wikipedia.org/wiki/Destructor_(computer_programming)), which get called at different times.
| Ellipsis | An obscure Python constant using for list slicing: https://docs.python.org/3/library/constants.html
| Guard | A conditional statement placed at the start of compiled, optimized code, which ensures that certain conditions that the optimized code depends on to work are satisfied. These are used in most JITs: https://en.wikipedia.org/wiki/Tracing_just-in-time_compilation
| Internal Pointer | Used in the context of garbage collection, an internal pointer is a pointer to the inside of an object (e.g. a pointer to the 3rd element of an array). Internal pointers can exist and (should) keep an object alive even when there are no pointers to (the beginning of) that object. This is an edge case that must be considered in garbage collection.
| Interning | Optimization technique where unique values of some strings and integers are represented only once in memory: https://en.wikipedia.org/wiki/String_interning
| MMap | Operating system level technique we use to implement our custom memory allocation.
| Patch Point | Concept from LLVM - see http://llvm.org/docs/StackMaps.html
| Phi (node) | See SSA
| Scratch space | This is memory that gets used by the rewriter.  The rewriter operates under fairly strict constraints, and is not allowed to allocate itself any new stack space.  Instead, the containing function will allocate stack space and hand it off for the rewriter to use, and this extra memory is called scratch space.

There are also some other one-off cases where we need a small amount of stack memory (fore example, the result of tuple-unpacking), and we will reuse this "scratch space" for that as well.
| Slow Path | Slowest (and default) way of executing code in Pyston, in the absence of other optimizations. It is essentially interpreting the code, like CPython. We often "fall back" to the slow path when we fail to execute optimized code (e.g. when the assumption that the optimized code makes are not satisfied).
| Stack Map | Concept from LLVM - see http://llvm.org/docs/StackMaps.html
| super | Concept in Python, a way to access methods in the parent class (*super*class).  Requires support from the runtime.
| `tp_` slots | This comes from CPython. They implement classes with a structure with fields that start with the prefix `tp_` and hold things like function pointers. See https://docs.python.org/2/c-api/typeobj.html
| Unwinding | Used in the context of "stack unwinding", which refers to traversing the stack when an exception is thrown.

# Misc

## Finalizer edge cases

Finalizers can contain arbitrary code and can be called at arbitrary points in the program. There are a lot of edge cases that needed to be considered during their implementation and could show up again.

1) What happens if a finalizer allocates a lot of memory and triggers a garbage collection?

2) What happens if a finalizer runs indefinitely?

3) What happens if a large number of objects get finalized at once, creating a pause in program execution?

4) What happens if the finalizer gets called from a optimized function, breaking some invariants?

etc.

See http://ericlippert.com/2015/05/18/when-everything-you-know-is-wrong-part-one/ http://ericlippert.com/2015/05/21/when-everything-you-know-is-wrong-part-two/