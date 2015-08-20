Welcome to our Development Guide!  It's a work in progress, so if you get started with Pyston and have corrections or updates, please feel free to suggest them or directly edit the page yourself.

## Getting started

We have an [active Gitter IM channel](https://gitter.im/dropbox/pyston), so feel free to jump in and ask questions or for direction.  We're more than happy to chat, but getting started usually follows a similar pattern: following the [installation instructions](https://github.com/dropbox/pyston/blob/master/docs/INSTALLING.md), and then picking some easy tasks:
- Look at our [Github issues](https://github.com/dropbox/pyston/labels/probably%20easy)
- Look at currently-disabled tests (`grep "expected: fail" -r test/tests`)
- Pick a benchmark you're interested in and [profile it](https://github.com/dropbox/pyston/blob/master/docs/PROFILING)

We're also happy to suggest projects to those interested.


## Technical overview

Pyston roughly breaks down into two main components: our JIT engine (which lives in src/codegen and src/analysis) and the associated runtime (from_cpython, src/runtime, and src/gc).