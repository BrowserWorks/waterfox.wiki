# Known Issues

## macOS

### When building `Classic` on macOS 10.15 and later, running `./mach run` after building results in `Unexpected response from server` when trying to connect to websites.

This occurs due to missing libraries. 

```
cp objdir-classic/security/nss/lib/freebl/freebl_freebl3/libfreebl3.dylib objdir-classic/security/
cp objdir-classic/security/nss/lib/ckfw/builtins/builtins_nssckbi/libnssckbi.dylib  objdir-classic/security/
cp objdir-classic/security/nss/lib/softoken/legacydb/legacydb_nssdbm3/libnssdbm3.dylib  objdir-classic/security/
cp objdir-classic/security/nss/lib/softoken/softoken_softokn3/libsoftokn3.dylib  objdir-classic/security/
```