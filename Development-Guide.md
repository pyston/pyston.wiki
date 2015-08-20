Welcome to our Development Guide!  It's a work in progress, so if you get started with Pyston and have corrections or updates, please feel free to suggest them or directly edit the page yourself.

# Getting started

You may wish to start with a [technical overview](https://github.com/dropbox/pyston/wiki/Technical-overview) of how Pyston works.  It's not necessary to understand all of it to get started though!

We have an [active Gitter IM channel](https://gitter.im/dropbox/pyston), so feel free to jump in and ask questions or for direction.  We're more than happy to chat, but getting started usually follows a similar pattern: following the [installation instructions](https://github.com/dropbox/pyston/blob/master/docs/INSTALLING.md), and then picking some easy tasks:
- Look at our [Github issues](https://github.com/dropbox/pyston/labels/probably%20easy)
- Look at currently-disabled tests (`grep "expected: fail" -r test/tests`)
- Pick a benchmark you're interested in and [profile it](https://github.com/dropbox/pyston/blob/master/docs/PROFILING)

We're also happy to suggest projects to those interested.  We also have a collection of [development tips](
https://github.com/dropbox/pyston/blob/master/docs/TIPS.md).

# Style guide

Whitespace is automatically handled + enforced with clang-format.  Run `make check_format` to see if your code passes our formatting rules, and `make format` to automatically reformat the codebase with our rules.

#### Naming

- variable names are `snake_case`
- functions are `camelCase`
  - the exception are [capi-style functions](Technical-Overview#exception-handling), which should be `snake_case` to match CPython
- types should be `TitleCase`