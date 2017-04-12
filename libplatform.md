Here are some instructions on building libplatform. Please read ["Getting Started"](https://github.com/e-t-h-a-n/esdarwin/wiki/Getting-Started) before attempting to build this. This guide is correct as of `libplatform-126.50.8` of macOS Sierra 10.12.4 (`macos-10124`).

## Patches

* Check under `macos-XYZ/patches/libplatform-A.B.C` for Xcode project files and a patch for a specific release of `libplatform`. Note that for libplatform-126.50.8 (macOS 10.12.4), I have included a patch from the previous release that may be needed (it works without the patch for me now, but it didn't previously, so I decided to include it just in case).

## Requirements

* Xcode / Xcode Command Line Tools

## Building

1. Open the project file in Xcode.
2. Try to build the "libplatform" scheme to verify that everything compiles.

## Creating a binary archive / distribution / darwinbuild "root"

Use `xcodebuild` to create a binary distribution:

    xcodebuid install -sdk macosx.internal -scheme "libplatform" SDKROOT="macosx.internal" SRCROOT="$PWD" OBJROOT="$PWD/obj" SYMROOT="$PWD/sym" DSTROOT="/path/to/binary/distribution"


## Installing headers

To install the project's headers in their correct places, without building the library, use the "installhdrs" build action:

    xcodebuild installhdrs -sdk macosx.internal -scheme "libplatform" SDKROOT="macosx.internal" SRCROOT="$PWD" OBJROOT="$PWD/obj" SYMROOT="$PWD/sym" DSTROOT="/path/to/install/headers/to"

Note that you don't actually have to specify the `-sdk` and `-scheme` options, or the `SDKROOT`, `SRCROOT`, `OBJROOT`, `SYMROOT` values. You also do not need to pay attention to the the `installhdrs` **target**, as it is implicitly run as a dependancy of the default **scheme**. You **do**, however, need to specify the `installhdrs` action directly after `xcodebuild` or else `xcodebuild` will try to build libplatform.

After you have run this command, you can overlap the headers onto an SDK with the following command (which uses `rsync` instead of `ditto`, so could theorectially be run on a Darwin system):

    rsync -KPar /path/to/your/libplatform/headers/ /path/to/your/Xcode/SDK/

Note: the trailing slashes on the end of each path **are required**.