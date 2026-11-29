---
type: Concept
title: "PBKDF2"
description: "Password key derivation function with many iterations."
aliases: ["PBKDF"]
tags: [cryptography, passwords, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0904.md, ../sources/sn-0905.md, ../sources/sn-0907.md, ../sources/sn-0911.md, ../sources/sn-0512.md, ../sources/sn-0513.md, ../sources/sn-0347.md, ../sources/sn-0358.md, ../sources/sn-0360.md]
---

# PBKDF2

# Summary

Strength scales only linearly with iteration count. LastPass defaults of 1, 500 and 5,000 for old accounts made vault cracking feasible; OWASP and Bitwarden raised recommendations to 600,000. Steve argues non-memory-hard functions are obsolete.

LastPass uses local iterations plus 100,000 server iterations.

In 2012 Steve explained that iOS derives its 256-bit file system key from the passcode with 10,000 rounds of PBKDF2 mixed with device-unique hardware keys, so guessing must run on the device at about four tries per second; WPA2 uses 4,096 rounds and BlackBerry 20,000. Among iOS password managers, Strip Lite used 4,000 PBKDF2 rounds with a per-database salt.

In 2012 Steve explained LastPass's new user-selectable iteration count: each extra round slows brute-force guessing while costing a user only a brief pause at login, so he recommended 500 to 1,000 rounds.

Episode 360 (2012) noted that iOS raised its PBKDF2 iterations from about 2,000 to 4,000, that LastPass users were told to set iterations to 512, and that WPA derives its key with 4,096 PBKDF2 iterations over the password and SSID.

# Related

* [Argon2](argon2.md)
* [Password manager security](password-manager-security.md)
* [LastPass](../entities/lastpass.md)

# Mentioned in

* [SN 0904 - Leaving LastPass](../sources/sn-0904.md)
* [SN 0905 - 1](../sources/sn-0905.md)
* [SN 0907 - Credential Reuse](../sources/sn-0907.md)
* [SN 0911 - A Clever Regurgitator](../sources/sn-0911.md)
* [SN 0512 - Mozilla's Tracking Protection](../sources/sn-0512.md)
* [SN 0513 - Listener Feedback #215](../sources/sn-0513.md)
* [SN 0347 - iOS Password Mis-Managers](../sources/sn-0347.md)
* [SN 0358 - Listener Feedback #146](../sources/sn-0358.md)
* [SN 0360 - Listener Feedback #147](../sources/sn-0360.md)

# Citations

[1] [SN 0904 - Leaving LastPass](../sources/sn-0904.md)
[2] [SN 0905 - 1](../sources/sn-0905.md)
[3] [SN 0907 - Credential Reuse](../sources/sn-0907.md)
[4] [SN 0911 - A Clever Regurgitator](../sources/sn-0911.md)
[5] [SN 0512 - Mozilla's Tracking Protection](../sources/sn-0512.md)
[6] [SN 0513 - Listener Feedback #215](../sources/sn-0513.md)
[7] [SN 0347 - iOS Password Mis-Managers](../sources/sn-0347.md)
[8] [SN 0358 - Listener Feedback #146](../sources/sn-0358.md)
[9] [SN 0360 - Listener Feedback #147](../sources/sn-0360.md)
