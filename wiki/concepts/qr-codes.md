---
type: Concept
title: "QR codes"
description: "Two-dimensional barcodes with built-in orientation and error correction, and the security risks of scanning them."
aliases: ["QR code", "Quick Response code"]
tags: [qr-codes, mobile, phishing, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0382.md]
---

# QR codes

# Summary

Episode 382 (December 2012) explained QR codes, invented about 18 years earlier in Japan for tracking car parts: three corner targets give size and orientation, a smaller fourth target and alternating clock tracks between the big targets aid alignment, format and version bits sit beside the targets, and data runs from the lower right in snaking 2x4 tiles. Reed-Solomon error correction at the highest of four levels survives loss of a third of the code, and one of eight XOR masks is chosen to avoid confusing blobs. Steve warned that attackers paste malicious codes over legitimate ones and that a reader buffer overflow could compromise a phone, so readers should show the URL and require confirmation.

# Related

* [Symantec / Norton](../entities/symantec.md)
* [Phishing](phishing.md)

# Mentioned in

* [SN 0382 - QR Codes](../sources/sn-0382.md)

# Citations

[1] [SN 0382 - QR Codes](../sources/sn-0382.md)
