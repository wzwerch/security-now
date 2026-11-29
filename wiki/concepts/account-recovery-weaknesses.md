---
type: Concept
title: "Account recovery weaknesses"
description: "Fallback recovery paths that undermine strong authentication."
tags: [authentication]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0620.md, ../sources/sn-0622.md, ../sources/sn-0626.md, ../sources/sn-0364.md, ../sources/sn-0365.md, ../sources/sn-0368.md, ../sources/sn-0378.md, ../sources/sn-0397.md]
---

# Account recovery weaknesses

# Summary

MySpace recovery needed few fields, PayPal fell back to security questions, and carriers handed out SIMs after weak checks.

In 2012 Steve concluded from the Mat Honan hack that email-based password recovery is the universal weak link: Google's recovery page leaked a masked backup address, and Amazon and Apple support accepted easily found facts. He advised keeping a separate, unguessable recovery email address that is never used for daily business and not chaining all accounts to one mailbox.

A 2012 listener noted that breached customer databases contain the billing addresses and card digits that weak reset policies accept, making the password reset policy the weakest link; Steve agreed and promised a proposal for the next step.

In 2012 Steve formally proposed that sites offer an option to disable password recovery, on by default but switchable off, so users who carry a second-factor token are not undermined by "I don't have it with me" links. Listeners suggested a multi-day hold on accounts after a reset and in-person identity checks at the post office.

The November 2012 Skype hijack showed a design-level recovery flaw: Skype allowed a second account with an existing email address and then sent that account's client a reset token, which Steve compared to the chained decisions behind the Mat Honan hack.

In March 2013 (episode 397) Steve dissected Apple's iforgot.apple.com flaw: the reset flow passed everything as GET parameters, and the final new-password submission did not depend on the earlier steps, so anyone knowing a victim's email address and often-public date of birth could skip the two security questions and take over the Apple ID. Apple fixed it within a day of disclosure; Steve called it What Not to Do 101.

# Related

* [SIM swapping and port-out fraud](sim-swapping.md)
* [Two-factor authentication](two-factor-authentication.md)

# Mentioned in

* [SN 620 - Calm Before the Storm](../sources/sn-0620.md)
* [SN 622 - Hack the Vote](../sources/sn-0622.md)
* [SN 626 - Shattering Trust](../sources/sn-0626.md)
* [SN 0364 - Mat Honan's Weekend](../sources/sn-0364.md)
* [SN 0365 - Listener Feedback #149](../sources/sn-0365.md)
* [SN 0368 - Listener Feedback #150](../sources/sn-0368.md)
* [SN 0378 - Microsoft: Security, Privacy & DNT](../sources/sn-0378.md)
* [SN 0397 - Listener Feedback #164](../sources/sn-0397.md)

# Citations

[1] [SN 620 - Calm Before the Storm](../sources/sn-0620.md)
[2] [SN 622 - Hack the Vote](../sources/sn-0622.md)
[3] [SN 626 - Shattering Trust](../sources/sn-0626.md)
[4] [SN 0364 - Mat Honan's Weekend](../sources/sn-0364.md)
[5] [SN 0365 - Listener Feedback #149](../sources/sn-0365.md)
[6] [SN 0368 - Listener Feedback #150](../sources/sn-0368.md)
[7] [SN 0378 - Microsoft: Security, Privacy & DNT](../sources/sn-0378.md)
[8] [SN 0397 - Listener Feedback #164](../sources/sn-0397.md)
