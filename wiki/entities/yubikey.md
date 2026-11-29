---
type: Entity
title: "YubiKey"
description: "Hardware token maker; its NEO had a PIN bypass and the company showed interest in SQRL."
aliases: ["Yubico"]
entity_type: device
tags: [authentication, fido, hardware, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0991.md, ../sources/sn-0875.md, ../sources/sn-0879.md, ../sources/sn-0719.md, ../sources/sn-0674.md, ../sources/sn-0675.md, ../sources/sn-0504.md, ../sources/sn-0505.md, ../sources/sn-0478.md, ../sources/sn-0479.md, ../sources/sn-0307.md, ../sources/sn-0329.md, ../sources/sn-0342.md, ../sources/sn-0379.md, ../sources/sn-0388.md]
---

# YubiKey

# Summary

YubiKey 5 series were shown to be clonable via an ECDSA nonce side channel in Infineon's library, requiring hours of physical access, lab gear and the victim's credentials.

Yubico donated 30,000 FIDO keys to Ukraine in 2022, deployed through the Ukrainian firm Hideez to government and critical-sector staff. Steve notes YubiKeys store only about 25 credentials.

Yubico found that leftover self-test data appeared in the first random bits after power-up on FIPS series keys and replaced affected units with firmware 4.4.5.

The show recounts how Steve met Yubico at an RSA conference and its role in Google's zero phishing result with hardware keys. Google's own Titan keys raised questions for Yubico, but Steve still recommends YubiKeys.

Yubico replaced YubiKey NEO devices affected by a logic error in OpenPGP PIN validation, and its CEO discussed SQRL and U2F with Steve.

New 18-dollar FIDO U2F Security Key and Neo models; Steve explains that U2F keys store a master secret and let sites hold wrapped private keys.

In episode 307 (June 2011) Steve said Yubico founder Stina's original goal was solving online identity, with the YubiKey as one multifactor piece of it. He argued that an NSTIC-grade token must itself open an encrypted channel to the other end rather than hand secrets to a possibly compromised PC.

In December 2011 Yubico offered a holiday 10-pack of YubiKeys for $99, instead of $25 each, and Steve described the YubiKey model: buy the hardware once and get free authentication through Yubico's servers forever, supported by LastPass and others.

In February 2012 Yubico released the YubiKey Nano, a tiny key designed to live permanently in a laptop's USB slot to authenticate the device, and YubiKey version 2.2 added HMAC challenge-response with a secret that never leaves the key, supported by the open source Password Safe.

In November 2012 Yubico released the roughly 50-dollar YubiKey NEO, which Steve had learned of under NDA from founder Stina Ehrensvard: it adds NFC so phones can receive its one-time password as a URL (for example for LastPass Mobile), keeps two slots, and supports CCID smartcard functions via NXP SmartMX and Mifare Classic physical access control.

In January 2013 (episode 388) Steve, partly bound by off-the-record talks with Yubico's Stina, discussed Google's IEEE paper 'Authentication at Scale' and its experiments with modified YubiKeys and Chrome changes for seamless, software-free login. Existing YubiKeys would not work, with upgrade deals promised, and Steve said such an open, multi-vendor token standard could catch on once Google opened it beyond the pilot, pressuring other browsers to follow.

# Related

* [Side-channel attack](../concepts/side-channel-attack.md)
* [Passkeys](../concepts/passkeys.md)
* [Hideez](hideez.md)
* [FIDO Alliance](fido-alliance.md)
* [Two-factor authentication](../concepts/two-factor-authentication.md)
* [Google Titan Security Key](titan-security-key.md)
* [SQRL](sqrl.md)

# Mentioned in

* [SN 0991 - RAMBO](../sources/sn-0991.md)
* [SN 0875 - The PACMAN Attack](../sources/sn-0875.md)
* [SN 0879 - The Rolling Pwn](../sources/sn-0879.md)
* [SN 0719 - Exim Under Siege](../sources/sn-0719.md)
* [SN 674 - Attacking Bluetooth Pairing](../sources/sn-0674.md)
* [SN 675 - New WiFi Password Attack](../sources/sn-0675.md)
* [SN 0504 - Great Firewalls & Cannons](../sources/sn-0504.md)
* [SN 0505 - Listener Feedback #211](../sources/sn-0505.md)
* [SN 0478 - Poodle Bites](../sources/sn-0478.md)
* [SN 0479 - Listener Feedback #199](../sources/sn-0479.md)
* [SN 0307 - The Future of Identity](../sources/sn-0307.md)
* [SN 0329 - BrowserID](../sources/sn-0329.md)
* [SN 0342 - Listener Feedback #138](../sources/sn-0342.md)
* [SN 0379 - Listener Feedback #155](../sources/sn-0379.md)
* [SN 0388 - Memory Hard Problems](../sources/sn-0388.md)

# Citations

[1] [SN 0991 - RAMBO](../sources/sn-0991.md)
[2] [SN 0875 - The PACMAN Attack](../sources/sn-0875.md)
[3] [SN 0879 - The Rolling Pwn](../sources/sn-0879.md)
[4] [SN 0719 - Exim Under Siege](../sources/sn-0719.md)
[5] [SN 674 - Attacking Bluetooth Pairing](../sources/sn-0674.md)
[6] [SN 675 - New WiFi Password Attack](../sources/sn-0675.md)
[7] [SN 0504 - Great Firewalls & Cannons](../sources/sn-0504.md)
[8] [SN 0505 - Listener Feedback #211](../sources/sn-0505.md)
[9] [SN 0478 - Poodle Bites](../sources/sn-0478.md)
[10] [SN 0479 - Listener Feedback #199](../sources/sn-0479.md)
[11] [SN 0307 - The Future of Identity](../sources/sn-0307.md)
[12] [SN 0329 - BrowserID](../sources/sn-0329.md)
[13] [SN 0342 - Listener Feedback #138](../sources/sn-0342.md)
[14] [SN 0379 - Listener Feedback #155](../sources/sn-0379.md)
[15] [SN 0388 - Memory Hard Problems](../sources/sn-0388.md)
