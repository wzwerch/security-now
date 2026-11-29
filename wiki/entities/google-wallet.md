---
type: Entity
title: "Google Wallet"
description: "Google's NFC mobile payment wallet, whose locally hashed four-digit PIN proved brute-forceable on rooted phones in 2012."
entity_type: service
tags: [mobile-payments, android, google, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0340.md]
---

# Google Wallet

# Summary

In February 2012 it emerged that Google Wallet stored an SHA-256 hash of the user's four-digit PIN on the phone, so on rooted Android phones malware could recover the PIN instantly from a table of all 10,000 hashes. Google disabled the wallet's NFC payments pending a fix; Steve said the design cannot be secure with a four-digit PIN and advised not storing sensitive data on rooted phones.

# Related

* [Google](google.md)
* [Android](android.md)

# Mentioned in

* [SN 0340 - Listener Feedback #137](../sources/sn-0340.md)

# Citations

[1] [SN 0340 - Listener Feedback #137](../sources/sn-0340.md)
