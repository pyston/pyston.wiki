Pyston is still a young project, so its documentation is what we can charitably call "constantly improving".  The best way to get started is to just jump in, and to IM us [on Gitter](https://gitter.im/dropbox/pyston) if you have any questions.

#### General ways to find things to do
- Pick a relatively-simple program or script and see what it would take to get it working (run pyston_dbg on it and see what breaks).
- Look at our [Github issues](https://github.com/dropbox/pyston/issues/new)
- Look at currently-disabled tests (`grep "expected: fail" -r ../test/tests`)
- Pick a benchmark you're interested in and [profile it](https://github.com/dropbox/pyston/blob/master/docs/PROFILING)