---
type: Entity
title: "NSA"
description: "US signals intelligence agency; source of leaked exploits and the HAP program."
aliases: ["National Security Agency"]
entity_type: organization
tags: [government, intelligence, security-now, surveillance]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0912.md, ../sources/sn-0705.md, ../sources/sn-0709.md, ../sources/sn-0609.md, ../sources/sn-0612.md, ../sources/sn-0613.md, ../sources/sn-0614.md, ../sources/sn-0617.md, ../sources/sn-0618.md, ../sources/sn-0626.md, ../sources/sn-0644.md, ../sources/sn-0649.md, ../sources/sn-0656.md, ../sources/sn-0503.md, ../sources/sn-0507.md, ../sources/sn-0509.md, ../sources/sn-0511.md, ../sources/sn-0529.md, ../sources/sn-0531.md, ../sources/sn-0539.md, ../sources/sn-0405.md, ../sources/sn-0406.md, ../sources/sn-0407.md, ../sources/sn-0408.md, ../sources/sn-0409.md, ../sources/sn-0410.md, ../sources/sn-0411.md, ../sources/sn-0412.md, ../sources/sn-0413.md, ../sources/sn-0414.md, ../sources/sn-0415.md, ../sources/sn-0416.md, ../sources/sn-0417.md, ../sources/sn-0418.md, ../sources/sn-0421.md, ../sources/sn-0422.md, ../sources/sn-0423.md, ../sources/sn-0425.md, ../sources/sn-0426.md, ../sources/sn-0428.md, ../sources/sn-0429.md, ../sources/sn-0433.md, ../sources/sn-0434.md, ../sources/sn-0435.md, ../sources/sn-0437.md, ../sources/sn-0438.md, ../sources/sn-0439.md, ../sources/sn-0440.md, ../sources/sn-0444.md, ../sources/sn-0445.md, ../sources/sn-0446.md, ../sources/sn-0448.md, ../sources/sn-0449.md, ../sources/sn-0474.md, ../sources/sn-0483.md, ../sources/sn-0345.md, ../sources/sn-0352.md]
---

# NSA

# Summary

Its nine-page guide of February 2023 recommends updates, segmentation, WPA3, disabling remote administration and UPnP, owning your router and weekly reboots; Steve endorsed it almost entirely.

The NSA released Ghidra publicly in 2019 and said it hoped the release would help recruit analysts.

The NSA's Equation Group tools were leaked by the Shadow Brokers. Episodes 612 and 613 debate whether it should have disclosed EternalBlue to Microsoft and discuss the PATCH Act and Vulnerabilities Equities Process.

Appears as developer of leaked tools (EternalBlue, EsteemAudit), as a Security Now listener asking to host the show internally, as publisher of GitHub projects, and as the apparent driver of Intel's High-Assurance Platform flag that disables the Management Engine.

Steve discusses new evidence that the NSA pushed the Extended Random TLS extension to exploit Dual EC; the agency also tracked bitcoin addresses and is believed to have developed EternalBlue.

Discussed for key escrow proposals, bulk phone records and the suspicion it can break common 1024-bit Diffie-Hellman groups.

Episodes 528-541 mention the NSA as the supposed source of the Dual_EC_DRBG constants and in the context of encryption policy after Snowden.

Subject of PRISM coverage.

Throughout 414-427 the NSA's disclosed programs (XKeyscore, Bullrun, SIGINT Enabling, FOXACID, contact-list harvesting) drive the show; Steve infers upstream taps plus pressure for SSL keys and weakened standards.

Dominant topic of late 2013 and early 2014: tapped Google's unencrypted inter-data-centre links (MUSCULAR) with GCHQ, ran the BULLRUN decryption effort, paid RSA to make Dual_EC_DRBG a default, abused ad cookies for tracking, and built the ANT catalogue of targeted implants. Steve separates targeted tradecraft from mass collection.

Subject of Dual EC, Optic Nerve, Huawei intrusion and certificate-authority speculation in these episodes.

Steve notes governments need no cracking since they hold trusted roots; Regin is suspected Western intelligence work; a Utah bill targeted its data center's water.

In March 2012 reports described a massive NSA computing center under construction in Utah. Steve said 256-bit AES remained safe, but reports suggested the center would target archived foreign communications encrypted years earlier with weaker methods.

In May 2012 Steve and Leo discussed James Bamford's Wired report on the NSA's $2 billion Utah center, said to sift yottabytes of communications and focus on code-breaking. Steve said it would mostly mine unencrypted data and older, weaker-encrypted archives; the only real threat to current crypto would be a secret factoring breakthrough against RSA, so he recommended 2048-bit public keys and 256-bit symmetric keys.

# Related

* [Home network segmentation](../concepts/home-network-segmentation.md)
* [Ghidra](ghidra.md)
* [EternalBlue](eternalblue.md)
* [Shadow Brokers](shadow-brokers.md)
* [Vulnerabilities Equities Process](../concepts/vulnerabilities-equities-process.md)
* [State vulnerability stockpiling](../concepts/state-vulnerability-stockpiling.md)
* [Intel CSME](intel-csme.md)
* [Dual EC DRBG and Extended Random](../concepts/dual-ec-drbg.md)
* [Logjam](../concepts/logjam-attack.md)
* [Lawful access](../concepts/lawful-access.md)
* [NIST](nist.md)
* [XKeyscore](xkeyscore.md)
* [GCHQ](gchq.md)
* [RSA Security](rsa-security.md)
* [NSA ANT catalogue](nsa-ant-catalog.md)
* [Regin](regin.md)

# Mentioned in

* [SN 0912 - The NSA @ Home](../sources/sn-0912.md)
* [SN 0705 - Spoiler](../sources/sn-0705.md)
* [SN 0709 - URL "Ping" Tracking](../sources/sn-0709.md)
* [SN 609 - The Double Pulsar](../sources/sn-0609.md)
* [SN 612 - Makes You WannaCry](../sources/sn-0612.md)
* [SN 613 - WannaCry Aftermath](../sources/sn-0613.md)
* [SN 614 - Vulnerabilities Galore!](../sources/sn-0614.md)
* [SN 617 - When Governments React](../sources/sn-0617.md)
* [SN 618 - Research: Useful & Otherwise](../sources/sn-0618.md)
* [SN 626 - Shattering Trust](../sources/sn-0626.md)
* [SN 644 - NSA Fingerprints](../sources/sn-0644.md)
* [SN 649 - Meltdown & Spectre Emerge](../sources/sn-0649.md)
* [SN 656 - TLS v1.3](../sources/sn-0656.md)
* [SN 503 - Listener Feedback #210](../sources/sn-0503.md)
* [SN 0507 - Listener Feedback #212](../sources/sn-0507.md)
* [SN 0509 - LOGJAM:  Imperfect Forward Secrecy](../sources/sn-0509.md)
* [SN 0511 - Listener Feedback #214](../sources/sn-0511.md)
* [SN 0529 - Listener Feedback #220](../sources/sn-0529.md)
* [SN 0531 - Listener Feedback #221](../sources/sn-0531.md)
* [SN 0539 - Listener Feedback #226](../sources/sn-0539.md)
* [SN 0405 - Listener Feedback #168](../sources/sn-0405.md)
* [SN 0406 - Chatting Off the Record With OTR](../sources/sn-0406.md)
* [SN 0407 - Listener Feedback #169](../sources/sn-0407.md)
* [SN 0408 - The State of Surveillance](../sources/sn-0408.md)
* [SN 0409 - Listener Feedback #170](../sources/sn-0409.md)
* [SN 0410 - Interesting & Useful Intel History](../sources/sn-0410.md)
* [SN 0411 - Listener Feedback #171](../sources/sn-0411.md)
* [SN 0412 - SSL & Perfect Forward Secrecy](../sources/sn-0412.md)
* [SN 0413 - How Much Tinfoil?](../sources/sn-0413.md)
* [SN 0414 - Inflection Points](../sources/sn-0414.md)
* [SN 0415 - Listener Feedback #172](../sources/sn-0415.md)
* [SN 0416 - Black Hat 2013, Tor & More](../sources/sn-0416.md)
* [SN 0417 - Listener Feedback #173](../sources/sn-0417.md)
* [SN 0418 - Considering PGP](../sources/sn-0418.md)
* [SN 0421 - The Perfect Accusation](../sources/sn-0421.md)
* [SN 0422 - Listener Feedback #175](../sources/sn-0422.md)
* [SN 0423 - Fingerprint Biometrics](../sources/sn-0423.md)
* [SN 0425 - SQRL Q&A #176](../sources/sn-0425.md)
* [SN 0426 - SQRL: Anti-Phishing & Revocation](../sources/sn-0426.md)
* [SN 0428 - Listener Feedback #177](../sources/sn-0428.md)
* [SN 0429 - "Monkey" Was 26th!](../sources/sn-0429.md)
* [SN 0433 - BULLRUN: Breaking SSL](../sources/sn-0433.md)
* [SN 0434 - Listener Feedback #179](../sources/sn-0434.md)
* [SN 0435 - Listener Feedback #180](../sources/sn-0435.md)
* [SN 0437 - New Year's News Catch-Up](../sources/sn-0437.md)
* [SN 0438 - NSA's ANT: What We've Learned](../sources/sn-0438.md)
* [SN 0439 - Listener Feedback #181](../sources/sn-0439.md)
* [SN 0440 - Listener Feedback #182](../sources/sn-0440.md)
* [SN 0444 - Goto: Fail](../sources/sn-0444.md)
* [SN 0445 - Listener Feedback #184](../sources/sn-0445.md)
* [SN 0446 - iOS Security](../sources/sn-0446.md)
* [SN 0448 - iOS Security Part 3](../sources/sn-0448.md)
* [SN 0449 - Listener Feedback #185](../sources/sn-0449.md)
* [SN 0474 - Listener Feedback #197](../sources/sn-0474.md)
* [SN 0483 - Let's Encrypt](../sources/sn-0483.md)
* [SN 0345 - Buffer Bloat](../sources/sn-0345.md)
* [SN 0352 - Listener Feedback #143](../sources/sn-0352.md)

# Citations

[1] [SN 0912 - The NSA @ Home](../sources/sn-0912.md)
[2] [SN 0705 - Spoiler](../sources/sn-0705.md)
[3] [SN 0709 - URL "Ping" Tracking](../sources/sn-0709.md)
[4] [SN 609 - The Double Pulsar](../sources/sn-0609.md)
[5] [SN 612 - Makes You WannaCry](../sources/sn-0612.md)
[6] [SN 613 - WannaCry Aftermath](../sources/sn-0613.md)
[7] [SN 614 - Vulnerabilities Galore!](../sources/sn-0614.md)
[8] [SN 617 - When Governments React](../sources/sn-0617.md)
[9] [SN 618 - Research: Useful & Otherwise](../sources/sn-0618.md)
[10] [SN 626 - Shattering Trust](../sources/sn-0626.md)
[11] [SN 644 - NSA Fingerprints](../sources/sn-0644.md)
[12] [SN 649 - Meltdown & Spectre Emerge](../sources/sn-0649.md)
[13] [SN 656 - TLS v1.3](../sources/sn-0656.md)
[14] [SN 503 - Listener Feedback #210](../sources/sn-0503.md)
[15] [SN 0507 - Listener Feedback #212](../sources/sn-0507.md)
[16] [SN 0509 - LOGJAM:  Imperfect Forward Secrecy](../sources/sn-0509.md)
[17] [SN 0511 - Listener Feedback #214](../sources/sn-0511.md)
[18] [SN 0529 - Listener Feedback #220](../sources/sn-0529.md)
[19] [SN 0531 - Listener Feedback #221](../sources/sn-0531.md)
[20] [SN 0539 - Listener Feedback #226](../sources/sn-0539.md)
[21] [SN 0405 - Listener Feedback #168](../sources/sn-0405.md)
[22] [SN 0406 - Chatting Off the Record With OTR](../sources/sn-0406.md)
[23] [SN 0407 - Listener Feedback #169](../sources/sn-0407.md)
[24] [SN 0408 - The State of Surveillance](../sources/sn-0408.md)
[25] [SN 0409 - Listener Feedback #170](../sources/sn-0409.md)
[26] [SN 0410 - Interesting & Useful Intel History](../sources/sn-0410.md)
[27] [SN 0411 - Listener Feedback #171](../sources/sn-0411.md)
[28] [SN 0412 - SSL & Perfect Forward Secrecy](../sources/sn-0412.md)
[29] [SN 0413 - How Much Tinfoil?](../sources/sn-0413.md)
[30] [SN 0414 - Inflection Points](../sources/sn-0414.md)
[31] [SN 0415 - Listener Feedback #172](../sources/sn-0415.md)
[32] [SN 0416 - Black Hat 2013, Tor & More](../sources/sn-0416.md)
[33] [SN 0417 - Listener Feedback #173](../sources/sn-0417.md)
[34] [SN 0418 - Considering PGP](../sources/sn-0418.md)
[35] [SN 0421 - The Perfect Accusation](../sources/sn-0421.md)
[36] [SN 0422 - Listener Feedback #175](../sources/sn-0422.md)
[37] [SN 0423 - Fingerprint Biometrics](../sources/sn-0423.md)
[38] [SN 0425 - SQRL Q&A #176](../sources/sn-0425.md)
[39] [SN 0426 - SQRL: Anti-Phishing & Revocation](../sources/sn-0426.md)
[40] [SN 0428 - Listener Feedback #177](../sources/sn-0428.md)
[41] [SN 0429 - "Monkey" Was 26th!](../sources/sn-0429.md)
[42] [SN 0433 - BULLRUN: Breaking SSL](../sources/sn-0433.md)
[43] [SN 0434 - Listener Feedback #179](../sources/sn-0434.md)
[44] [SN 0435 - Listener Feedback #180](../sources/sn-0435.md)
[45] [SN 0437 - New Year's News Catch-Up](../sources/sn-0437.md)
[46] [SN 0438 - NSA's ANT: What We've Learned](../sources/sn-0438.md)
[47] [SN 0439 - Listener Feedback #181](../sources/sn-0439.md)
[48] [SN 0440 - Listener Feedback #182](../sources/sn-0440.md)
[49] [SN 0444 - Goto: Fail](../sources/sn-0444.md)
[50] [SN 0445 - Listener Feedback #184](../sources/sn-0445.md)
[51] [SN 0446 - iOS Security](../sources/sn-0446.md)
[52] [SN 0448 - iOS Security Part 3](../sources/sn-0448.md)
[53] [SN 0449 - Listener Feedback #185](../sources/sn-0449.md)
[54] [SN 0474 - Listener Feedback #197](../sources/sn-0474.md)
[55] [SN 0483 - Let's Encrypt](../sources/sn-0483.md)
[56] [SN 0345 - Buffer Bloat](../sources/sn-0345.md)
[57] [SN 0352 - Listener Feedback #143](../sources/sn-0352.md)
