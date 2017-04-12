Here are some instructions on building libsystem_kernel. Please read ["Getting Started"](https://github.com/e-t-h-a-n/esdarwin/wiki/Getting-Started) before attempting to build this. This guide is correct as of `xnu-3789.51.2` of macOS Sierra 10.12.4 (`macos-10124`).

## Notes

* libsystem_kernel is a part of Apple's `xnu` project.
* It can be found under `xnu-X.Y.Z/libsyscall`

## Requirements

* Xcode / Xcode Command Line Tools

## Building

1. Download and build [`xnu`](https://github.com/e-t-h-a-n/esdarwin/wiki/xnu).
2. `cd` into `libsyscall`
3. Build the library:

        xcodebuild install -sdk macosx.internal SDKROOT="macosx.internal" SRCROOT="$PWD" OBJROOT="$PWD/obj" SYMROOT="$PWD/sym" DSTROOT="/path/to/binary/distribution"