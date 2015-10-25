# Acronyms

| Acronym        | Stands for...           | Context |
| -------------- |:-----------------------:|:--------|
| AST | Abstract Syntax Tree | Standard concept in compiler technology: https://en.wikipedia.org/wiki/Abstract_syntax_tree
| CFG | Context-Free Grammar | Standard concept in compiler technology. Defines whether a string of tokens is grammatically valid code. In our codebase, the acronym CFG typically is not used for this meaning.
| CFG | Control Flow Graph | Common concept in compiler technology (SSA): https://en.wikipedia.org/wiki/Control_flow_graph
| EH |
| GIL | Global Interpreter Lock | A locking mechanism in CPython that has made efforts to introduce parallelism to Python very challenging.
| HC | Hidden Class | Useful optimization technique in JIT compilers. The hidden class of a class represents the "structure" of a class (i.e. layout of the attributes). Distinct classes can have the same hidden class, allowing for an optimization to be done over the hidden class instead of separately for each class. See below for example.
| IC | Inline Cache | Useful optimization technique in JIT compilers: https://en.wikipedia.org/wiki/Inline_caching
| MC | 
| MRO | Method Resolution Order | When an method is called on an object and implementations of the method exist in multiple places within a certain inheritance structure, the MRO defines which implementation to call first.
| OSR | On Stack Replacement | Change the implementation of a function while the function is running. This usually requires more than just changing the instructions. For example, the two different implementations may expect local variables to at different locations on the stack or in different registers. OSR logic needs to do the work of copying these values.
| SSA | Single Static Assignment | Useful technique in compiler technology that we use: https://en.wikipedia.org/wiki/Static_single_assignment_form

# Terms

| Term           | Usage                    |
| -------------- | -------------------------|
| Ambiguous      | See "Conservative
| Arena          | Continuous segment of the heap. The heap is segmented for optimization purposes. SmallArena, LargeArena and HugeArena contain objects of different sizes and have different allocation methods.
| Baseline JIT | Assembly that Pyston generates. This is the first optimization tier - it compiles Python code very quickly, but the compilation is very basic and has little optimizations (unlike LLVM which is fast to execute but slow to compile).
| Calling Convention | Common concept in compiler implementation. It is a contract between the caller and callee (of a function) that defines how information (e.g. arguments) is structured when passed. See https://en.wikipedia.org/wiki/Calling_convention
| Call Site |
| Conservative   | In the context of garbage collection, when we aren't sure whether a value represent a valid pointer or an integer whose bit representation is the same as a valid pointer.
| CPython | The default Python implementation. An interpreter implemented in C. CPython has a C API which allows the creation of modules written in C and used from CPython code. Pyston attempts to support that API.
| Descriptor     | 
| Finalizer      | Method that gets called when an object is garbage collected. Source of a lot of tricky edge cases (see below). https://en.wikipedia.org/wiki/Finalizer
| Ellipsis | An obscure Python constant using for list slicing: https://docs.python.org/3/library/constants.html
| Guard | Essentially an conditional statement placed at the start of compiled, optimized code, which ensures that certain conditions that the optimized code depends on to work are satisfied. These are used in most JITs: https://en.wikipedia.org/wiki/Tracing_just-in-time_compilation
| Internal Pointer | When a pointer to the inside of an object (e.g. a pointer to the 3rd element of an array). Internal pointers can exist and (should) keep an object alive even when there are no pointers to (the beginning of) that object. This is an edge case that must be considered in garbage collection.
| Interning | Optimization technique where unique values of some strings and integers are represented only once in memory: https://en.wikipedia.org/wiki/String_interning
| MMap | Operating system level technique we use to implement our custom memory allocation.
| Patch Point | Concept from LLVM - see http://llvm.org/docs/StackMaps.html
| Phi (node) | See SSA
| Region |
| Slow Path | Slowest (and default) way of executing code in Pyston, in the absence of other optimizations. It is essentially interpreting the code, like CPython. We often "fall back" to the slow path when we fail to execute optimized code (e.g. when the assumption that the optimized code makes are not satisfied).
| Stack Map | Concept from LLVM - see http://llvm.org/docs/StackMaps.html
| `tp_` slots | This comes from CPython. They implement classes with a structure with fields that start with the prefix `tp_` and hold things like function pointers. See https://docs.python.org/2/c-api/typeobj.html
| Unwinding | Used in the context of "stack unwinding", which refers to traversing the stack when an exception is thrown.

# Misc

## Hidden Class example

Consider:
```
def create_class():
    class MyClass:
        def __init__(self):
             self.some_attribute = 0
    return MyClass
```

This is valid Python code. Multiple calls to this function will return different classes, but they really have the same structure.

## Finalizer edge cases

Finalizers can contain arbitrary code and can be called at arbitrary points in the program. There are a lot of edge cases that needed to be considered during their implementation and could show up again.

1) What happens if a finalizer allocates a lot of memory and triggers a garbage collection?

2) What happens if a finalizer runs indefinitely?

3) What happens if a large number of objects get finalized at once, creating a pause in program execution?

4) What happens if the finalizer gets called from a optimized function, breaking some invariants?

etc.

See http://ericlippert.com/2015/05/18/when-everything-you-know-is-wrong-part-one/ http://ericlippert.com/2015/05/21/when-everything-you-know-is-wrong-part-two/