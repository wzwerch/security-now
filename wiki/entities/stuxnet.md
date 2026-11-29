---
type: Entity
title: "Stuxnet"
description: "State-built worm that sabotaged Iran's uranium enrichment centrifuges, spreading via USB drives onto air-gapped systems."
entity_type: software
tags: [malware, cyberwar, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0322.md, ../sources/sn-0324.md, ../sources/sn-0355.md, ../sources/sn-0356.md, ../sources/sn-0357.md, ../sources/sn-0387.md]
---

# Stuxnet

# Summary

In October 2011 Steve compared the malware found on Creech Air Force Base drone ground control systems to Stuxnet, which was designed to ride thumb drives onto deliberately non-networked machines at Iran's nuclear enrichment facilities; unlike Stuxnet, the Creech infection appeared to be ordinary, untargeted malware whose propagation simply matched the environment.

By October 2011 the U.S. was believed to have been involved in developing Stuxnet, and Symantec and McAfee found Duqu, a variant sharing portions of its code; Steve said Stuxnet's sophistication was why it felt state-sponsored.

When Flame was found in 2012, Steve contrasted it with Stuxnet, a tightly targeted program of a few hundred kilobytes aimed at Iran's enrichment centrifuges, and with Duqu, believed derived from Stuxnet's code; Flame was a 20MB general-purpose espionage platform that CrySyS concluded came from a different team.

In June 2012 the New York Times reported that Stuxnet was part of Olympic Games, a U.S.-Israeli program begun under President Bush that President Obama accelerated; after a programming error let the worm escape Natanz in 2010, Obama ordered the attacks to continue, and a later version knocked out nearly 1,000 of Iran's 5,000 centrifuges.

Kaspersky reported in June 2012 that the first Stuxnet build of June 2009 carried "resource 207," an encrypted 351KB DLL that was an early Flame plug-in, whose functions were later folded into other modules in the March and April 2010 versions, showing Stuxnet and Flame came from teams sharing source code.

In episode 387 (2013) Steve recalled that, according to forensic tracing, the US and Israel got Stuxnet into Iran's off-network centrifuge control systems by having it jump the air gap on USB drives, the modern successor of floppy-borne 'sneakernet' viruses; in episode 380 he said SCADA's insecurity only became widely appreciated after Stuxnet.

# Related

* [Air-gap covert channel](../concepts/air-gap-covert-channel.md)
* [Flame malware](flame-malware.md)
* [SCADA](../concepts/scada.md)

# Mentioned in

* [SN 0322 - Listener Feedback #128](../sources/sn-0322.md)
* [SN 0324 - Listener Feedback #129](../sources/sn-0324.md)
* [SN 0355 - Poking Holes in TCP](../sources/sn-0355.md)
* [SN 0356 - Listener Feedback #145](../sources/sn-0356.md)
* [SN 0357 - Flame On!](../sources/sn-0357.md)
* [SN 0387 - Listener Feedback #159](../sources/sn-0387.md)

# Citations

[1] [SN 0322 - Listener Feedback #128](../sources/sn-0322.md)
[2] [SN 0324 - Listener Feedback #129](../sources/sn-0324.md)
[3] [SN 0355 - Poking Holes in TCP](../sources/sn-0355.md)
[4] [SN 0356 - Listener Feedback #145](../sources/sn-0356.md)
[5] [SN 0357 - Flame On!](../sources/sn-0357.md)
[6] [SN 0387 - Listener Feedback #159](../sources/sn-0387.md)
