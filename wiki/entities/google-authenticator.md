---
type: Entity
title: "Google Authenticator"
description: "Google's open-source mobile app that generates time-based one-time passwords for two-factor authentication."
entity_type: software
tags: [two-factor, authentication, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0326.md, ../sources/sn-0367.md]
---

# Google Authenticator

# Summary

In November 2011 Steve explained Google Authenticator, Google's free and open-source authenticator for Android, iOS and BlackBerry (with third-party versions for Windows Phone, webOS and Symbian): it produces six-digit time-based one-time passwords from a secret generated when the app is first run, so no central server is involved, unlike VeriSign's counter-based tokens for which sites such as PayPal pay per authentication. Google also provides a PAM module for servers.

Steve used Google Authenticator in 2012 for Dropbox's new two-step verification on his iPad and his BlackBerry (whose version required manual key entry), praising it as free, open source and multi-account.

# Related

* [HOTP and TOTP](../concepts/totp-hotp.md)
* [LastPass](lastpass.md)
* [Two-factor authentication](../concepts/two-factor-authentication.md)

# Mentioned in

* [SN 0326 - Listener Feedback #130](../sources/sn-0326.md)
* [SN 0367 - What a Busy Week!](../sources/sn-0367.md)

# Citations

[1] [SN 0326 - Listener Feedback #130](../sources/sn-0326.md)
[2] [SN 0367 - What a Busy Week!](../sources/sn-0367.md)
