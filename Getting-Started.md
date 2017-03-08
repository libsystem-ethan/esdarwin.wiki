# Getting Started

## Requirements
* A Mac (preferably running the version of macOS that corresponds to the version of Darwin that you would like to build)
* [Xcode and The Xcode Command-Line Tools](https://developer.apple.com/downloads/)
* [The Darwin source code](https://opensource.apple.com/)

## Recommended Setup
I have the following directory tree set up, that I find very useful for building Darwin projects:
```
darwin
└── macos-10123
    ├── SDKs
    │   └── MacOSX10.12.internal.sdk
    ├── builds
    │   ├── Libc-1158.30.7
    │   ├── dyld-421.2
    │   ├── objc4-706
    │   ├── xnu-3789.41.3
    │   ├── ...
    ├── destroot
    │   ├── System
    │   ├── bin
    │   ├── private
    │   └── usr
    ├── diffs
    │   └── dyld-421.2
    ├── header_root
    │   ├── AppleInternal
    │   ├── Applications
    │   ├── Library
    │   ├── System
    │   └── usr
    ├── headers
    │   ├── AppleFileSystemDriver-21
    │   ├── AppleRAID-8.30.1
    │   ├── AppleUSBIrDA-145.2.4
    │   ├── AvailabilityVersions-26.30.3
    │   └── ...
    ├── sources
    │   ├── AppleFileSystemDriver-21
    │   ├── AppleRAID-8.30.1
    │   ├── AppleUSBIrDA-145.2.4
    │   ├── AvailabilityVersions-26.30.3
    │   └── ...
    └── tarballs
        ├── AppleFileSystemDriver-21.tar.gz
        ├── AppleRAID-8.30.1.tar.gz
        ├── AppleUSBIrDA-145.2.4.tar.gz
        ├── AvailabilityVersions-26.30.3.tar.gz
        └── ...
```
I think it's pretty self-explanatory what each directory is for, but here are some descriptions:
* `darwin`: A top level directory which encompasses all of the Darwin source code
* `macos-10123`: The directory that corresponds to the source code released for that macOS version on opensource.apple.com
* `SDKs`: Contains SDKs that we can use to build Darwin projects
* `builds`: Contains the built projects in their own destroots
* `destroot`: Contains all of the built projects in one destroot. Useful for chroot jails or creating Darwin images.
* `diffs`: Contains patches for Darwin projects
* `header_root`: Contains the headers for projects in one destroot. Useful for creating SDKs and working around building low-level projects with awkward dependencies.
* `headers`: Contains the headers for projects in their own destroots 
* `sources`: Contains the source code for Darwin projects
* `tarballs`: Contains the tarballs for the source code of Darwin projects.

## Creating SDKs

Once you have downloaded the Darwin sources, extracted them and cloned this repository (one day my DarwinBuilder may be able to this whole step for you, but it's nowhere near completed yet, so this will have to be done manually), you will need to complete `installhdrs` for every project. To help with this, I created `useful-scripts/darwin-header-installer/darwin-header-installer`. To use this, define:
* `PROJECTS` as the directory containing all the extracted sources
* `INDIVIDUAL_HEADER_OUT` to the output directory containing headers grouped by project
* `COMBINED_HEADER_OUT` as the output directory for all headers

Then you will need to make a copy of the default macOS SDK. In your copy, edit SDKSettings.plist. You will need to change:
* `CanonicalName` to something other than `macosx`. `macosx.internal` is a good choice, as lots of Darwin projects  are set to use this by default.
* `DisplayName` to something that will recognisable from within Xcode.

When done, ensure that you have a symlink to the SDK in `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/`. Then, use `rsync` to copy all of the headers from COMBINED_HEADER_OUT to the SDK. The rsync command should look something like:
```
rsync -arP $COMBINED_HEADER_OUR/ $SDKROOT/
```
Where SDKROOT is your new SDK. Remember to ensure that all paths end in slashes otherwise rsync may not copy the headers over.

Now that you've built an SDK, you can go and build some Darwin projects!