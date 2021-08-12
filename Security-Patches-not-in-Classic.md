Since 2017, where Classic remained on v56 and the browsers split off, not all patches have applied to Classic. Some of the patches may still be needed, but the changes between versions so numerous between ESRs making merging difficult if not impossible. Feel free to try and patch these, any help is appreciated. 

SECURITY PATCHES UNABLE TO FIND: 
> * Bug 1368981
> * Bug 1346515
> * Bug 1348955
> * Bug 1385112
> * Bug 1371657
> * Bug 1380824
> * Bug 1360334 

Unable to patch from 58:

> * Bug 1421099
> * Bug 1425267
> * Bug 1421324
> * Bug 1396399
> * Bug 1281965
> * Bug 1412645 applied, but RE-VISIT IF SSL ISSUES!
> * Bug 1412653 — maybe add?
> * Bug 1413143
> * Bug 1415770 !— Keep an eye out for nsGlobalWindow issues
> * https://hg.mozilla.org/releases/mozilla-release/log?rev=1416879 - BIG PATCH! Investigate
> * Bug 1423770 / Bug 1426449 <— would need to update WebRTC
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/e22ad6020423414ef531b213cbac7921f9b3a926
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/aabdc823a2ed2fac55cb622fb4f276486e37c543
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/bb0fbc3f097e4f1cebdbaacd402b0be7023cb290
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/d928031b7f170eeeb06d3d5733856d8bcf575f59
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/d44bc8b55b6a7e59971fc4c5b11c40d4dc356bbb
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/c07342de355c15909a69f4b587670c12e4e5bc2c
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/351ecbf2ae5acd9620de55e84841a0fdca769b1b
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/16ddd5f4b13e4991da0563e25428f88b37d54527
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/df7a0bd80d5219b82dd0a01442446407f25bca76
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/09a1fbacd795004309876f89ba0d08ad4502b01e
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/1f27bcfc588f8c7a34a8728b40aa6888250c3cbc
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/95c2d5c476a9fd66a12aaf7df0b64211bb660ce6
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/b8536fb3f53139fd03dc27163762722646dd8c0d
> * https://hg.mozilla.org/releases/mozilla-esr78/log?rev=1666300
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/72378c07b64e2d08dbceba292978f47cf624688d
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/6cd6e605771c7e5e7ed3abeb51cc6d707cfb7f5e
> * Possible: https://hg.mozilla.org/releases/mozilla-esr78/rev/6b4cbc7eed7091dc4333ddab68a0044ce1ace44d
> * / https://hg.mozilla.org/releases/mozilla-esr78/rev/1fc7bc532192688bbb251aebb28baaf3ab31076f
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/cd926b0711d5e791a92b65a2b09eaa1f330ab082
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/74c1b8acee3828ec9d568a15b90a7fd88067b317
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/ceee64adc3b75dfac8828b9f48284b90de79dbe2
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/9d89e0112dabb153f72187b98e5e75f12b8f7715
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/9c662ba110119d98664428c3a9de597a06e5ac7e
> * https://www.mozilla.org/en-US/security/advisories/mfsa2020-55/#CVE-2020-26973 - Not using stylo
> * https://www.mozilla.org/en-US/security/advisories/mfsa2020-55/#CVE-2020-26974 - Not implemented
> * Bug 1674343 
> * Bug 1674278
> * Bug 1674835
> * Bug 1680410
> * Bug 1681268 
> * Bug 1685420 

Patches not applied from ESR68 onward

> * https://hg.mozilla.org/releases/mozilla-esr68/rev/8d45b6fe18e95aa6a0c73906d648c9c2ed71652d
> * https://hg.mozilla.org/releases/mozilla-esr68/rev/16ef2c272cbf77343967a31c1ee48c1799653f05
> * https://hg.mozilla.org/releases/mozilla-esr68/rev/92ccede01d7dc4e43b2b3353b769ea7d10b90fc0
> * https://hg.mozilla.org/releases/mozilla-esr68/rev/747a334cde4680aa8dda94b0420ae215d4f218eb
> * https://hg.mozilla.org/mozilla-central/rev/0cb31b4bc6f4d5a06b21441c500fe5bf31c976b7
> * https://hg.mozilla.org/releases/mozilla-esr68/rev/01f6b1c6b4dc8a54b20ff64c578747a753045c7c
> * https://hg.mozilla.org/releases/mozilla-esr68/rev/8b4ed9c4a3cb0598d10baaee12353f81e54a7c0c
> * https://hg.mozilla.org/releases/mozilla-esr68/rev/35a6d667978cfb807610e11b84fd126891bfcc7e
> * Bug 1598605
> * Bug 1595470
> * Bug 1612636
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/f8fc6ba229c28bb620399cb4bd85be4d00c79f14
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/f417ba9c240d7608d6ca018474b9795ce1d781fd
> * https://hg.mozilla.org/releases/mozilla-esr60/rev/2c48318c977b5504d22d7b6c648205ebd92fa2a0
> * https://hg.mozilla.org/releases/mozilla-esr60/rev/2db1de7836b82ebecbd96a4067b1976077a6394c (and related)
> * https://hg.mozilla.org/releases/mozilla-esr68/rev/80108a939b146428824fae0971eb74c561498791
> * https://hg.mozilla.org/releases/mozilla-esr68/rev/e17129d84f13cc84f3a09d23bcbb005194573e23
> * https://hg.mozilla.org/releases/mozilla-esr68/rev/47e62b30b420424780a69b7fc9e2fa07c486e8b1
> * https://hg.mozilla.org/releases/mozilla-esr68/rev/ecbab5f12b0bf7838e45eca5e0736c54df39b2e9
> * https://hg.mozilla.org/releases/mozilla-esr68/rev/bf0ecf78bee2fc40bdaff46c9ca0038c42972e24
> * https://hg.mozilla.org/releases/mozilla-esr68/rev/f60d8342433b0e9e25f2c98dc63fc98dc058fe9c
> * https://hg.mozilla.org/releases/mozilla-esr68/rev/701d20f4cfb68b411d2565388158ddd925db6940
> * https://github.com/mozilla/gecko-dev/commit/031109bc3b59fb05b85f1c37ea642a78479c52f6
> * https://github.com/mozilla/gecko-dev/commit/68f696efd8851a79a8ba2ac79e3d99d8fafa9624
> * https://github.com/mozilla/gecko-dev/commit/f959b7206d017689a4b7380b83021cfe75920e95
> * https://github.com/mozilla/gecko-dev/commit/fd391b269395d
> * https://github.com/mozilla/gecko-dev/commit/33620422e58e92e05acf696a74109a2d62a3003e
> * https://github.com/mozilla/gecko-dev/commit/daf725461e87f7caccaad5d860bed951847573b2
> * https://github.com/mozilla/gecko-dev/commit/7609539c64c76938f62337eb16ab39a09bdafbbf
> * https://github.com/mozilla/gecko-dev/commit/f2674b07c1675d882fddbcf2801e2b3482be24a8
> * https://hg.mozilla.org/releases/mozilla-esr68/rev/5f9ff1280e366fdc53d2d51856f3362b9d168437
> * https://hg.mozilla.org/releases/mozilla-esr68/rev/b0fd38afeff7d0f7ac0e3c7b99ad5256ce3bb449
> * https://hg.mozilla.org/releases/mozilla-esr68/rev/a1f1348c253ce75ba99d4d1ca573b0de8ad9e94a
> * https://hg.mozilla.org/releases/mozilla-esr68/rev/29e0f41feada2b66484d700d544503cb61c12f18
> * https://hg.mozilla.org/releases/mozilla-esr68/rev/45d7ff077528a63ae20590250e116d45581e9e1f
> * https://hg.mozilla.org/releases/mozilla-esr68/rev/3394cb213d2dc60873c6181b50e66323a8e5e52b
> * https://hg.mozilla.org/releases/mozilla-esr68/rev/1d43439c78e8fd7174c757fcf362c146cb40a100
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/70b9086b702c80e3a9f22a8cb7ac302f8d361bec
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/748f749fda1daddeee3f5b01c85b0b59261c15d4
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/0383a8c82b7d1dadb6b9054420d28d35199e0adc (Code does not exist)
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/e657d09ce4140019b66efcb97f3c6d08034cacb9 (Requires nsIURIMutator)
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/dbfd477ed09853fa997da42f9cb6cc325f177956 (Code does not exist)
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/548acfe955afeaedd326cc55a281542a57da589a
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/106fff71bae26aa8c372966e8a4f6745e36db8e1
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/84e39acf7cdffb444589f73d4c6ece687ef66ad0
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/0dac34b853c6879d421456128afa3c4a5a4e86ff
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/ffc0618e5350338385794ded6e04bd3a295536ea (Test only)
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/410f1560869ba12b9bf733cb378d2e0e4c3da96b (Test only)
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/f326cd8f9f19a8f3b5edf9d6838fdce5b02d9c64 (Amends code that doesn't exist)
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/0c2865c2251ac8cba28d84c1165638fb0bd95c5f (Amends code that doesn't exist)
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/b527fc1610192d2d16d08c843734e2d7c1bac665 (Code does not exist)
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/80e97d09f4228dd90ef55ae0bc430df51702919d (No remote settings)
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/fbc70bf645341fc25848c39d7b48baa68714fb28 (Code does not exist)
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/36bca8ad92bd909da489c12bed53b162d5000640 (Requires nsIURIMutator)
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/17211c48aea7faa406234fb08bd90b73ad4e7537
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/3d3d5640bfac60507d42648dc4d9c20e9e0f84a8 (Requires MOXAccessible)
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/0546e17473e21b2f872b21cb88aebcff9936aa9a (Code does not exist)
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/c3427a79e7df1e101163eefbfbb49a76480a967d
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/0d35cd18cdd357fb07e511ea5b922d95bdd3f812 (Code does not exist)
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/65d51d00fb9ec78db97ab18efd68fcc3e73f2877
> * https://hg.mozilla.org/releases/mozilla-esr78/rev/7d8548789b6c540da86256a96c81cdfe25ae2130 (Requires refactoring)