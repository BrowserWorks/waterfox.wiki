# Quick Waterfox Build

These instructions will allow you to create a quick Waterfox build.

## Setup:

Depending on your Operating System you will need to carry out a different process to prepare your machine. So firstly complete the instructions for your OS and then continue following these build instructions.

* [Windows Build Prerequisites](https://developer.mozilla.org/en-US/docs/Developer_Guide/Build_Instructions/Windows_Prerequisites)
* [Linux Build Prerequisites](https://developer.mozilla.org/en-US/docs/Simple_Firefox_build/Linux_and_MacOS_build_preparation)
* [Mac OS X Build Prerequisites](https://developer.mozilla.org/en-US/docs/Mozilla/Developer_guide/Build_Instructions/Mac_OS_X_Prerequisites)

## Get the source

Get the latest source code from this GitHub repository.

`git clone git@github.com:MrAlex94/Waterfox.git`

## Build Configuration

By default, the build system creates a release build of Waterfox for Windows. If that's not exactly what you want, you can modify the `.mozconfig` file located on the root source tree.

### Mac OS X `.mozconfig`

    MOZ_REQUIRE_SIGNING=0
    MOZ_ADDON_SIGNING=0
    
    mk_add_options AUTOCLOBBER=1
    mk_add_options MOZ_MAKE_FLAGS=-j8
    mk_add_options MOZ_OBJDIR=objdir
    
    
    ac_add_options --enable-application=browser
    ac_add_options --enable-update-channel=release
    ac_add_options --disable-profiling
    ac_add_options --disable-eme
    ac_add_options --disable-tests
    ac_add_options --with-ccache=/usr/local/bin/ccache
    ac_add_options --disable-crashreporter
    ac_add_options --disable-maintenance-service
    ac_add_options --enable-optimize="-Oz -march=core2 -w"
    ac_add_options --enable-updater
    ac_add_options --disable-verify-mar
    ac_add_options --disable-webapp-runtime
    ac_add_options --disable-websms-backend
    ac_add_options --with-app-basename=Waterfox
    ac_add_options --with-app-name=waterfox
    ac_add_options --with-branding=browser/branding/waterfox
    ac_add_options --with-distribution-id=org.Waterfoxproject

## Building

`./mach build`

## Running

Various temporary files, libraries, and the Waterfox executable will be found in your object directory (under objdir/).

To run the newly created Waterfox instance, use the mach command

`./mach run`

The Waterfox executable and its dependencies are located under the dist/bin folder under the object directory. In particular, Waterfox is (depending on the OS) at

    Windows: obj-.../dist/bin/waterfox.exe
    OS X: obj-.../dist/Waterfox.app/Contents/MacOS/waterfox

## Rebuilding

To build after making changes, run

`./mach build`

again. This will only rebuild what is necessary for these changes.