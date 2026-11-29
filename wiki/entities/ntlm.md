---
type: Entity
title: "NTLM"
description: "Legacy Windows authentication protocol repeatedly abused for hash leaks."
aliases: ["NTLMv1", "NTLMv2"]
entity_type: software
tags: [authentication, windows]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-1001.md, ../sources/sn-1009.md, ../sources/sn-1013.md, ../sources/sn-0381.md]
---

# NTLM

# Summary

CVE-2024-43451 let a .URL file leak NTLM hashes on right-click, used against Ukrainian organisations. Microsoft has stopped investing in NTLM fixes. NTLMv1 and NTLMv2 flaws appeared in later Patch Tuesdays.

Episode 381 (2012) cited GPU cracking rates of 348 billion NTLM guesses per second, about 5.5 hours for any 8-character password, and explained that the older LanMan hash used by Windows XP uppercases the password and splits it into two 7-character halves, so every XP LanMan password could be brute-forced in six minutes.

# Related

* [0patch](0patch.md)
* [Patch Tuesday](../concepts/patch-tuesday.md)

# Mentioned in

* [SN 1001 - Artificial General Intelligence (AGI)](../sources/sn-1001.md)
* [SN 1009 - Attacking TOTP](../sources/sn-1009.md)
* [SN 1013 - Chrome Web Store Is a Mess](../sources/sn-1013.md)
* [SN 0381 - Listener Feedback #156](../sources/sn-0381.md)

# Citations

[1] [SN 1001 - Artificial General Intelligence (AGI)](../sources/sn-1001.md)
[2] [SN 1009 - Attacking TOTP](../sources/sn-1009.md)
[3] [SN 1013 - Chrome Web Store Is a Mess](../sources/sn-1013.md)
[4] [SN 0381 - Listener Feedback #156](../sources/sn-0381.md)
