Here are some instructions on building Libc. Please read ["Getting Started"](https://github.com/e-t-h-a-n/esdarwin/wiki/Getting-Started) before attempting to build this. This guide is correct as of `Libc-1158.30.7` of macOS Sierra 10.12.3 (`macos-10123`).

## Patches

The sources may need some slight tweaking in order to get them to compile. I have not uploaded a formal patch yet, however, I likely will do so soon.

## Requirements

* Xcode / Xcode Command Line Tools

## Building

1. Open the project file in Xcode.
2. Try to build "libc.a" first, to verify that everything compiles. Then try to build "libsystem_c.dylib" to create a dynamic library and check if all symbols can be resolved.

## Creating a binary archive / distribution / darwinbuild "root"

Use `xcodebuild` to create a binary distribution:

    xcodebuid install -sdk macosx.internal SDKROOT="macosx.internal" SRCROOT="$PWD" OBJROOT="$PWD/obj" SYMROOT="$PWD/sym" DSTROOT="/path/to/binary/distribution"
