# Acronyms

| Acronym        | Stands for...           | Context |
| -------------- |:-----------------------:|:--------|
| AST | Abstract Syntax Tree | Standard concept in compiler technology: https://en.wikipedia.org/wiki/Abstract_syntax_tree
| CFG | Context-Free Grammar | Standard concept in compiler technology. Defines whether a string of tokens is grammatically valid code. In our codebase, the acronym CFG typically is not used for this meaning.
| CFG | Control Flow Graph | Common concept in compiler technology (SSA): https://en.wikipedia.org/wiki/Control_flow_graph
| HC | Hidden Class | Useful optimization technique in JIT compilers. The hidden class of a class represents the "structure" of a class (i.e. layout of the attributes). Distinct classes can have the same hidden class, allowing for an optimization to be done over the hidden class instead of separately for each class. See below for example.
| IC | Inline Cache | Useful optimization technique in JIT compilers: https://en.wikipedia.org/wiki/Inline_caching
| OSR | On Stack Replacement | Change the implementation of a function while the function is running. This usually requires more than just changing the instructions. For example, the two different implementations may expect local variables to at different locations on the stack or in different registers. OSR logic needs to do the work of copying these values.
| SSA | Single Static Assignment | Useful technique in compiler technology that we use: https://en.wikipedia.org/wiki/Static_single_assignment_form

# Terms

| Term           | Usage                    |
| -------------- | -------------------------|
| Ambiguous      | See "Conservative
| Conservative   | In the context of garbage collection, when we aren't sure whether a value represent a valid pointer or an integer whose bit representation is the same as a valid pointer.
| Internal Pointer | When a pointer to the inside of an object (e.g. a pointer to the 3rd element of an array). Internal pointers can exist and (should) keep an object alive even when there are no pointers to (the beginning of) that object. This is an edge case that must be considered in garbage collection.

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