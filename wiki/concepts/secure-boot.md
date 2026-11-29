---
type: Concept
title: "UEFI Secure Boot"
description: "UEFI mechanism that verifies signed firmware and boot components."
tags: [firmware, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0985.md, ../sources/sn-0500.md, ../sources/sn-0501.md, ../sources/sn-0320.md]
---

# UEFI Secure Boot

# Summary

PKfail showed hundreds of devices rely on a known test key, so Secure Boot is effectively bypassed.

Steve explains platform key, key exchange key and allow/deny databases, and the controversy over Windows 10 OEMs possibly removing the off switch.

In September 2011, after Microsoft announced UEFI Secure Boot for Windows 8 certified hardware, Steve described it as a TPM-anchored chain in which every boot stage and signed OS component is verified before loading, nipping boot-time rootkits in the bud. He and Leo noted the feature could be disabled, so Linux was not locked out, while conceding it adds more things that can break.

# Related

* [PKfail](../entities/pkfail.md)
* [Binarly](../entities/binarly.md)
* [Measured Boot](measured-boot.md)
* [UEFI firmware security](uefi-firmware-security.md)

# Mentioned in

* [SN 0985 - Platform Key Disclosure](../sources/sn-0985.md)
* [SN 0500 - Windows Secure Boot](../sources/sn-0500.md)
* [SN 0501 - Listener Feedback #209](../sources/sn-0501.md)
* [SN 0320 - Listener Feedback #127](../sources/sn-0320.md)

# Citations

[1] [SN 0985 - Platform Key Disclosure](../sources/sn-0985.md)
[2] [SN 0500 - Windows Secure Boot](../sources/sn-0500.md)
[3] [SN 0501 - Listener Feedback #209](../sources/sn-0501.md)
[4] [SN 0320 - Listener Feedback #127](../sources/sn-0320.md)
