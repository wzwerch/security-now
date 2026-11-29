---
type: Entity
title: "Samsung"
description: "Phone maker whose bundled SwiftKey keyboard and fingerprint reader had flaws in 2015."
entity_type: organization
tags: [android, security, security-now, vendor]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0915.md, ../sources/sn-0918.md, ../sources/sn-0860.md, ../sources/sn-0862.md, ../sources/sn-0505.md, ../sources/sn-0513.md, ../sources/sn-0367.md, ../sources/sn-0371.md, ../sources/sn-0383.md]
---

# Samsung

# Summary

Samsung engineers pasted proprietary chip code into ChatGPT, prompting prompt-length limits; Exynos modem flaws and S10 end of life also appeared.

Tel Aviv University researchers extracted hardware-protected keys on about 100 million Galaxy devices because Keymaster let callers choose IVs; Samsung patched in 2021 but older devices remain exposed.

Samsung shipped Galaxy phones with an unremovable keyboard updating over plain HTTP and an early fingerprint design weakness reported at RSA.

In August 2012 a jury found Samsung willfully infringed Apple patents such as bounce-back scrolling, with damages of about one billion dollars; Leo pointed to internal Samsung emails about a design crisis, while Samsung remained a major Apple parts supplier.

In September 2012 Samsung's TouchWiz dialer on some Galaxy S2, S3, Ace and Beam phones would execute a factory-reset USSD code passed from a web page, QR code or NFC tag; Samsung pushed an over-the-air fix for the S3.

In December 2012 (episode 383) the hacker alephzain revealed that Samsung's kernel for Exynos-based phones, including the Galaxy S2, S3 and Note 2, exposed /dev/exynos-mem with read/write access to all physical memory for every user, a one-click root used by graphics, camera and HDMI code. It was published without notifying Samsung; Chainfire's rooting app offered a switch to close the hole, and Steve advised avoiding new apps until Samsung patched.

# Related

* [ChatGPT](chatgpt.md)
* [AES-GCM nonce reuse](../concepts/aes-gcm-nonce-reuse.md)
* [Samsung-bundled SwiftKey keyboard](swiftkey.md)
* [NowSecure](nowsecure.md)

# Mentioned in

* [SN 0915 - Flying Trojan Horses](../sources/sn-0915.md)
* [SN 0918 - A Dangerous Interpretation](../sources/sn-0918.md)
* [SN 0860 - Trust Dies in Darkness](../sources/sn-0860.md)
* [SN 0862 - QWACs On? or QWACs Off?](../sources/sn-0862.md)
* [SN 0505 - Listener Feedback #211](../sources/sn-0505.md)
* [SN 0513 - Listener Feedback #215](../sources/sn-0513.md)
* [SN 0367 - What a Busy Week!](../sources/sn-0367.md)
* [SN 0371 - Listener Feedback #151](../sources/sn-0371.md)
* [SN 0383 - Listener Feedback #157](../sources/sn-0383.md)

# Citations

[1] [SN 0915 - Flying Trojan Horses](../sources/sn-0915.md)
[2] [SN 0918 - A Dangerous Interpretation](../sources/sn-0918.md)
[3] [SN 0860 - Trust Dies in Darkness](../sources/sn-0860.md)
[4] [SN 0862 - QWACs On? or QWACs Off?](../sources/sn-0862.md)
[5] [SN 0505 - Listener Feedback #211](../sources/sn-0505.md)
[6] [SN 0513 - Listener Feedback #215](../sources/sn-0513.md)
[7] [SN 0367 - What a Busy Week!](../sources/sn-0367.md)
[8] [SN 0371 - Listener Feedback #151](../sources/sn-0371.md)
[9] [SN 0383 - Listener Feedback #157](../sources/sn-0383.md)
