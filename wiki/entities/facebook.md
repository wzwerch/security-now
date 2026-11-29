---
type: Entity
title: "Facebook"
description: "Social network breached through View As and a video uploader flaw in 2018."
aliases: ["Meta"]
entity_type: organization
tags: [breach, privacy, social-network]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0673.md, ../sources/sn-0676.md, ../sources/sn-0683.md, ../sources/sn-0685.md, ../sources/sn-0694.md, ../sources/sn-0698.md, ../sources/sn-0699.md, ../sources/sn-0404.md, ../sources/sn-0411.md, ../sources/sn-0444.md, ../sources/sn-0448.md, ../sources/sn-0300.md, ../sources/sn-0302.md, ../sources/sn-0379.md, ../sources/sn-0380.md, ../sources/sn-0386.md]
---

# Facebook

# Summary

Open-sourced the Fizz TLS 1.3 library, then in September 2018 disclosed a token theft affecting about 30 million users, with Login with Facebook amplifying the blast radius; also participates in the Data Transfer Project.

In December 2018 Facebook disclosed a 12-day photo API bug potentially exposing photos of 6.8 million users to apps; Steve praised its internal discovery. SN 698 pointed to the ad preferences page.

Uses data brokers for ad targeting and was reported using 1024-bit RSA keys.

Bought WhatsApp and Oculus in early 2014.

Episode 300 (May 2011) covered two Facebook problems. Syria intercepted HTTPS traffic to Facebook, which then had 9.6 million users on HTTPS. Symantec also found that Facebook apps had leaked permanent access tokens to third parties through the Referer header since 2007. Steve and Leo urged everyone to change their Facebook password, and Facebook said it was moving apps to OAuth 2.0 by September 2011.

In May 2011 (episode 302) Facebook added optional phone-based two-factor login approvals. Logging in from an unrecognized device triggers an SMS code, after which a permanent cookie marks the device as trusted. Steve called it a user-friendly step forward that also warns you when someone tries to log in.

In November 2012 Facebook announced it would turn on HTTPS by default for all users, starting in North America, after previously making it opt-in following Firesheep's demonstration of session hijacking on open WiFi; users can still turn it off.

In November 2012 (episode 380) Facebook began rolling out HTTPS by default, first in the US and then worldwide; Steve recommended a five-minute Kaspersky Threatpost video on locking down Facebook settings such as login approvals and text verification.

In episode 386 (2013) Steve explained that Facebook deliberately serves its Like widgets from facebook.com, the same domain as its login cookies, so it learns every site a member visits; and because the widgets are usually fetched over HTTP, they leak the session cookie on open Wi-Fi even for users who set Facebook to HTTPS.

# Related

* [OAuth single sign-on](../concepts/oauth-single-sign-on.md)
* [Data Transfer Project](data-transfer-project.md)
* [Google+](google-plus.md)
* [Data brokers and DROP](../concepts/data-brokers.md)
* [WhatsApp](whatsapp.md)

# Mentioned in

* [SN 673 - The Data Transfer Project](../sources/sn-0673.md)
* [SN 676 - The Mega FaxSploit](../sources/sn-0676.md)
* [SN 683 - The Facebook Breach](../sources/sn-0683.md)
* [SN 685 - Good Samaritans?](../sources/sn-0685.md)
* [SN 694 - The SQLite RCE Flaw](../sources/sn-0694.md)
* [SN 698 - Which Mobile VPN Client?](../sources/sn-0698.md)
* [SN 699 - Browser Extension Security](../sources/sn-0699.md)
* [SN 0404 - EFF: How Facebook Monetizes](../sources/sn-0404.md)
* [SN 0411 - Listener Feedback #171](../sources/sn-0411.md)
* [SN 0444 - Goto: Fail](../sources/sn-0444.md)
* [SN 0448 - iOS Security Part 3](../sources/sn-0448.md)
* [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
* [SN 0302 - Listener Feedback #118](../sources/sn-0302.md)
* [SN 0379 - Listener Feedback #155](../sources/sn-0379.md)
* [SN 0380 - DTLS - Datagram Transport Layer Security](../sources/sn-0380.md)
* [SN 0386 - Disconnect WidgetJacking](../sources/sn-0386.md)

# Citations

[1] [SN 673 - The Data Transfer Project](../sources/sn-0673.md)
[2] [SN 676 - The Mega FaxSploit](../sources/sn-0676.md)
[3] [SN 683 - The Facebook Breach](../sources/sn-0683.md)
[4] [SN 685 - Good Samaritans?](../sources/sn-0685.md)
[5] [SN 694 - The SQLite RCE Flaw](../sources/sn-0694.md)
[6] [SN 698 - Which Mobile VPN Client?](../sources/sn-0698.md)
[7] [SN 699 - Browser Extension Security](../sources/sn-0699.md)
[8] [SN 0404 - EFF: How Facebook Monetizes](../sources/sn-0404.md)
[9] [SN 0411 - Listener Feedback #171](../sources/sn-0411.md)
[10] [SN 0444 - Goto: Fail](../sources/sn-0444.md)
[11] [SN 0448 - iOS Security Part 3](../sources/sn-0448.md)
[12] [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
[13] [SN 0302 - Listener Feedback #118](../sources/sn-0302.md)
[14] [SN 0379 - Listener Feedback #155](../sources/sn-0379.md)
[15] [SN 0380 - DTLS - Datagram Transport Layer Security](../sources/sn-0380.md)
[16] [SN 0386 - Disconnect WidgetJacking](../sources/sn-0386.md)
