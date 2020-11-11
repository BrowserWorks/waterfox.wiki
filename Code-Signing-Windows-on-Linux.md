# 📋 Requirements

Using `Debian 10`, hardware token must be inserted at all times. Based on [UEFI Secure Boot signing using a DigiCert eToken](https://www.ipxe.org/appnote/etoken). Instructions should be similar for a HSM, utilising `libsofthsm2` as seen [here](https://www.nxp.com/docs/en/application-note/AN12812.pdf#_OPENTOPIC_TOC_PROCESSING_d120e500).

### 🔐 SafeNet Authentication Client
```
wget https://www.globalsign.com/en/safenet-drivers/USB/10.7/Safenet_Linux_Installer_DEB_x64.zipunzip Safenet_Linux_Installer_DEB_x64.zip
unzip Safenet_Linux_Installer_DEB_x64.zip
sudo dpkg -i safenetauthenticationclient_10.7.77_amd64.deb
sudo apt install -f
```

### 📦 Packages
```
sudo apt install osslcodesign libengine-pkcs11-openssl opensc libsofthsm2
```

### ✍️ Extracting the public certificate and using it to sign

`pkcs11-tool --module libeToken.so --list-objects`

Note down the latest certificate on the token (usually furthest down):

```
Certificate Object; type = X.509 cert
  label:      {LABEL}
  subject:    DN: businessCategory=Private Organization/serialNumber=08071145/jurisdictionC=GB, C=GB, ST=Greater London, L=London/street=153-157 Cleveland Street, O=Waterfox Limited, CN=Waterfox Limited
  ID:         {ID}
```

Also note the slot, although there will typically be only one inserted:
`Using slot 1 with a present token (0x1)`

Next, extract the certificate using the {ID} above

`pkcs11-tool --module libeToken.so --read-object --type cert --id {ID} | openssl x509 -inform DER -out codesigning.crt`

Now, sign the various `.exe` and `.dll` files as so:
```
osslsigncode -pkcs11engine /usr/lib/x86_64-linux-gnu/engines-1.1/pkcs11.so \
             -pkcs11module /usr/lib/libeToken.so -certs codesigning.crt \
             -h sha256 -askpass -t http://timestamp.digicert.com \
             -key {ID} \
             -in {FILE}.exe -out {FILE}.exe
```