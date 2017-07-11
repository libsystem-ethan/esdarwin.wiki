Here are some instructions on building Libc. Please read ["Getting Started"](https://github.com/e-t-h-a-n/esdarwin/wiki/Getting-Started) before attempting to build this. This guide is correct as of `Libc-1158.50.2` of macOS Sierra 10.12.3 (`macos-10124`).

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

* * * * *

### Notes about corecrypto dependancy:

So, if you don't know already, `corecrypto` is Apple's low-level cryptography library. It can be downloaded at [Apple's Security Page](https://developer.apple.com/security) (look at the bottom). It is relatively easy to compile, from what I can remember, however it cannot be redristributed due to legal reasons, which makes developing on some parts of Darwin slightly more difficult.

My patch under `macos-10124/patches/Libc-1158.50.2/Libc-1158.50.2.diff`
modifies `arc4init` in `gen/FreeBSD/arc4random.c` so that it no longer uses `corecrypto` functions. You can compile corecrypto yourself and remove the patch by editing:

	#ifndef __ESDARWIN__
	
to:

	#if 0 == 0
	
and link to corecrypto by adding `-Wl,-upward-lcorecrypto` to `UPWARD_LDFLAGS` in `xcodescripts/libc.xcconfig`

**Note: the macOS 10.12.3 destroot used to contain corecrypto, but I had to use `git filter-branch` to remove it because of the copyright issues. I haven't recompiled Libc with this patch, so dyld wil complain about `/usr/lib/system/libcorecrypto.dylib` being missing when loading `/usr/lib/system/libsystem_c.dylib`. This has been fixed in my macOS 10.12.4 destroot, but I haven't updated it (and won't) for the macOS 10.12.3 destroot.**

* * * * *

### Notes about exit():

`void exit(int status)` is called when the `int main()` function of a C program `return`s. Apple does not make their implementation of `exit` open-source (the last one was from `Libc-997.90.3/stdlib/FreeBSD/exit.c`). If exit doesn't include a call to `_exit` (which is the symbol `__exit` from `libsystem_kernel.dylib`) then all C/C++ programs will exit in a segmentation fault 