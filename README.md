# nfmake (deprecated)

**nfmake is deprecated.** It was designed to build NeXT/OPENSTEP projects
directly from `PB.project` files and may fail to compile with modern
Objective-C runtimes.

For native GNUstep projects, use [GNUstep Make](https://github.com/gnustep/tools-make).

To migrate a legacy `PB.project`, use `pc2xc` from
[libs-xcode](https://github.com/gnustep/libs-xcode) to create an Xcode
project. Review the generated project's framework dependencies before
building it with `buildtool`.

The [original documentation](00_Docs/) is preserved for historical reference.
