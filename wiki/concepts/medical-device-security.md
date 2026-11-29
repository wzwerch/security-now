---
type: Concept
title: "Medical device security"
description: "Security weaknesses in networked and wireless medical devices such as insulin pumps and pacemakers."
tags: [medical, wireless, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0317.md, ../sources/sn-0318.md, ../sources/sn-0325.md]
---

# Medical device security

# Summary

In September 2011 (episode 317) Steve noted the first CVE he had seen with a direct health threat. Medtronic Paradigm wireless insulin pumps (models 512, 522, 712 and 722) could have their insulin bolus delivery modified wirelessly by an attacker who knew the device's serial number, as Jerome Radcliffe showed at Black Hat. Medtronic called the risk extremely low.

In episode 318 (September 2011) a Type 1 diabetic father who uses a Medtronic MiniMed pump, as does his son, added detail. Warning beeps are often missed. The serial number appears to be four letters plus six digits, so it is quickly brute-forced, and the radio range is 20 to 30 feet. A malicious large bolus could be fatal before any beep.

In November 2011 a researcher known for hacking ATMs showed he could take control of Medtronic wireless insulin pumps from up to 300 feet without knowing the device's serial number, because the pumps did not encrypt their radio traffic; the attack could deliver an incorrect and potentially fatal insulin dose. Steve cited Bruce Schneier's maxim that attacks only get better.

# Related

* [Abbott pacemaker recall](../entities/abbott-pacemakers.md)

# Mentioned in

* [SN 0317 - TCP Part 1 - Getting Connected](../sources/sn-0317.md)
* [SN 0318 - Listener Feedback #126](../sources/sn-0318.md)
* [SN 0325 - TCP Pt. 3 - Necessary Refinements](../sources/sn-0325.md)

# Citations

[1] [SN 0317 - TCP Part 1 - Getting Connected](../sources/sn-0317.md)
[2] [SN 0318 - Listener Feedback #126](../sources/sn-0318.md)
[3] [SN 0325 - TCP Pt. 3 - Necessary Refinements](../sources/sn-0325.md)
