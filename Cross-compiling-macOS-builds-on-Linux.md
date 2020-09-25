# Prerequisites

This is for both the `classic` and `current` branch. Make sure to run `./mach boostrap` for _each_ branch before installing further requirements. 

It is recommended you use Ubuntu 20.04 for this. You will need to self build the following projects:

* [osxcross](https://github.com/tpoechtrager/osxcross), making sure to also build `clang` using `./build_clang.sh`. Use the OS X 10.11 SDK for the general toolchain build. You may select whichever paths you like, as long as they are reflected in the `MOZCONFIG` you use. `OSXCROSS_PKG_CONFIG_USE_NATIVE_VARIABLES=1` environment variable must be used when building. It can be defined in the `MOZCONFIG`.
* [libdmg-hfsplus](https://github.com/vitamin-caig/libdmg-hfsplus).

Install the following with your package manager:
`hfsprogs clang-9 libclang-9-dev`

`rustup target add x86_64-apple-darwin` will also need to be added.

# `MOZCONFIG` Requirements

You will need the following options in your `MOZCONFIG` to be able to cross compile to macOS target. Please be aware that order is important, variables must be declared before they are used.

```
CROSS_CCTOOLS_PATH=$topsrcdir/../osxcross/target
CROSS_SYSROOT=$CROSS_CCTOOLS_PATH/SDK/MacOSX10.11.sdk
CROSS_PRIVATE_FRAMEWORKS=$CROSS_SYSROOT/System/Library/PrivateFrameworks
FLAGS="-target x86_64-apple-darwin15 -B $CROSS_CCTOOLS_PATH/bin -isysroot $CROSS_SYSROOT"

export BINDGEN_CFLAGS="$FLAGS"
export CC="$CROSS_CCTOOLS_PATH/bin/o64-clang $FLAGS"
export CPP="$CROSS_CCTOOLS_PATH/bin/o64-clang $FLAGS -E"
export CXX="$CROSS_CCTOOLS_PATH/bin/o64-clang++ $FLAGS"
export DMG_TOOL=/usr/local/bin/dmg
export DSYMUTIL=$CROSS_CCTOOLS_PATH/bin/dsymutil
export HFS_TOOL=hfsplus
export HOST_CC="$CROSS_CCTOOLS_PATH/bin/o64-clang"
export HOST_CFLAGS="-g"
export HOST_CPP="$CROSS_CCTOOLS_PATH/bin/o64-clang -E"
export HOST_CXX="$CROSS_CCTOOLS_PATH/bin/o64-clang++"
export HOST_CXXFLAGS="-g"
export HOST_LDFLAGS="-g"
export LDFLAGS="-Wl,-syslibroot,$CROSS_SYSROOT -Wl,-dead_strip"
export LLVMCONFIG=/usr/local/bin/llvm-config
export MKFSHFS=mkfs.hfs
export OSXCROSS_PKG_CONFIG_USE_NATIVE_VARIABLES=1
export TOOLCHAIN_PREFIX=$CROSS_CCTOOLS_PATH/bin/x86_64-apple-darwin15-

mk_add_options "export LD_LIBRARY_PATH=/usr/local/lib/"
mk_add_options "export REAL_DSYMUTIL=$CROSS_CCTOOLS_PATH/bin/dsymutil"

ac_add_options --with-macos-private-frameworks=$CROSS_PRIVATE_FRAMEWORKS
ac_add_options --with-macos-sdk=$CROSS_SYSROOT
```