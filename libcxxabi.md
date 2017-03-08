Here are some instructions on building libcxxabi. Please read ["Getting Started"](https://github.com/e-t-h-a-n/esdarwin/wiki/Getting-Started) before attempting to build this. This guide is correct as of `clang-800.0.42.1` of Developer Tools 8.2.1 (`developer-tools-821`).

## Notes

Apple likely uses their own `libcxxabi` project, however it is not open source or included as a part of the `clang` project. We can use LLVM's version, though.

## Requirements

* [`cmake`](https://cmake.org/)
* [`clang`](https://github.com/e-t-h-a-n/esdarwin/wiki/clang) (you only need the clang sources to build libcxxabi, you do not need to perform a full build)

## Building

1. Go and [download libcxxabi](https://releases.llvm.org/3.9.1/libcxxabi-3.9.1.src.tar.xz) (try to use the latest version. This link points to libcxxabi-3.9.1).
2. You will also need Apple's [`clang`](https://github.com/e-t-h-a-n/esdarwin/wiki/clang) sources.
3. Extract the `libcxxabi` sources into `clang-X.Y.Z/src/projects/libcxxabi`
4. Create a build directory for `libcxxabi` (I usually use `clang-X.Y.Z/src/projects/libcxxabi-build`)
5. Configure and generate project files with CMake:

    ```
    cmake -G "Unix Makefiles" /path/to/libcxxabi/sources/ -DLLVM_PATH=/path/to/clang/sources/ -DCMAKE_OSX_ARCHITECTURES="i386;x86_64"
    ```

6. Build with make:

   ```
   make
   ```

## Creating a binary archive / distribution / darwinbuild "root"

Use `make` to create a binary distribution:
```
make install DESTDIR=/path/to/binary/distribution/
```