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

While we haven't officially adopted it or anything, our code style seems to somewhat closely resemble the [Google C++ style guide](https://google-styleguide.googlecode.com/svn/trunk/cppguide.html).  We have lots of code copied from CPython, though, which usually retains its original styling.  As usual, when in doubt just try to copy the style of surrounding code.

# Github workflow

Our workflow resembles what Github [describes here](https://guides.github.com/introduction/flow/):
- create a branch in your fork of Pyston; push/pull however much you want.
- make sure that `make quick_check` locally.
- create a pull request against the master branch of dropbox/pyston (we only use a single branch at the moment).
- [Travis-CI](https://travis-ci.org/dropbox/pyston) will automatically run the tests and report the results back on the PR.

There are a few main states that a PR can be in:
- "wip" is for PRs that are still being worked on by the author and for some reason (typically that they have not yet passed the tests) are not ready to review.
- "pending review" is when the next step is for a reviewer to review + potentially merge the PR.  Once it reaches this stage please try to hold off on adding new features to the PR; thankfully it's pretty easy to create new ones instead.
- "changes requested" is what it sounds like.
- and finally, merged!

Only users with commit access are allowed to changes tags on pull requests, so if you think the state is incorrect please leave a comment on the pull request.  Otherwise, the understanding is that PRs in "wip" or "changes requested" state are waiting on some action from the author, and PRs in the "pending review" state are waiting for a/the reviewer.

PRs start off without any tags, and is mostly similar to a state of "pending review".  (It would be nice to have a bot to automatically classify new PRs as pending review.)  For short-lived PRs, there can often be just a single interaction of just a merge and we won't even bother adding tags.

Note: if you are a new contributor, you will need to sign the [Dropbox CLA](https://opensource.dropbox.com/cla/)