---
type: Concept
title: "Password policy (NIST 800-63B)"
description: "Modern guidance: long passwords, no forced rotation, no complexity rules, blocklists."
aliases: ["Password Haystacks", "NIST SP 800-63B", "password requirements"]
tags: [nist, passwords]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-1048.md, ../sources/sn-1049.md, ../sources/sn-1050.md, ../sources/sn-1066.md, ../sources/sn-0935.md, ../sources/sn-0962.md, ../sources/sn-0963.md, ../sources/sn-0964.md, ../sources/sn-0969.md, ../sources/sn-0768.md, ../sources/sn-0770.md, ../sources/sn-0612.md, ../sources/sn-0440.md, ../sources/sn-0441.md, ../sources/sn-0303.md, ../sources/sn-0304.md, ../sources/sn-0313.md, ../sources/sn-0316.md, ../sources/sn-0319.md, ../sources/sn-0320.md, ../sources/sn-0322.md, ../sources/sn-0324.md, ../sources/sn-0331.md, ../sources/sn-0360.md, ../sources/sn-0371.md]
---

# Password policy (NIST 800-63B)

# Summary

NIST finally adopted length-first guidance 13 years after Steve's Password Haystacks; minimum 15 characters when passwords are the sole factor.

15 chars minimum, no forced rotation, accept long Unicode; LLM-generated passwords are weak.

Episode 935 criticizes JPMorgan Chase rules that shrink the search space.

Legacy mainframe and bcrypt limits cause caps; Steve favours client-side hashing, MVSP rules (no character limits, at least 64 characters) and mapping hashes to restricted alphabets.

Firefox 77 warns about maxlength truncation; Steve argues sites should hash any length and that caps leak information to guessers.

NIST's May 2017 guidance removed forced rotation and composition rules and required screening against known-bad passwords.

Dashlane's top-100 retailer survey: short minimums, no lockouts, rare strength meters, only Apple perfect.

Steve introduced Password Haystacks in episode 303 (June 2011). Once a password is in no common-password list or dictionary, an attacker can only brute-force it and learns nothing from a wrong guess, so strength comes from the size of the search space rather than entropy. Using all four character classes forces a 95-character alphabet, and every extra character, even padding such as dots, multiplies the search by 95. The GRC.com/haystack calculator shows the search-space size and crack times for online, offline and massive-array attacks. Steve recommends inventing a private padding scheme while still using a different password for each site.

The Password Haystacks idea dates from episode 303 (June 2011), when Steve argued that length and the use of all four character classes, not entropy, determine resistance to brute force, and launched GRC's Haystack calculator.

In episode 304 (June 2011) Steve answered critics. He agreed that a long, truly random password is the gold standard because no attack strategy exists against it, and that any padding pattern could in principle be targeted. His advice was still to pad a password that is already good, never to rely on obvious padding. He stressed that the calculator is not a strength meter, that leetspeak substitutions are in attackers' dictionaries, and that full 8-bit or Unicode characters fail because of input and website limits.

In episode 313 (August 2011) Steve used xkcd's "correct horse battery staple" to restate the Haystacks principle. An attacker gets only match or no match and doesn't know your scheme, so the Haystacks calculator rates the four lowercase words far higher than the cartoon's 44 bits, and inserting a private separator between the words makes them much stronger still. He warned that many sites reject 25-character passwords, which forces a richer character set.

In episode 316 (September 2011) a Dutch listener described a corporate policy forcing new eight-character passwords every eight weeks, which led everyone to append incrementing numbers. Steve agreed forced rotation has no benefit, since stolen passwords are used immediately, not weeks later. He said it just makes IT disliked, and recommended teaching users to choose one long password of 12 to 16 characters.

KABC-TV's Ric Romero aired a segment on Password Haystacks in September 2011 (episode 319), prompted by a Time magazine mention. It showed that "D0g" padded with dots beats a complex short password, that common passwords sit in attacker dictionaries, and that 12 characters with all four character classes is optimum.

Episode 320 answered whether the Password Haystacks page should use HTTPS: it never transmits anything because all calculation is done by local JavaScript, but HTTPS still matters so the script cannot be altered in transit to leak passwords. Leo described using it on the radio, and NPR planned a story on it.

In 2011 Steve again dismissed mandatory password changes, such as a six-month rotation tied to HIPAA compliance, saying it only helps if attackers waited six months before using a stolen password, when in reality they try them immediately. He also noted Apple's iCloud rule against three identical characters in a row, and that sites restricting the character set make brute-force cracking easier.

In October 2011 a listener noted that Apple's iCloud password rules forbid the same character three times in a row, which blocks Steve's string-of-dots padding example; Steve suggested padding with alternating characters or a repeating pattern instead.

In October 2011 listeners pushed back on Steve's dismissal of forced password changes. A bank security architect argued that shared passwords for security equipment should be rotated to reset the list of people who know them, which Steve accepted, and another listener cited the PCI Data Security Standard's 90-day rule; Steve still saw little value in forcing individuals with strong, private passwords to change them.

In December 2011 Consumer Reports presented "growing the haystack," developed by Steve Gibson, as one of three techniques for strong, memorable passwords; Steve said it had produced far more value than the time he spent on it.

Answering a developer in episode 360 (2012), Steve recommended a live JavaScript strength meter like Password Haystacks rather than rigid rules, stating any requirements before the user submits, and never revealing whether the username or password was the wrong part, since that lets each be probed separately. Maximum-length limits suggest plaintext storage.

In 2012 a listener argued for periodic password changes because passwords leak through on-screen display, shoulder surfing and silent account hijacking; Steve remained doubtful for strong passwords but allowed that password managers make changes cheap. Leo noted Dropbox's forced reset did not invalidate existing device tokens.

# Related

* [NIST](../entities/nist.md)
* [Passkeys](passkeys.md)
* [Password manager security](password-manager-security.md)
* [Minimum Viable Secure Product (MVSP)](../entities/mvsp.md)
* [Password managers and TOTP storage](password-managers.md)
* [Dashlane](../entities/dashlane.md)

# Mentioned in

* [SN 1048 - Mic-E-Mouse](../sources/sn-1048.md)
* [SN 1049 - DNS Cache Poisoning Returns](../sources/sn-1049.md)
* [SN 1050 - Here Come the AI Browsers](../sources/sn-1050.md)
* [SN 1066 - Password Leakage](../sources/sn-1066.md)
* [SN 0935 - "Topics" Arrives](../sources/sn-0935.md)
* [SN 0962 - The Internet Dodged a Bullet](../sources/sn-0962.md)
* [SN 0963 - Web portal?  Yes, please!](../sources/sn-0963.md)
* [SN 0964 - PQ3](../sources/sn-0964.md)
* [SN 0969 - Minimum Viable Secure Product](../sources/sn-0969.md)
* [SN 0768 - Contact Tracing Apps R.I.P.](../sources/sn-0768.md)
* [SN 0770 - Zoom's E2EE Debacle](../sources/sn-0770.md)
* [SN 612 - Makes You WannaCry](../sources/sn-0612.md)
* [SN 0440 - Listener Feedback #182](../sources/sn-0440.md)
* [SN 0441 - Password Policies](../sources/sn-0441.md)
* [SN 0303 - Password Haystacks](../sources/sn-0303.md)
* [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
* [SN 0313 - How The Internet Works: ICMP & UDP](../sources/sn-0313.md)
* [SN 0316 - Listener Feedback #125](../sources/sn-0316.md)
* [SN 0319 - CA Trust - Time to Change It?](../sources/sn-0319.md)
* [SN 0320 - Listener Feedback #127](../sources/sn-0320.md)
* [SN 0322 - Listener Feedback #128](../sources/sn-0322.md)
* [SN 0324 - Listener Feedback #129](../sources/sn-0324.md)
* [SN 0331 - Mega Security News Update](../sources/sn-0331.md)
* [SN 0360 - Listener Feedback #147](../sources/sn-0360.md)
* [SN 0371 - Listener Feedback #151](../sources/sn-0371.md)

# Citations

[1] [SN 1048 - Mic-E-Mouse](../sources/sn-1048.md)
[2] [SN 1049 - DNS Cache Poisoning Returns](../sources/sn-1049.md)
[3] [SN 1050 - Here Come the AI Browsers](../sources/sn-1050.md)
[4] [SN 1066 - Password Leakage](../sources/sn-1066.md)
[5] [SN 0935 - "Topics" Arrives](../sources/sn-0935.md)
[6] [SN 0962 - The Internet Dodged a Bullet](../sources/sn-0962.md)
[7] [SN 0963 - Web portal?  Yes, please!](../sources/sn-0963.md)
[8] [SN 0964 - PQ3](../sources/sn-0964.md)
[9] [SN 0969 - Minimum Viable Secure Product](../sources/sn-0969.md)
[10] [SN 0768 - Contact Tracing Apps R.I.P.](../sources/sn-0768.md)
[11] [SN 0770 - Zoom's E2EE Debacle](../sources/sn-0770.md)
[12] [SN 612 - Makes You WannaCry](../sources/sn-0612.md)
[13] [SN 0440 - Listener Feedback #182](../sources/sn-0440.md)
[14] [SN 0441 - Password Policies](../sources/sn-0441.md)
[15] [SN 0303 - Password Haystacks](../sources/sn-0303.md)
[16] [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
[17] [SN 0313 - How The Internet Works: ICMP & UDP](../sources/sn-0313.md)
[18] [SN 0316 - Listener Feedback #125](../sources/sn-0316.md)
[19] [SN 0319 - CA Trust - Time to Change It?](../sources/sn-0319.md)
[20] [SN 0320 - Listener Feedback #127](../sources/sn-0320.md)
[21] [SN 0322 - Listener Feedback #128](../sources/sn-0322.md)
[22] [SN 0324 - Listener Feedback #129](../sources/sn-0324.md)
[23] [SN 0331 - Mega Security News Update](../sources/sn-0331.md)
[24] [SN 0360 - Listener Feedback #147](../sources/sn-0360.md)
[25] [SN 0371 - Listener Feedback #151](../sources/sn-0371.md)
