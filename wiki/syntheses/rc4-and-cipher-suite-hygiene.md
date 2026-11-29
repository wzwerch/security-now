---
type: Synthesis
title: "RC4 and cipher suite hygiene"
description: "Weak cipher ordering at banks and fixes."
tags: [security-now, tls]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0501.md, ../sources/sn-0503.md, ../sources/sn-0505.md, ../sources/sn-0506.md, ../sources/sn-0395.md, ../sources/sn-0399.md]
---

# RC4 and cipher suite hygiene

# Overview

Weak cipher ordering at banks and fixes.

# Timeline


* **#395 (2013-03-13)** — New analysis of RC4's biased early key stream clashes with the industry's advice to prefer RC4 against BEAST. ([source](../sources/sn-0395.md))
* **#399 (2013-04-10)** — Steve explains that RC4's 256-byte warm-up was never analyzed and that TLS 1.1/1.2 adoption is the real way out of the RC4-versus-BEAST bind. ([source](../sources/sn-0399.md))
* **#501 (2015-03-31)** — Bank of America lists RC4 first. ([source](../sources/sn-0501.md))
* **#503 (2015-04-14)** — Listeners found worse at their banks. ([source](../sources/sn-0503.md))
* **#505 (2015-04-28)** — Why RC4 was prioritised and SSL Labs plans. ([source](../sources/sn-0505.md))
* **#506 (2015-05-05)** — Firefox disables RC4 with a whitelist. ([source](../sources/sn-0506.md))

# Related

* [RC4](../concepts/rc4.md)
* [Cipher suite ordering](../concepts/cipher-suite-ordering.md)
* [SSL Labs](../entities/ssl-labs.md)

# Citations

[1] [SN 0501 - Listener Feedback #209](../sources/sn-0501.md)
[2] [SN 503 - Listener Feedback #210](../sources/sn-0503.md)
[3] [SN 0505 - Listener Feedback #211](../sources/sn-0505.md)
[4] [SN 0506 - Law Enforcement Backdoors](../sources/sn-0506.md)
[5] [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)
[6] [SN 0399 - Listener Feedback #165](../sources/sn-0399.md)
