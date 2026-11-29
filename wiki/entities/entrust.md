---
type: Entity
title: "Entrust"
description: "One of the oldest public certificate authorities, distrusted by Chrome for certificates issued after 31 October 2024."
entity_type: organization
tags: [certificate-authority, web-pki]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0981.md, ../sources/sn-0982.md, ../sources/sn-0983.md, ../sources/sn-0984.md, ../sources/sn-0985.md, ../sources/sn-0326.md]
---

# Entrust

# Summary

After years of compliance failures and an unconvincing response to Mozilla and Google, Chrome stopped trusting new Entrust TLS certificates. Entrust responded with apologies and a plan to resell certificates issued by SSL.com under an Entrust intermediate, while hoping to rejoin the Chrome root store. It is owned by private equity firm Thoma Bravo and held only about 0.1% of web certificates.

In November 2011 browsers removed a Malaysian intermediate CA whose signing certificate had been issued by Entrust, after it issued weak certificates.

# Related

* [Chrome Root Program](chrome-root-program.md)
* [SSL.com](ssl-com.md)
* [DigiCert](digicert.md)
* [Web PKI and certificate authority trust](../concepts/web-pki.md)

# Mentioned in

* [SN 0981 - The End of Entrust Trust](../sources/sn-0981.md)
* [SN 0982 - The Polyfill.io Attack](../sources/sn-0982.md)
* [SN 0983 - A Snowflake's Chance](../sources/sn-0983.md)
* [SN 0984 - CrowdStruck](../sources/sn-0984.md)
* [SN 0985 - Platform Key Disclosure](../sources/sn-0985.md)
* [SN 0326 - Listener Feedback #130](../sources/sn-0326.md)

# Citations

[1] [SN 0981 - The End of Entrust Trust](../sources/sn-0981.md)
[2] [SN 0982 - The Polyfill.io Attack](../sources/sn-0982.md)
[3] [SN 0983 - A Snowflake's Chance](../sources/sn-0983.md)
[4] [SN 0984 - CrowdStruck](../sources/sn-0984.md)
[5] [SN 0985 - Platform Key Disclosure](../sources/sn-0985.md)
[6] [SN 0326 - Listener Feedback #130](../sources/sn-0326.md)
