Portions of this guide taken from [Building Firefox - Mozilla | MDN](https://developer.mozilla.org/en-US/docs/Mozilla/Developer_guide/Build_Instructions/Simple_Firefox_build)

# Windows

## Getting Ready

To build Waterfox on Windows, you need a `64-bit` version of `Windows 7` or later and about `40 GB` of free space on your hard drive. You can make sure your version of Windows is `64-bi`t on `Windows 7` by right-clicking on “Computer” in your “Start” menu, clicking “Properties” and then “System”. On `Windows 8.1` and `Windows 10`, right-clicking the “Windows” menu button and choosing “System” will show you the same information. You can alternatively press the “Windows” and “Pause Break” buttons simultaneously on your keyboard on any version of Windows.

## Visual Studio 2017

Both `Current` and `Classic` require Visual Studio 2017. You can [download](https://docs.microsoft.com/en-us/visualstudio/releasenotes/vs2017-relnotes) various editions of 2017 [here](https://docs.microsoft.com/en-us/visualstudio/releasenotes/vs2017-relnotes). 

When installing, the following workloads must be checked:

* "Desktop development with C++" (under the Windows group)
* "Game development with C++" (under the Mobile & Gaming group)

## Git and LLVM

You will need [Git](https://git-scm.com/download/win) installed before proceeding, please make sure it is installed and environment variables are set, either for the user profile or system wide. 

You will also need LLVM 8.0.1 for Windows 64-Bit [downloaded](http://releases.llvm.org/download.html#8.0.1) and installed, with environment variables set as well.

## MozillaBuild

You will need the [latest MozillaBuild environment](https://ftp.mozilla.org/pub/mozilla.org/mozilla/libraries/win32/MozillaBuildSetup-Latest.exe) to build Waterfox on Windows. Once installed, it is recommended that you modify the `start-shell.bat` to have the following contents:

```
@ECHO OFF

SETLOCAL ENABLEEXTENSIONS ENABLEDELAYEDEXPANSION

REM Reset some env vars.
SET CYGWIN=
SET INCLUDE=
SET LIB=
SET GITDIR=

REM mintty is available as an alternate terminal, but is not enabled by default due
REM to various usability regressions. Set USE_MINTTY to 1 to enable it.
IF NOT DEFINED USE_MINTTY (
  SET USE_MINTTY=
)

SET MOZILLABUILD=%~dp0

REM Find the Git bin directory so we can add it to the PATH.
IF NOT DEFINED MOZ_NO_GIT_DETECT (
  REM Try Windows PATH first
  FOR /F "tokens=*" %%A IN ('where git 2^>NUL') DO SET GITDIR=%%~dpA
  REM Current User 64-bit
  IF NOT DEFINED GITDIR (
    FOR /F "tokens=2*" %%A IN ('REG QUERY HKCU\Software\GitForWindows /v InstallPath 2^>NUL') DO SET "GITDIR=%%B\bin"
  )
  REM Current User 32-bit
  IF NOT DEFINED GITDIR (
    FOR /F "tokens=2*" %%A IN ('REG QUERY HKCU\Software\Wow6432Node\GitForWindows /v InstallPath 2^>NUL') DO SET "GITDIR=%%B\bin"
  )
  REM Local Machine 64-bit
  IF NOT DEFINED GITDIR (
    FOR /F "tokens=2*" %%A IN ('REG QUERY HKLM\Software\GitForWindows /v InstallPath 2^>NUL') DO SET "GITDIR=%%B\bin"
  )
  REM Local Machine User 32-bit
  IF NOT DEFINED GITDIR (
    FOR /F "tokens=2*" %%A IN ('REG QUERY HKLM\Software\Wow6432Node\GitForWindows /v InstallPath 2^>NUL') DO SET "GITDIR=%%B\bin"
  )
)

REM Reset to a known clean path, appending the path to Git if we found it.
IF NOT DEFINED MOZ_NO_RESET_PATH (
  SET PATH=%SystemRoot%\System32;%SystemRoot%;%SystemRoot%\System32\Wbem;%HOMEPATH%\.cargo\bin;C:\Program Files (x86)\Windows Kits\10\bin\10.0.17763.0\x64;C:\Program Files\LLVM\bin
)
IF DEFINED GITDIR (
  SET "PATH=%PATH%;!GITDIR!"
  SET GITDIR=
)
CALL "C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC\Auxiliary\Build\vcvarsall.bat" x64
REM Start shell.
IF "%USE_MINTTY%" == "1" (
  START %MOZILLABUILD%msys\bin\mintty -e %MOZILLABUILD%msys\bin\console %MOZILLABUILD%msys\bin\bash --login
) ELSE (
  IF "%*%" == "" (
    %MOZILLABUILD%msys\bin\bash --login -i
  ) ELSE (
    %MOZILLABUILD%msys\bin\bash --login -i -c "%*"
  )
)
EXIT /B
```

## Getting the source and boostrapping

Launch `start-shell.bat` and [clone](https://help.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository) the [Waterfox repository](https://github.com/MrAlex94/Waterfox). I typically clone it in the directory the shell launches (home directory at `~`). Be careful if there are any spaces in your home directory as this may cause issues. If it does, `cd` to `/c/` or equivalent before cloning.

Once the source code has been cloned, `cd` into the `Waterfox` directory and execute `./mach bootstrap`. I recommend setting up the environment for `2. Firefox for Desktop`. Artifact builds will not work properly. After bootstrap has finished setting up, feel free to start working on either the `Classic` or `Current` branch!

I would recommend setting `rustup default 1.37.0-x86_64-pc-windows-msvc` as the default rust version before building to avoid build issues. Waterfox also uses `[sccache](https://github.com/mozilla/sccache)` to cache build objects to make re-builds faster. This can be installed with `cargo install sccache`. Alternatively you can comment out the line in the `.mozconfig` if you'd rather not use build caching.

Execute `./mach build` to start building Waterfox! After that, you should be done. 

You can read the [Mozilla](https://developer.mozilla.org/en-US/docs/Mozilla/Developer_guide/Build_Instructions/Windows_Prerequisites#Details_and_troubleshooting) guide for troubleshooting issues.