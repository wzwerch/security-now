---
type: Concept
title: "WPA2 dictionary attack"
description: "Passphrase guessing."
tags: [security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0448.md, ../sources/sn-0338.md, ../sources/sn-0340.md]
---

# WPA2 dictionary attack

# Summary

A paper claiming WPA2 cracked was a dictionary attack; strong random passphrases are safe.

In February 2012 Steve rebutted forum claims that WPA and WPA2 are cracked: the only weakness, in TKIP, allowed decrypting very short packets, and WPA2 with AES can only be attacked by brute-forcing a captured handshake against the passphrase, so a long passphrase keeps it secure as long as WPS is disabled.

Episode 340 (2012) described Moxie Marlinspike's CloudCracker, which let anyone upload a captured WPA network handshake and have it attacked with a 300-million-word dictionary in the cloud for a small fee.

# Mentioned in

* [SN 0448 - iOS Security Part 3](../sources/sn-0448.md)
* [SN 0338 - Listener Feedback #136](../sources/sn-0338.md)
* [SN 0340 - Listener Feedback #137](../sources/sn-0340.md)

# Citations

[1] [SN 0448 - iOS Security Part 3](../sources/sn-0448.md)
[2] [SN 0338 - Listener Feedback #136](../sources/sn-0338.md)
[3] [SN 0340 - Listener Feedback #137](../sources/sn-0340.md)
