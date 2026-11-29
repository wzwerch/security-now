---
type: Entity
title: "Tor Project"
description: "Anonymity network targeted by research attacks and proposed bans."
aliases: ["Tor"]
entity_type: organization
tags: [anonymity]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0926.md, ../sources/sn-0994.md, ../sources/sn-0996.md, ../sources/sn-0778.md, ../sources/sn-0783.md, ../sources/sn-0514.md, ../sources/sn-0518.md, ../sources/sn-0532.md, ../sources/sn-0534.md, ../sources/sn-0537.md, ../sources/sn-0404.md, ../sources/sn-0409.md, ../sources/sn-0410.md, ../sources/sn-0416.md, ../sources/sn-0419.md, ../sources/sn-0420.md, ../sources/sn-0426.md, ../sources/sn-0429.md, ../sources/sn-0432.md, ../sources/sn-0441.md, ../sources/sn-0450.md, ../sources/sn-0300.md, ../sources/sn-0312.md, ../sources/sn-0340.md, ../sources/sn-0381.md, ../sources/sn-0394.md]
---

# Tor Project

# Summary

Tor is testing a client-puzzle defense that activates when an onion service is under DoS.

Merged with the Tails project in September 2024; its Firefox-based Tor Browser needed an emergency update for an exploited Firefox bug.

In September 2020 the Tor Project began a membership program for organizations to provide unrestricted funding; a researcher also publicly disclosed Tor fingerprinting weaknesses after feeling ignored.

A researcher published Tor TLS fingerprinting weaknesses in 2020; Tor responded that bridges are a known issue.

SN 514 and 518 examine research (Astoria, HORNET) on improving Tor against network-level traffic correlation.

Carnegie Mellon researchers were reportedly paid by the FBI to deanonymize hidden-service users; Tor Messenger combined Tor with OTR; France floated a Tor ban after the Paris attacks.

Usage rose after PRISM; the NSA reportedly retains encrypted and Tor traffic as suspicious.

Tor Browser's Firefox 17 ESR was exploited via Freedom Hosting; Tor use surged after the leaks and an NRL paper found users more exposed to traffic analysis.

Used by CryptoLocker's decryption service and the Chewbacca POS botnet; Safeplug appliance.

Assessed Heartbleed impact on relays and hidden services.

In May 2011 (episode 300) Steve reported that the Tor Project planned to fork Firefox and integrate Tor into it, so users would no longer need a separate client, add-on and configuration. He welcomed the simplicity but reminded listeners that exit nodes attract surveillance.

In episode 312 (August 2011) Steve noted that Tor protects traffic but cannot hide that someone is using it, because a censor can block the IP addresses of known Tor nodes. That limitation is what the Telex research set out to overcome.

Asked in 2012 how anonymous Tor and the Ipredator VPN really are, Steve said they trade one risk for another: they hide the user, but emit traffic unencrypted at a few high-value exit points that agencies could watch, and Leo added that such services may respond to government subpoenas, as HushMail did.

In December 2012 (episode 381) Australian William Weber was arrested and his seven Tor exit nodes seized after child-abuse images were traced to them; he was raising money for a defense that would set a precedent for exit node operators. Steve noted that Tor was designed by the US Naval Research Lab, called its anonymity world-class, and said exit nodes are exposed to this kind of misunderstanding and abuse.

In episode 394 (2013) Steve noted Tor had turned 10, is no longer officially an acronym for The Onion Router, is still connected to the Naval Research Lab after originating with ARPA/DARPA, is fully open source, and has EFF and Free Software Foundation support; he concluded that the effort Tor needs shows how non-anonymous the normal Internet is.

# Related

* [DDoS attack](../concepts/ddos-attack.md)
* [Tails](tails.md)
* [Onion routing](../concepts/onion-routing.md)
* [Firefox](firefox.md)
* [Carnegie Mellon University](carnegie-mellon-university.md)
* [Research ethics oversight](../concepts/research-ethics-oversight.md)
* [Freedom Hosting](freedom-hosting.md)
* [Tor hidden services](../concepts/tor-hidden-services.md)
* [Heartbleed](../concepts/heartbleed.md)

# Mentioned in

* [SN 0926 - Windows Platform Binary Table](../sources/sn-0926.md)
* [SN 0994 - Recall's Re-Rollout](../sources/sn-0994.md)
* [SN 0996 - BIMI (Up Scotty)](../sources/sn-0996.md)
* [SN 0778 - BootHole](../sources/sn-0778.md)
* [SN 0783 - IoT Isolation Strategies](../sources/sn-0783.md)
* [SN 0514 - Tor's Astoria Client](../sources/sn-0514.md)
* [SN 0518 - HORNET:  A Fix for TOR?](../sources/sn-0518.md)
* [SN 0532 - Verifying iOS App Conduct](../sources/sn-0532.md)
* [SN 0534 - Encryption:  Law Enforcement's Whipping Boy](../sources/sn-0534.md)
* [SN 0537 - A Mega News Week](../sources/sn-0537.md)
* [SN 0404 - EFF: How Facebook Monetizes](../sources/sn-0404.md)
* [SN 0409 - Listener Feedback #170](../sources/sn-0409.md)
* [SN 0410 - Interesting & Useful Intel History](../sources/sn-0410.md)
* [SN 0416 - Black Hat 2013, Tor & More](../sources/sn-0416.md)
* [SN 0419 - Listener Feedback #174](../sources/sn-0419.md)
* [SN 0420 - Bitmessage](../sources/sn-0420.md)
* [SN 0426 - SQRL: Anti-Phishing & Revocation](../sources/sn-0426.md)
* [SN 0429 - "Monkey" Was 26th!](../sources/sn-0429.md)
* [SN 0432 - Coin, CryptoLocker, Patent Trolls & More](../sources/sn-0432.md)
* [SN 0441 - Password Policies](../sources/sn-0441.md)
* [SN 0450 - How the Heartbleeds](../sources/sn-0450.md)
* [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
* [SN 0312 - Listener Feedback #123](../sources/sn-0312.md)
* [SN 0340 - Listener Feedback #137](../sources/sn-0340.md)
* [SN 0381 - Listener Feedback #156](../sources/sn-0381.md)
* [SN 0394 - Tor 2.0 with Hidden Services](../sources/sn-0394.md)

# Citations

[1] [SN 0926 - Windows Platform Binary Table](../sources/sn-0926.md)
[2] [SN 0994 - Recall's Re-Rollout](../sources/sn-0994.md)
[3] [SN 0996 - BIMI (Up Scotty)](../sources/sn-0996.md)
[4] [SN 0778 - BootHole](../sources/sn-0778.md)
[5] [SN 0783 - IoT Isolation Strategies](../sources/sn-0783.md)
[6] [SN 0514 - Tor's Astoria Client](../sources/sn-0514.md)
[7] [SN 0518 - HORNET:  A Fix for TOR?](../sources/sn-0518.md)
[8] [SN 0532 - Verifying iOS App Conduct](../sources/sn-0532.md)
[9] [SN 0534 - Encryption:  Law Enforcement's Whipping Boy](../sources/sn-0534.md)
[10] [SN 0537 - A Mega News Week](../sources/sn-0537.md)
[11] [SN 0404 - EFF: How Facebook Monetizes](../sources/sn-0404.md)
[12] [SN 0409 - Listener Feedback #170](../sources/sn-0409.md)
[13] [SN 0410 - Interesting & Useful Intel History](../sources/sn-0410.md)
[14] [SN 0416 - Black Hat 2013, Tor & More](../sources/sn-0416.md)
[15] [SN 0419 - Listener Feedback #174](../sources/sn-0419.md)
[16] [SN 0420 - Bitmessage](../sources/sn-0420.md)
[17] [SN 0426 - SQRL: Anti-Phishing & Revocation](../sources/sn-0426.md)
[18] [SN 0429 - "Monkey" Was 26th!](../sources/sn-0429.md)
[19] [SN 0432 - Coin, CryptoLocker, Patent Trolls & More](../sources/sn-0432.md)
[20] [SN 0441 - Password Policies](../sources/sn-0441.md)
[21] [SN 0450 - How the Heartbleeds](../sources/sn-0450.md)
[22] [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
[23] [SN 0312 - Listener Feedback #123](../sources/sn-0312.md)
[24] [SN 0340 - Listener Feedback #137](../sources/sn-0340.md)
[25] [SN 0381 - Listener Feedback #156](../sources/sn-0381.md)
[26] [SN 0394 - Tor 2.0 with Hidden Services](../sources/sn-0394.md)
