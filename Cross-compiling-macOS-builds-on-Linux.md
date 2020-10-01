## ♻️ Environment

#### [🔻 DOWNLOAD TOOL-CHAIN](https://cdn.waterfox.net/tools/workspace.tar.zst)

Extract the tool-chain using `tar --zstd -xf workspace.tar.zst` wherever you please. Typically the user home directory is used `$HOME/workspace`.

## 📦 Additional Packages

You have the choice between using the bootstrap tool or manually installing the required packages via your distributions package manager.

#### Bootstrap (Recommended)

`./mach bootstrap`

Make sure to also install `sccache` after `rust` is installed in the bootstrap with `cargo install sccache`.

## 🏗 Build

To build, make sure you utilise the correct configuration file when building:

`MOZCONFIG=.mozconfig-x86_64-apple-darwin ./mach build`