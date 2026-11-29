---
type: Entity
title: "UPEK"
description: "Maker of laptop fingerprint readers whose software stored Windows passwords insecurely."
entity_type: organization
tags: [biometrics, passwords, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0369.md, ../sources/sn-0373.md, ../sources/sn-0374.md, ../sources/sn-0375.md]
---

# UPEK

# Summary

In 2012 UPEK's fingerprint login software, shipped on laptops from Acer, Asus, Dell, Lenovo, Samsung, Sony, Toshiba and other vendors, was found to store the user's Windows password in the registry with only trivial, reversible encoding, which also undermined EFS. Steve called it a classic weakest-link failure.

After ElcomSoft's August 2012 warning, Adam Caudill and Brandon Wilson reproduced and published how UPEK's Protector Suite protected stored Windows passwords with "AES-56," AES-256 with 200 key bits padded with zeros, apparently to meet export rules. Steve advised changing the Windows password and not giving it to the UPEK software until fixed.

In October 2012 AuthenTec, which owned UPEK, disputed ElcomSoft's "barely obfuscated" description, compared the risk to keyloggers and released a Protector Suite 2012 update with a hardened key-generation algorithm; keys kept on the sensor via Store To Device were unaffected. Steve called the response unsatisfying finger-pointing that still disclosed nothing.

Asked in 2012 how worried to be about UPEK's stored credentials, Steve said the practical risk is mostly from malware already on the machine, since Windows itself never stores reversible credentials and registry entries have granular ACLs.

# Related

* [Biometric authentication](../concepts/biometric-authentication.md)

# Mentioned in

* [SN 0369 - Internet Identity Update](../sources/sn-0369.md)
* [SN 0373 - Listener Feedback #152](../sources/sn-0373.md)
* [SN 0374 - ECC - Elliptic Curve Cryptography](../sources/sn-0374.md)
* [SN 0375 - Listener Feedback #153](../sources/sn-0375.md)

# Citations

[1] [SN 0369 - Internet Identity Update](../sources/sn-0369.md)
[2] [SN 0373 - Listener Feedback #152](../sources/sn-0373.md)
[3] [SN 0374 - ECC - Elliptic Curve Cryptography](../sources/sn-0374.md)
[4] [SN 0375 - Listener Feedback #153](../sources/sn-0375.md)
