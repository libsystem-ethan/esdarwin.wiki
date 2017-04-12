Here are some instructions on building libcompiler_rt. Please read ["Getting Started"](https://github.com/e-t-h-a-n/esdarwin/wiki/Getting-Started) before attempting to build this. This guide is correct as of `clang-800.0.42.1` of Developer Tools 8.2.1 (`developer-tools-821`).

## Notes

* libcompiler_rt is a part of Apple's `clang` project.
* Building `libcompiler_rt` will also install it into `$DSTROOT` (these are not separate steps)
* This is no longer necessary if you are building `compiler-rt` independently from `clang`, with the steps outlined below. You may have to edit `clang-X.Y.Z/src/projects/compiler-rt/utils/buildit/build_compiler_rt` (lines 120 to 128, I think) to prevent the build system from trying to build for iOS, tvOS and watchOS. The following CMake variables should be set to `OFF`, by adding these lines:

        -DCOMPILER_RT_ENABLE_IOS=OFF` \
        -DCOMPILER_RT_ENABLE_WATCHOS=OFF` \
        -DCOMPILER_RT_ENABLE_TVOS=OFF` \
    
    I might include this in a patch soon, but it's a simple change so I may not get round to it for a while.

## Requirements

* [`cmake`](https://cmake.org/)
* [`ninja`](https://ninja-build.org/)
* [`clang`](https://github.com/e-t-h-a-n/esdarwin/wiki/clang)

## Building

1. Download the [`clang`](https://github.com/e-t-h-a-n/esdarwin/wiki/clang) sources.

2. `cd` into the source code directory

        # cd clang-800.0.42.1/src/projects/compiler-rt

3. Create the build directories

        # mkdir -p obj sym

4. Build the library:
   (note that `$OBJROOT`, `$SYMROOT` and `$DSTROOT` must exist for this to succeed)

        sudo -E SDKROOT=$(xcrun --sdk macosx.internal --show-sdk-path) RC_ARCHS="x86_64 i386" RC_INDIGO=YES RC_ProjectName="Libcompiler_rt" RC_ProjectSourceVersion="800.0.42.1" SRCROOT="$PWD" DSTROOT="$PWD/../../../../../builds/compiler_rt-800.0.42.1~darwin_bni~Release" OBJROOT="$PWD/obj" SYMROOT="$PWD/sym" make darwin_bni-Release install