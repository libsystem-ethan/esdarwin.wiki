Here are some instructions on building libunwind. Please read ["Getting Started"](https://github.com/e-t-h-a-n/esdarwin/wiki/Getting-Started) before attempting to build this. This guide is correct as of `libunwind-35.3` of macOS High Sierra 10.13.3 (`macos-10133`).

## Patches

The source code doesn't need any patching, however when building in the `Debug` configuration, a compilation error caused by the undefined symbols `___cxa_guard_acquire`, and `___cxa_guard_release` (which are parts of libc++abi, which is not part of libSystem, so cannot be linked against). These symbols are inserted by the compiler on lines `41` and `42` of `libunwind-35.3/src/libunwind.cxx`, which correspond to lines `77` and `78` (when the `NDEBUG` macro evaluates to zero, which is when building with Xcode's `Debug` configuration) and lines `61` and `62` when the `NDEBUG` macro doesn't evaluate to zero, which happens in Xcode's `Release` configuration. These functions are inserted when the static variables are assigned to, so either build in the `Release` configuration or update the sources to not use `static` global variables.

## Requirements

* Xcode / Xcode Command Line Tools

## Building

1. Open the project file in Xcode.
2. Select the target you want build ("dyld-libunwind.a" for the build which goes to "/usr/local/lib/dyld/libunwind.a", "libunwind.dylib" for the libSystem target, or the "all" target for both).

## Creating a binary archive / distribution / darwinbuild "root"

Use `xcodebuild` to create a binary distribution:

    xcodebuid install -sdk macosx.internal SDKROOT="macosx.internal" SRCROOT="$PWD" OBJROOT="$PWD/obj" SYMROOT="$PWD/sym" DSTROOT="/path/to/binary/distribution"