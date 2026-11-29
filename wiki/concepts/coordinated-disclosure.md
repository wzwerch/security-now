---
type: Concept
title: "Coordinated disclosure"
description: "Practice of privately reporting vulnerabilities before publication."
aliases: ["responsible disclosure"]
tags: [disclosure, security]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-1082.md, ../sources/sn-1085.md, ../sources/sn-1086.md, ../sources/sn-0936.md, ../sources/sn-0942.md, ../sources/sn-0964.md, ../sources/sn-0965.md, ../sources/sn-0966.md, ../sources/sn-0969.md, ../sources/sn-0970.md, ../sources/sn-0993.md, ../sources/sn-0994.md, ../sources/sn-0865.md, ../sources/sn-0648.md, ../sources/sn-0654.md, ../sources/sn-0655.md, ../sources/sn-0656.md, ../sources/sn-0490.md, ../sources/sn-0492.md, ../sources/sn-0495.md, ../sources/sn-1102.md, ../sources/sn-0360.md]
---

# Coordinated disclosure

# Summary

Calif's four-to-six-day embargo on the HTTP/2 Bomb and AI-found zero-days dumped on GitHub led Steve to argue responsible disclosure is eroding.

Episode 942's Exim case shows a 15-month wait ending in a zero-day advisory; BitForge and TSSHOCK used 90 days (ep. 936).

Cases: a listener reporting an old nginx banner (CERT declined; HackerOne owner explained banner backports and PoC rules) and the D-Link NAS backdoor published at once, followed by attacks. Steve urges quiet reporting or silence for unpatchable gear.

The CUPS case exposed friction between a researcher and volunteer maintainers, with early proof-of-concept release triggering mass scans.

Wyze's three-year silence in 865 illustrates the trap researchers face.

Debate sparked by CTS Labs' 24-hour notice and Dropbox's policy.

Google Project Zero's 90-day rule collided with Microsoft's monthly cycle; in February 2015 it added a 14-day grace period.

PHP2Shell's two-month embargo collapsed two days early through a CVE leak, an accidental video and Chainguard; OpenAI proposed a five-stage coordination framework (#1102).

In 2012 (episode 360) a listener described how viaForensics found that PayPal's mobile app did not validate certificates and PayPal ignored it until shown a video. Steve advised individuals to hand findings to a reputable security firm, while Leo cited Adrian Lamo and Randal Schwartz as examples of how direct reporting can lead to prosecution.

# Related

* [Calif](../entities/calif.md)
* [HTTP/2 Bomb](../entities/http2-bomb.md)
* [Zero Day Initiative](../entities/zdi.md)
* [Exim](../entities/exim.md)
* [D-Link](../entities/d-link.md)
* [CISA](../entities/cisa.md)
* [CUPS](../entities/cups.md)
* [Wyze](../entities/wyze.md)
* [Bitdefender](../entities/bitdefender.md)
* [CTS Labs](../entities/cts-labs.md)
* [Dropbox](../entities/dropbox.md)
* [Google Project Zero](../entities/google-project-zero.md)

# Mentioned in

* [SN 1082 - The Malicious Use of AI](../sources/sn-1082.md)
* [SN 1085 - A SOTA State-Sponsored Campaign](../sources/sn-1085.md)
* [SN 1086 - The Apex Agentic Adversary](../sources/sn-1086.md)
* [SN 0936 - When Heuristics Backfire](../sources/sn-0936.md)
* [SN 0942 - Encrypting Client Hello](../sources/sn-0942.md)
* [SN 0964 - PQ3](../sources/sn-0964.md)
* [SN 0965 - Passkeys vs 2FA](../sources/sn-0965.md)
* [SN 0966 - Morris the Second](../sources/sn-0966.md)
* [SN 0969 - Minimum Viable Secure Product](../sources/sn-0969.md)
* [SN 0970 - GhostRace](../sources/sn-0970.md)
* [SN 0993 - Kaspersky Exits the U.S.](../sources/sn-0993.md)
* [SN 0994 - Recall's Re-Rollout](../sources/sn-0994.md)
* [SN 0865 - Port Knocking](../sources/sn-0865.md)
* [SN 648 - Post Spectre?](../sources/sn-0648.md)
* [SN 654 - AMD Chipset Disaster](../sources/sn-0654.md)
* [SN 655 - Pwn2Own 2018](../sources/sn-0655.md)
* [SN 656 - TLS v1.3](../sources/sn-0656.md)
* [SN 0490 - The Enigma Machine](../sources/sn-0490.md)
* [SN 0492 - Listener Feedback #205](../sources/sn-0492.md)
* [SN 0495 - HTTP/2](../sources/sn-0495.md)
* [SN 1102 - A Strategic Plug Pull](../sources/sn-1102.md)
* [SN 0360 - Listener Feedback #147](../sources/sn-0360.md)

# Citations

[1] [SN 1082 - The Malicious Use of AI](../sources/sn-1082.md)
[2] [SN 1085 - A SOTA State-Sponsored Campaign](../sources/sn-1085.md)
[3] [SN 1086 - The Apex Agentic Adversary](../sources/sn-1086.md)
[4] [SN 0936 - When Heuristics Backfire](../sources/sn-0936.md)
[5] [SN 0942 - Encrypting Client Hello](../sources/sn-0942.md)
[6] [SN 0964 - PQ3](../sources/sn-0964.md)
[7] [SN 0965 - Passkeys vs 2FA](../sources/sn-0965.md)
[8] [SN 0966 - Morris the Second](../sources/sn-0966.md)
[9] [SN 0969 - Minimum Viable Secure Product](../sources/sn-0969.md)
[10] [SN 0970 - GhostRace](../sources/sn-0970.md)
[11] [SN 0993 - Kaspersky Exits the U.S.](../sources/sn-0993.md)
[12] [SN 0994 - Recall's Re-Rollout](../sources/sn-0994.md)
[13] [SN 0865 - Port Knocking](../sources/sn-0865.md)
[14] [SN 648 - Post Spectre?](../sources/sn-0648.md)
[15] [SN 654 - AMD Chipset Disaster](../sources/sn-0654.md)
[16] [SN 655 - Pwn2Own 2018](../sources/sn-0655.md)
[17] [SN 656 - TLS v1.3](../sources/sn-0656.md)
[18] [SN 0490 - The Enigma Machine](../sources/sn-0490.md)
[19] [SN 0492 - Listener Feedback #205](../sources/sn-0492.md)
[20] [SN 0495 - HTTP/2](../sources/sn-0495.md)
[21] [SN 1102 - A Strategic Plug Pull](../sources/sn-1102.md)
[22] [SN 0360 - Listener Feedback #147](../sources/sn-0360.md)
