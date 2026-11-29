---
type: Entity
title: "PHP"
description: "Web scripting language Steve keeps isolated on a separate GRC network."
entity_type: software
tags: [language, web]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-1082.md, ../sources/sn-1083.md, ../sources/sn-0800.md, ../sources/sn-0811.md, ../sources/sn-0812.md, ../sources/sn-0731.md, ../sources/sn-0738.md, ../sources/sn-0593.md, ../sources/sn-0594.md, ../sources/sn-0599.md, ../sources/sn-1102.md, ../sources/sn-0315.md, ../sources/sn-0344.md, ../sources/sn-0346.md]
---

# PHP

# Summary

The Everest Forms Pro bug prompted a debate about whether PHP encourages insecure code; the PHP Foundation funded a security engineer.

The episodes cover PHP framework deserialization flaws (Zend, Yii), MyBB forum bugs, and the 2021 compromise of the PHP project's Git server, which led it to move to GitHub.

Critical updates for 7.1-7.3 (SN 731) and the Nginx plus PHP-FPM remote code execution fix in 7.3.11/7.2.24 (SN 738).

Covered via PHPMailer, the PAS PHP web shell (SN 594), and its decision to bundle libsodium in 7.2 (SN 599).

PHP2Shell gave unauthenticated RCE against default PHP since 5.4 (2012); 2.6 million exposed hosts, 42% on end-of-life branches (#1102).

In August 2011 (episode 315) PHP 5.3.7 shipped a crypt() bug: salted MD5 hashing returned only the salt, ignoring the password, though Blowfish and DES modes were unaffected. Version 5.3.8 fixed it within days, and Steve advised skipping 5.3.7.

In March 2012 TWiT.tv was flagged as serving malware after its PHP-based site was compromised; Leo's sysadmin said popular PHP sites are hacked constantly because PHP will execute a script dropped into any directory. Steve argued such sites are secure only by constant vigilance, not by design, because convenience keeps winning over security.

Revisiting the TWiT.tv breach in 2012, Steve said dynamic server-side scripting such as PHP or ASP is powerful but must be deployed far more carefully than static HTML, and that the lesson for a growing site was a single point of security responsibility and separate development and production servers.

# Related

* [Wordfence](wordfence.md)
* [GitHub](github.md)
* [Zerodium](zerodium.md)
* [NGINX](nginx.md)
* [vBulletin](vbulletin.md)
* [Libsodium](libsodium.md)
* [PHPMailer](phpmailer.md)
* [PAS web shell](pas-web-shell.md)

# Mentioned in

* [SN 1082 - The Malicious Use of AI](../sources/sn-1082.md)
* [SN 1083 - Patch Tuesday à la AI](../sources/sn-1083.md)
* [SN 0800 - SolarBlizzard](../sources/sn-0800.md)
* [SN 0811 - What the FLoC?](../sources/sn-0811.md)
* [SN 0812 - GIT Me Some PHP](../sources/sn-0812.md)
* [SN 0731 - DeepFakes](../sources/sn-0731.md)
* [SN 0738 - A Foregone Conclusion](../sources/sn-0738.md)
* [SN 0593 - I'm Not a Robot!  (Really)](../sources/sn-0593.md)
* [SN 0594 - A Look Into PHP Malware](../sources/sn-0594.md)
* [SN 0599 - TLS Interception INsecurity](../sources/sn-0599.md)
* [SN 1102 - A Strategic Plug Pull](../sources/sn-1102.md)
* [SN 0315 - Off The Grid](../sources/sn-0315.md)
* [SN 0344 - Listener Feedback #139](../sources/sn-0344.md)
* [SN 0346 - Listener Feedback #140](../sources/sn-0346.md)

# Citations

[1] [SN 1082 - The Malicious Use of AI](../sources/sn-1082.md)
[2] [SN 1083 - Patch Tuesday à la AI](../sources/sn-1083.md)
[3] [SN 0800 - SolarBlizzard](../sources/sn-0800.md)
[4] [SN 0811 - What the FLoC?](../sources/sn-0811.md)
[5] [SN 0812 - GIT Me Some PHP](../sources/sn-0812.md)
[6] [SN 0731 - DeepFakes](../sources/sn-0731.md)
[7] [SN 0738 - A Foregone Conclusion](../sources/sn-0738.md)
[8] [SN 0593 - I'm Not a Robot!  (Really)](../sources/sn-0593.md)
[9] [SN 0594 - A Look Into PHP Malware](../sources/sn-0594.md)
[10] [SN 0599 - TLS Interception INsecurity](../sources/sn-0599.md)
[11] [SN 1102 - A Strategic Plug Pull](../sources/sn-1102.md)
[12] [SN 0315 - Off The Grid](../sources/sn-0315.md)
[13] [SN 0344 - Listener Feedback #139](../sources/sn-0344.md)
[14] [SN 0346 - Listener Feedback #140](../sources/sn-0346.md)
