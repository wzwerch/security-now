---
type: Concept
title: "Man-in-the-middle attack"
description: "Active interception of traffic on a network path."
tags: [security-now, tls]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0937.md, ../sources/sn-0938.md, ../sources/sn-0941.md, ../sources/sn-0700.md, ../sources/sn-0711.md, ../sources/sn-0505.md, ../sources/sn-0506.md, ../sources/sn-0509.md, ../sources/sn-0513.md, ../sources/sn-0300.md, ../sources/sn-0317.md]
---

# Man-in-the-middle attack

# Summary

Episode 937 explains why active interception is harder than eavesdropping, and episode 941's Egypt case shows plain HTTP injection delivering spyware.

Facebook's research app, antivirus scanning and Sea Turtle show legitimate and malicious forms.

Central to Samsung keyboard, AFNetworking, Logjam and plain-HTTP script injection.

In May 2011 (episode 300) the EFF documented a nationwide man-in-the-middle attack by Syria's Telecom Ministry. HTTPS connections to Facebook's real IP address were intercepted with an unsigned certificate, which triggered browser warnings that many users clicked past.

In episode 317 (September 2011) Steve explained how the fraudulent DigiNotar certificates were used. An attacker who controls the traffic path, typically an ISP or a national border, proxies a user's HTTPS connection and presents a forged certificate for the real site. That is how about 300,000 Iranian IPs could have their Google login cookies captured.

# Related

* [Predator (Cytrox)](../entities/predator-spyware.md)
* [Antivirus TLS interception](antivirus-tls-interception.md)
* [AFNetworking](../entities/afnetworking.md)

# Mentioned in

* [SN 0937 - The Man in the Middle](../sources/sn-0937.md)
* [SN 0938 - Apple Says No](../sources/sn-0938.md)
* [SN 0941 - We Told You So!](../sources/sn-0941.md)
* [SN 0700 - 700 & Counting](../sources/sn-0700.md)
* [SN 0711 - DNSpionage](../sources/sn-0711.md)
* [SN 0505 - Listener Feedback #211](../sources/sn-0505.md)
* [SN 0506 - Law Enforcement Backdoors](../sources/sn-0506.md)
* [SN 0509 - LOGJAM:  Imperfect Forward Secrecy](../sources/sn-0509.md)
* [SN 0513 - Listener Feedback #215](../sources/sn-0513.md)
* [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
* [SN 0317 - TCP Part 1 - Getting Connected](../sources/sn-0317.md)

# Citations

[1] [SN 0937 - The Man in the Middle](../sources/sn-0937.md)
[2] [SN 0938 - Apple Says No](../sources/sn-0938.md)
[3] [SN 0941 - We Told You So!](../sources/sn-0941.md)
[4] [SN 0700 - 700 & Counting](../sources/sn-0700.md)
[5] [SN 0711 - DNSpionage](../sources/sn-0711.md)
[6] [SN 0505 - Listener Feedback #211](../sources/sn-0505.md)
[7] [SN 0506 - Law Enforcement Backdoors](../sources/sn-0506.md)
[8] [SN 0509 - LOGJAM:  Imperfect Forward Secrecy](../sources/sn-0509.md)
[9] [SN 0513 - Listener Feedback #215](../sources/sn-0513.md)
[10] [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
[11] [SN 0317 - TCP Part 1 - Getting Connected](../sources/sn-0317.md)
