For Waterfox based on Firefox 78 ESR and onwards, Windows builds are now done on Linux.

## ♻️ Environment

Any sufficiently modern Linux environment should suffice. Ideally one using kernel `4.14` or later. The below instructions are using a Debian based distro.

The tool-chain used is one based on the tools built by Mozilla. The only differences are modifications to the `mingw-w64` headers to fix compilation of `WebRTC`. 

#### [🔻 DOWNLOAD TOOL-CHAIN](https://cdn.waterfox.net/tools/tooltool9.tar.zst)

Based on:

> [clangmingw.tar.zst](https://firefox-ci-tc.services.mozilla.com/api/index/v1/task/gecko.cache.level-3.toolchains.v3.linux64-clang-9-mingw-x64.latest/artifacts/public/build/clangmingw.tar.zst)
> [rustc.tar.zst](https://firefox-ci-tc.services.mozilla.com/api/index/v1/task/gecko.cache.level-3.toolchains.v3.mingw32-rust-1.43.latest/artifacts/public/build/rustc.tar.zst)
> [cbindgen.tar.xz](https://firefox-ci-tc.services.mozilla.com/api/index/v1/task/gecko.cache.level-3.toolchains.v3.linux64-cbindgen.latest/artifacts/public/build/cbindgen.tar.xz)
> [fxc2.tar.xz](https://firefox-ci-tc.services.mozilla.com/api/index/v1/task/gecko.cache.level-3.toolchains.v3.linux64-mingw-fxc2-x86.latest/artifacts/public/build/fxc2.tar.xz)

Extract the tool-chain using `tar --zstd -xf tooltool9.tar.zst` wherever you please. Typically the user home directory is used `$HOME/tooltool9`.

## 📦 Additional Packages

You have the choice between using the bootstrap tool or manually installing the required packages via your distributions package manager.

#### Bootstrap (Recommended)

`./mach bootstrap`

⚠️ N.B. You will also need to `apt install upx wine wine64-tools nsis p7zip-full` and `cargo install sccache` as these aren't included in the bootstrapping process. You will need to add a new rust target as well with `rustup target add x86_64-pc-windows-msvc`.

#### Packages to install manually

Rust and `libssl-dev` for `sccache`

```
sudo apt install libssl-dev
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
cargo install sccache
```

```
apt-get update && \
    apt-get install \
      autoconf \
      autoconf2.13 \
      automake \
      bison \
      build-essential \
      curl \
      cmake \
      flex \
      gawk \
      gcc-multilib \
      gnupg \
      jq \
      libbz2-dev \
      libcurl4-openssl-dev \
      libssl-dev \
      libxml2-dev \
      libtool \
      libucl-dev \
      ninja-build \
      nsis \
      p7zip-full \
      procps \
      python-pip \
      python-setuptools \
      python-virtualenv \
      python3-distutils-extra \
      python3-requests \
      python3-pytoml \
      subversion \
      tar \
      upx \
      unzip \
      uuid \
      uuid-dev \
      wget \
      wine \
      zip \
      zlib1g-dev
```

## 🏗 Build

To build, make sure you utilise the correct configuration file when building:

`MOZCONFIG=.mozconfig-x86_64-w64-mingw32 ./mach build`

## 🔑 Code Signing 

Install SafeNet drivers.

```
wget https://www.globalsign.com/en/safenet-drivers/USB/10.7/Safenet_Linux_Installer_DEB_x64.zipunzip Safenet_Linux_Installer_DEB_x64.zip
unzip Safenet_Linux_Installer_DEB_x64.zip
sudo dpkg -i safenetauthenticationclient_10.7.77_amd64.deb
sudo apt install osslsigncode libengine-pkcs11-openssl opensc libsofthsm2
```

Required files: `pkcs11.so` (libengine-pkcs11-openssl), `libeToken.so` (Safenet Authentication Client)

Related: https://www.ipxe.org/appnote/etoken

`pkcs11-tool --module libeToken.so --list-objects`

```
osslsigncode -pkcs11engine /usr/lib/x86_64-linux-gnu/engines-1.1/pkcs11.so \
             -pkcs11module /usr/lib/libeToken.so -certs codesigning.crt \
             -h sha256 -askpass -t http://timestamp.digicert.com \
             -key f2a1e40059e62feb \
             -in /home/alex/Waterfox/obj-x86_64-w64-mingw32/dist/waterfox/waterfox.exe -out /home/alex/Waterfox/obj-x86_64-w64-mingw32/dist/waterfox/waterfoxs.exe
```

## Create VFAT to use clang-cl

Creating an empty file system.

`dd if=/dev/zero of=fat.fs bs=1024 count=10485760`

Size of FS is bs✖️count.

Format the FS as VFAT.

`sudo mkfs.vfat fat.fs`

Mount the FS.

`sudo mount -t vfat fat.fs /mnt/ -o rw,umask=0000`

Copy files via [mcopy](https://stackoverflow.com/questions/22385189/add-files-to-vfat-image-without-mounting/29798605#29798605)

`mcopy -s -i fat.fs {FILES} ::`