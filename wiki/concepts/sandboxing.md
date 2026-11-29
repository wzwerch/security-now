---
type: Concept
title: "Sandboxing"
description: "Isolating programs from the OS."
tags: [isolation, security]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-1022.md, ../sources/sn-1023.md, ../sources/sn-0517.md, ../sources/sn-0519.md, ../sources/sn-0520.md, ../sources/sn-0522.md, ../sources/sn-0401.md, ../sources/sn-0326.md, ../sources/sn-0327.md]
---

# Sandboxing

# Summary

Windows Sandbox is container-like, so host compromise carries into it.

Sandboxie, browser sandboxes, VM-based browsing and Qubes OS compared; Sandboxie by default allows reads, so file theft is possible.

Adobe's PDF sandbox ended PDF exploit waves; Java sandbox bypasses continue.

In November 2011 Apple postponed to March 1 its requirement that Mac App Store apps be sandboxed, with developers declaring Apple-managed "entitlements" for the system access their apps need. Steve described it as a firewall between an application and the operating system API that keeps a compromised app from reaching beyond its entitlements, while he and Leo worried about lost features and an iOS-style locked-down desktop.

In November 2011 Steve explained that Mac App Store sandboxing uses Apple's Seatbelt, available since Leopard: unlike discretionary access control lists, it is a mandatory access control that binds even root. Apps declare entitlements such as network or file access, Apple checks them for justification at review, and the app places itself in the sandbox at launch; Steve concluded it was good for security and not the burden developers claimed.

# Related

* [Windows Sandbox](../entities/windows-sandbox.md)
* [Sandboxie](../entities/sandboxie.md)
* [Qubes OS](../entities/qubes-os.md)

# Mentioned in

* [SN 1022 - Windows Sandbox](../sources/sn-1022.md)
* [SN 1023 - Preventing Windows Sandbox Abuse](../sources/sn-1023.md)
* [SN 0517 - Listener Feedback #216](../sources/sn-0517.md)
* [SN 0519 - The Win10 Privacy Tradeoff](../sources/sn-0519.md)
* [SN 0520 - The Quest for Surfing Safety](../sources/sn-0520.md)
* [SN 0522 - Listener Feedback 217](../sources/sn-0522.md)
* [SN 0401 - Listener Feedback #166](../sources/sn-0401.md)
* [SN 0326 - Listener Feedback #130](../sources/sn-0326.md)
* [SN 0327 - Internet Privacy Update](../sources/sn-0327.md)

# Citations

[1] [SN 1022 - Windows Sandbox](../sources/sn-1022.md)
[2] [SN 1023 - Preventing Windows Sandbox Abuse](../sources/sn-1023.md)
[3] [SN 0517 - Listener Feedback #216](../sources/sn-0517.md)
[4] [SN 0519 - The Win10 Privacy Tradeoff](../sources/sn-0519.md)
[5] [SN 0520 - The Quest for Surfing Safety](../sources/sn-0520.md)
[6] [SN 0522 - Listener Feedback 217](../sources/sn-0522.md)
[7] [SN 0401 - Listener Feedback #166](../sources/sn-0401.md)
[8] [SN 0326 - Listener Feedback #130](../sources/sn-0326.md)
[9] [SN 0327 - Internet Privacy Update](../sources/sn-0327.md)
