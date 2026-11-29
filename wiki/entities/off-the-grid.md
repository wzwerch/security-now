---
type: Entity
title: "Off The Grid"
description: "GRC's paper-based Latin-square system for deriving website passwords from domain names without a computer."
entity_type: software
tags: [passwords, grc, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0313.md, ../sources/sn-0314.md, ../sources/sn-0315.md, ../sources/sn-0316.md, ../sources/sn-0318.md, ../sources/sn-0320.md, ../sources/sn-0323.md, ../sources/sn-0324.md, ../sources/sn-0325.md, ../sources/sn-0326.md, ../sources/sn-0329.md, ../sources/sn-0340.md, ../sources/sn-0365.md]
---

# Off The Grid

# Summary

Steve first described Off The Grid in episode 313 (August 2011) as his long-hinted project, fully analyzed by then. A software-generated paper grid is used with no technology at all to turn each website's domain name into its own strong password, so nothing needs to be stored or remembered and the same domain always yields the same password.

In episode 314 (August 2011) Steve said he began Off The Grid right after Password Haystacks, to provide per-website passwords without writing anything down or memorizing anything. It encrypts the domain name into a password that cannot be reversed, and he set its unveiling for the next, in-studio episode.

Steve unveiled Off The Grid in episode 315 (August 2011), recorded in the TWiT studio. A printed, randomly generated 26x26 Latin square of mixed-case letters encrypts a domain name into a 12-character password. Phase 1 traces the domain's first six characters alternately along rows and columns to reach a starting point. Phase 2 finds each character again and writes down the two characters after it, so the output depends on every input character. Starting on a different row gives alternate passwords. Each password leaks a little of the grid, but the number of possible grids is so vast (a lower bound of about 1,418 bits) that stolen passwords don't let an attacker rebuild it. GRC's JavaScript generator builds the grids, and a page for saving the grid's key and printing it was still to come.

Listener feedback in episode 316 (September 2011) raised several issues. Off The Grid turns a secret you know into a grid you have, so a copied grid exposes every password, and Steve encouraged personal variations such as a private string, a different starting row or column (52 choices) or a different output rule. For changed or compromised passwords he suggested a backup starting line noted on the grid's back. He explained dropping an earlier design that interleaved independent random output characters, and posed the puzzle of whether a password can be reversed to its domain name.

In episode 318 (September 2011) Steve explained why his grid generator used to visibly rearrange a finished square. Filling cells one after another subtly biases the result, as Thinktank members showed by counting 4x4 squares, so he randomly permutes all rows and columns at the end. He also outlined a secure design for a phone app: a random 1,536-bit key (256 base64 characters) stored encrypted under a passphrase, so any wrong passphrase yields a plausible but wrong grid.

In episode 320 Steve explained that Off The Grid's custom PRNG had passed every randomness test, but in production it will be seeded with an entropy blob from GRC over an enforced secure connection and then mixed with local entropy such as the JavaScript PRNG, mouse movements and screen size, so GRC cannot know anyone's grid. He also argued that an electronic Off The Grid app keeps the paper grid as a backup, which a plain hash-based generator would not.

In October 2011 Steve reported that Off The Grid's high-entropy PRNG was integrated, seeded with a large amount of entropy from GRC mixed with local sources, and that a visible key now reproduces the same grid each time; only printing options such as fonts, sizes and borders remained.

In late October 2011 Steve showed the Off The Grid customization interface, with options for font, size, character padding, case randomization and run length, and colors, and expected to announce completion the following week.

In November 2011 Steve reported Off The Grid was functional and essentially done, with interface improvements suggested by his newsgroup being reengineered and a few related web pages still to write.

In November 2011 Steve explained that Off The Grid does not compete with LastPass: he would use Off The Grid to generate passwords that LastPass then fills in, with the paper grid in his wallet as a fallback.

On November 30, 2011 Steve announced that Off The Grid's final printing page was done and the under-construction notice removed, available at GRC.com/offthegrid but not yet in GRC's menu while he finished the documentation.

Episode 340 (2012) suggested Off The Grid, GRC's paper Latin-square password system, as a no-technology way to leave heirs a master password that changes each year: the instructions name the year as input and how many characters to read off the grid.

In 2012 Steve recommended his Off The Grid paper-based password system to a military listener who cannot carry a phone or USB stick at work; the pages were online and findable by Google but not yet linked from GRC's menus because an edge case with repeated domain characters still needed documenting.

# Related

* [Gibson Research Corporation](grc.md)
* [Password policy (NIST 800-63B)](../concepts/password-policy.md)
* [Latin square](../concepts/latin-square.md)
* [Pseudorandom number generators](../concepts/pseudorandom-number-generator.md)
* [Password managers and TOTP storage](../concepts/password-managers.md)

# Mentioned in

* [SN 0313 - How The Internet Works: ICMP & UDP](../sources/sn-0313.md)
* [SN 0314 - Listener Feedback #124](../sources/sn-0314.md)
* [SN 0315 - Off The Grid](../sources/sn-0315.md)
* [SN 0316 - Listener Feedback #125](../sources/sn-0316.md)
* [SN 0318 - Listener Feedback #126](../sources/sn-0318.md)
* [SN 0320 - Listener Feedback #127](../sources/sn-0320.md)
* [SN 0323 - TCP Pt. 2 - Attacking TCP](../sources/sn-0323.md)
* [SN 0324 - Listener Feedback #129](../sources/sn-0324.md)
* [SN 0325 - TCP Pt. 3 - Necessary Refinements](../sources/sn-0325.md)
* [SN 0326 - Listener Feedback #130](../sources/sn-0326.md)
* [SN 0329 - BrowserID](../sources/sn-0329.md)
* [SN 0340 - Listener Feedback #137](../sources/sn-0340.md)
* [SN 0365 - Listener Feedback #149](../sources/sn-0365.md)

# Citations

[1] [SN 0313 - How The Internet Works: ICMP & UDP](../sources/sn-0313.md)
[2] [SN 0314 - Listener Feedback #124](../sources/sn-0314.md)
[3] [SN 0315 - Off The Grid](../sources/sn-0315.md)
[4] [SN 0316 - Listener Feedback #125](../sources/sn-0316.md)
[5] [SN 0318 - Listener Feedback #126](../sources/sn-0318.md)
[6] [SN 0320 - Listener Feedback #127](../sources/sn-0320.md)
[7] [SN 0323 - TCP Pt. 2 - Attacking TCP](../sources/sn-0323.md)
[8] [SN 0324 - Listener Feedback #129](../sources/sn-0324.md)
[9] [SN 0325 - TCP Pt. 3 - Necessary Refinements](../sources/sn-0325.md)
[10] [SN 0326 - Listener Feedback #130](../sources/sn-0326.md)
[11] [SN 0329 - BrowserID](../sources/sn-0329.md)
[12] [SN 0340 - Listener Feedback #137](../sources/sn-0340.md)
[13] [SN 0365 - Listener Feedback #149](../sources/sn-0365.md)
