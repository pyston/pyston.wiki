1. **Why target Python 2 and not Python 3?**

    Because our employer is on Python 2 and we only have time right now to support one.

2. ** Why only Ubuntu? **

    Because that's what we're familiar with and what Dropbox runs.  Our experience is that it's usually pretty easy to get Pyston up and running on other *nix-y platforms, but we're not usually familiar with the package managers and what not.

    Mac OSX support has been attempted a couple times and proved hard; we'd still be very interested in it, but it would take a dedicated contributor a while to work through the issues, and it's not a priority for the project at the moment.

3. ** Do you have a GIL? **

    [Yes](Development-Guide#threadingg)