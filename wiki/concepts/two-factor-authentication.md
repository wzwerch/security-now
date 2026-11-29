---
type: Concept
title: "Two-factor authentication"
description: "Login that needs a second proof besides the password."
aliases: ["2FA", "MFA"]
tags: [authentication, security]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0906.md, ../sources/sn-0909.md, ../sources/sn-0910.md, ../sources/sn-0911.md, ../sources/sn-0416.md, ../sources/sn-0420.md, ../sources/sn-0302.md, ../sources/sn-0308.md, ../sources/sn-0363.md, ../sources/sn-0364.md, ../sources/sn-0388.md, ../sources/sn-0397.md]
---

# Two-factor authentication

# Summary

SMS is weakest (SIM swapping, Twitter's paywalling); authenticator apps and hardware keys are stronger; Google gave away Titan keys; MFA fatigue is an emerging attack on push approvals.

Twitter's RSA challenge scheme with hash-chain backup codes; Authenticator loss on iOS.

Episode 302 (May 2011) discussed both Facebook's new SMS login approvals and the limits of second factors. An attacker with a full man-in-the-middle position, such as the Banker rootkit, can relay the one-time code and device cookie to the bank and drain the account in that same session, although it cannot reuse the credentials later.

Episode 308 (July 2011) examined Blizzard's move to risk-based second-factor prompts after real-time man-in-the-middle malware defeated per-login authenticator codes. A listener with Google two-step verification was protected when his password was exposed in the Mt. Gox breach.

In August 2012 Dropbox announced optional two-factor authentication (password plus a temporary code sent to the phone) after its spam incident, and commenters asked it to use Google Authenticator, which LastPass already supported.

Honan wrote in 2012 that two-factor authentication on his Google account would likely have stopped the whole chain. Leo found Google's application-specific passwords too cumbersome and used a recovery phone number instead, while Steve noted Facebook's login approvals use a secure cookie to recognize known machines.

Episode 388 (2013) relayed Verizon's RISK team case of 'Bob', a developer at a US critical infrastructure company who FedExed his RSA token to a Shenyang consulting firm so it could log in over the company's two-factor VPN and do his job for about a fifth of his salary; the company discovered it only after starting to review VPN logs, and his performance reviews were excellent.

Episode 397 (2013) welcomed Apple joining Facebook, Google and Microsoft with two-step verification; Steve noted purists call it two-step rather than two-factor when the login and the verifying device are the same, and praised the pattern of a long printed emergency recovery key as the ultimate fallback, as Google Authenticator setups also use.

# Related

* [HOTP and TOTP](totp-hotp.md)
* [Passkeys](passkeys.md)

# Mentioned in

* [SN 0906 - The Rule of Two](../sources/sn-0906.md)
* [SN 0909 - How ESXi Fell](../sources/sn-0909.md)
* [SN 0910 - Ascon](../sources/sn-0910.md)
* [SN 0911 - A Clever Regurgitator](../sources/sn-0911.md)
* [SN 0416 - Black Hat 2013, Tor & More](../sources/sn-0416.md)
* [SN 0420 - Bitmessage](../sources/sn-0420.md)
* [SN 0302 - Listener Feedback #118](../sources/sn-0302.md)
* [SN 0308 - Listener Feedback #121](../sources/sn-0308.md)
* [SN 0363 - Ali Baba's Cave ... and Zero-Knowledge Interactive Proofs](../sources/sn-0363.md)
* [SN 0364 - Mat Honan's Weekend](../sources/sn-0364.md)
* [SN 0388 - Memory Hard Problems](../sources/sn-0388.md)
* [SN 0397 - Listener Feedback #164](../sources/sn-0397.md)

# Citations

[1] [SN 0906 - The Rule of Two](../sources/sn-0906.md)
[2] [SN 0909 - How ESXi Fell](../sources/sn-0909.md)
[3] [SN 0910 - Ascon](../sources/sn-0910.md)
[4] [SN 0911 - A Clever Regurgitator](../sources/sn-0911.md)
[5] [SN 0416 - Black Hat 2013, Tor & More](../sources/sn-0416.md)
[6] [SN 0420 - Bitmessage](../sources/sn-0420.md)
[7] [SN 0302 - Listener Feedback #118](../sources/sn-0302.md)
[8] [SN 0308 - Listener Feedback #121](../sources/sn-0308.md)
[9] [SN 0363 - Ali Baba's Cave ... and Zero-Knowledge Interactive Proofs](../sources/sn-0363.md)
[10] [SN 0364 - Mat Honan's Weekend](../sources/sn-0364.md)
[11] [SN 0388 - Memory Hard Problems](../sources/sn-0388.md)
[12] [SN 0397 - Listener Feedback #164](../sources/sn-0397.md)
