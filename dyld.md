Here are some instructions on building dyld. Please read ["Getting Started"](https://github.com/e-t-h-a-n/esdarwin/wiki/Getting-Started) before attempting to build this. This guide is correct as of `dyld-421.2` of macOS Sierra 10.12.3 (`macos-10123`).

## Dependancies

There are 7 libraries that dyld depends on:

* [`libcxxabi`](https://github.com/e-t-h-a-n/esdarwin/wiki/libcxxabi)
* [`Libc`](https://github.com/e-t-h-a-n/esdarwin/wiki/Libc) (use the "libc dyld" target)
* [`libcompiler_rt`](https://github.com/e-t-h-a-n/esdarwin/wiki/libcompiler_rt)
* [`libsystem_kernel`](https://github.com/e-t-h-a-n/esdarwin/wiki/libsystem_kernel)
* [`libplatform`](https://github.com/e-t-h-a-n/esdarwin/wiki/libplatform)
* [`libpthread`](https://github.com/e-t-h-a-n/esdarwin/wiki/libpthread) (use the "pthread dyld" target)
* [`libunwind`](https://github.com/e-t-h-a-n/esdarwin/wiki/libunwind)

Install the static libraries from these libraries into `$(SDKROOT)/usr/local/lib/dyld/` and the Xcode project will find them and link the resulting dynamic linker against them.

## Requirements

* Xcode / Xcode Command Line Tools

## Patches

Please patch the dyld source tree against `macos-10123/patches/dyld-421.2/dyld-421.2.diff`. Use the command:

    # cd dyld-421.2/
    # patch -p2 < dyld-421.2.diff

## Building

Use the included Xcode project file for building.

## Creating a binary archive / distribution / darwinbuild "root"

Use `xcodebuild` to create a binary distribution:

    xcodebuid install -sdk macosx.internal SDKROOT="macosx.internal" SRCROOT="$PWD" OBJROOT="$PWD/obj" SYMROOT="$PWD/sym" DSTROOT="/path/to/binary/distribution"

