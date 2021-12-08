### Simulate update

> NB: The Browser Console command line (to execute JavaScript expressions) is disabled by default. To enable it set the `devtools.chrome.enabled` preference to true in `about:config`, or set the "Enable browser chrome and add-on debugging toolboxes" (Firefox 40 and later)  option in the developer tool settings.


1. From the menu: select "Browser Console" from the Web Developer submenu in the Firefox Menu (or Tools menu if you display the menu bar or are on macOS).
2. From the keyboard: press `Ctrl+Shift+J` (or `Cmd+Shift+J` on a Mac).


After commit [274e767c24ed1](https://github.com/MrAlex94/Waterfox/commit/274e767c24ed1af7d56a7088490817040e3cb39d), you can test an update by doing the following in the browser console 
```
Services.prefs.getDefaultBranch(null).setCharPref("app.update.url.override", "https://aus.waterfox.net/update/staging/WINNT_x86_64/update.xml")
Services.prefs.getDefaultBranch(null).setCharPref("app.update.url.override", "https://aus.waterfox.net/update/staging/Darwin_x86_64/update.xml")
Services.prefs.getDefaultBranch(null).setCharPref("app.update.url.override", "https://aus.waterfox.net/update/staging/Darwin_aarch64/update.xml")
Services.prefs.getDefaultBranch(null).setCharPref("app.update.url.override", "https://aus.waterfox.net/update/staging/Linux_x86_64/update.xml")
```

For classic:
```
Services.prefs.getDefaultBranch(null).setCharPref("app.update.url", "https://aus.waterfox.net/update/old/test/win-classic/update.xml")
Services.prefs.getDefaultBranch(null).setCharPref("app.update.url", "https://aus.waterfox.net/update/old/test/osx-classic/update.xml")
Services.prefs.getDefaultBranch(null).setCharPref("app.update.url", "https://aus.waterfox.net/update/old/test/linux-classic/update.xml")
```

Creating macOS Release
```
MOZCONFIG=.mozconfig-aggressive ./mach build
MOZCONFIG=.mozconfig-aggressive ./mach package
```

⚠️ Updating from Current -> G3, it seems users stick on the `aurora` channel. Must investigate how to put everyone on same update channel `default`.

G3 + make sure to regex values we don't care about at the moment. Also, make sure to move both default and aurora to the same update XML.

`https://www.waterfox.net/update/Waterfox/2020.10/aurora/Darwin/update.xml → 
https://aus.waterfox.net/update/Waterfox/G3.0.0/en-US/aurora/Darwin%2020.1.0/ISET:SSE4_2,MEM:32768/default/default/update.xml`

`https://www.waterfox.net/update/Waterfox/2020.10/aurora/WINNT/update.xml → https://aus.waterfox.net/update/Waterfox/G3.0.1/en-US/aurora/Windows_NT%2010.0.0.0.19042.630%20(x64)/ISET:SSE4_2,MEM:16383/default/default/update.xml?force=1`

`https://aus.waterfox.net/update/Waterfox/G3.0.0/en-US/default/Linux%204.19.0-12-amd64%20(GTK%203.24.5%2Clibpulse%2012.2.0)/ISET:SSE4_2,MEM:16019/default/default/update.xml?force=1`

Updates currently match all 'Linux ', 'Darwin ' etc - but ideally we want to check for version G3.X.X, then 'Linux ' then redirect for each. version.

### macOS Quirk

When building `Classic` on > macOS 10.15, the correct symlinks aren't created. Copy the following files:

```
cp objdir-classic/security/nss/lib/freebl/freebl_freebl3/libfreebl3.dylib objdir-classic/security/
cp objdir-classic/security/nss/lib/ckfw/builtins/builtins_nssckbi/libnssckbi.dylib objdir-classic/security/
cp objdir-classic/security/nss/lib/softoken/legacydb/legacydb_nssdbm3/libnssdbm3.dylib objdir-classic/security/
cp objdir-classic/security/nss/lib/softoken/softoken_softokn3/libsoftokn3.dylib objdir-classic/security/
```

When there is an XCode update, references may be unset and the build configurator may not pick up these changes and run with empty variables set, such as `STRIP=:`. 

You should be able to fix this by running `sudo xcode-select --install`. If it says the command line tools are already installed, run

```
rm -rf /Library/Developer/CommandLineTools
xcode-select --install
```