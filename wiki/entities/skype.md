---
type: Entity
title: "Skype"
description: "VoIP and chat service."
entity_type: service
tags: [microsoft, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0404.md, ../sources/sn-0405.md, ../sources/sn-0410.md, ../sources/sn-0413.md, ../sources/sn-0300.md, ../sources/sn-0308.md, ../sources/sn-0328.md, ../sources/sn-0378.md, ../sources/sn-0380.md, ../sources/sn-0399.md]
---

# Skype

# Summary

Microsoft's servers fetched links sent in chats; Project Chess and joining PRISM in 2011 were reported.

In May 2011 (episode 300) Pure Hacking's Gordon Maddern disclosed that a crafted message could execute code in Skype for Mac, a wormable flaw that Skype had sat on for a month. It was fixed in 5.1.0.922, but Steve found that the update check did not offer it.

In July 2011 (episode 308), shortly after buying Skype for 8.5 billion dollars, Microsoft obtained patent application 20110153809, "Legal Intercept". It modifies VoIP call-setup data so the session routes through a recording agent that silently records it. Steve read it as by-design man-in-the-middle capability for Skype's point-to-point encryption ahead of possible eavesdropping mandates. Leo noted it might be defensive, and that Facebook's new video calling was repackaged Skype.

In 2011 Steve explained that Skype carries audio over UDP in small packets and fills in for lost ones, rather than using TCP, whose retransmissions would stall a real-time conversation.

In November 2012 a Skype design flaw, posted on a Russian forum two months earlier, let anyone register a new account using a victim's email address and then receive a password reset token in their own logged-in client, hijacking the victim's account. Microsoft took password recovery offline, fixed it and notified possibly affected users.

In episode 380 Steve noted that Skype's encryption uses no standard protocol, which makes it hard to extend or proxy, and speculated that Microsoft, now Skype's owner, added DTLS to Windows 7 for that reason.

Episode 399 (2013) noted Skype becoming a malware vector: messages enticing users to click installed the Jorik bitcoin-mining trojan found by Kaspersky; Leo observed Microsoft wants Skype running in the background all the time.

# Mentioned in

* [SN 0404 - EFF: How Facebook Monetizes](../sources/sn-0404.md)
* [SN 0405 - Listener Feedback #168](../sources/sn-0405.md)
* [SN 0410 - Interesting & Useful Intel History](../sources/sn-0410.md)
* [SN 0413 - How Much Tinfoil?](../sources/sn-0413.md)
* [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
* [SN 0308 - Listener Feedback #121](../sources/sn-0308.md)
* [SN 0328 - Listener Feedback #131](../sources/sn-0328.md)
* [SN 0378 - Microsoft: Security, Privacy & DNT](../sources/sn-0378.md)
* [SN 0380 - DTLS - Datagram Transport Layer Security](../sources/sn-0380.md)
* [SN 0399 - Listener Feedback #165](../sources/sn-0399.md)

# Citations

[1] [SN 0404 - EFF: How Facebook Monetizes](../sources/sn-0404.md)
[2] [SN 0405 - Listener Feedback #168](../sources/sn-0405.md)
[3] [SN 0410 - Interesting & Useful Intel History](../sources/sn-0410.md)
[4] [SN 0413 - How Much Tinfoil?](../sources/sn-0413.md)
[5] [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
[6] [SN 0308 - Listener Feedback #121](../sources/sn-0308.md)
[7] [SN 0328 - Listener Feedback #131](../sources/sn-0328.md)
[8] [SN 0378 - Microsoft: Security, Privacy & DNT](../sources/sn-0378.md)
[9] [SN 0380 - DTLS - Datagram Transport Layer Security](../sources/sn-0380.md)
[10] [SN 0399 - Listener Feedback #165](../sources/sn-0399.md)
