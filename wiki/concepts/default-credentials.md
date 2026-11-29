---
type: Concept
title: "Default credentials"
description: "Factory usernames and passwords left unchanged."
aliases: ["factory passwords"]
tags: [authentication, iot, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0943.md, ../sources/sn-0951.md, ../sources/sn-0952.md, ../sources/sn-0700.md, ../sources/sn-0713.md, ../sources/sn-0501.md, ../sources/sn-0508.md, ../sources/sn-0528.md, ../sources/sn-0533.md, ../sources/sn-0318.md, ../sources/sn-0396.md, ../sources/sn-0397.md]
---

# Default credentials

# Summary

Steve argues devices should generate a random password at setup; Unitronics PLCs with password 1111 were hacked.

Japan's NICT scan, Ubiquiti devices and botnet servers all show it.

Ubiquiti modems and InnGate routers exposed management with weak defaults.

Wifatch spread through default Telnet passwords, DNS Changer malware targeted routers with defaults, and Steve advises changing router logins.

A listener in episode 318 (September 2011) discovered that his ISP-supplied Broadcom-based router served its admin page to the whole Internet, still with its default password, and displayed the WiFi key in plaintext. Steve said changing the password was not enough: WAN-side access must be shut off and verified with ShieldsUP!.

Episode 396 (2013) showed the scale of the default-credentials problem: the Internet Census 2012 found over a million embedded devices, including HP LaserJets, webcams and routers, accepting Telnet logins with blank, admin or root passwords. Steve blamed manufacturers and noted ISPs don't block port 23; the author's rule of thumb was that whatever you think nobody would connect to the Internet, at least 1,000 people did.

In episode 397 (2013) a library network administrator answered Steve's question about the Telnet-exposed devices: HP printers, HP managed switches, Cisco switches, APC UPS network management cards and cheap print servers all ship with Telnet on and default or no passwords, and many organizations put them on public IPs without NAT or firewalls.

# Related

* [Secure by Design](secure-by-design.md)
* [Exposed management interfaces](exposed-management-interfaces.md)
* [IoT botnet](iot-botnet.md)
* [Ubiquiti](../entities/ubiquiti.md)
* [Linux.Wifatch](../entities/linux-wifatch.md)

# Mentioned in

* [SN 0943 - The Top 10 Cybersecurity Misconfigurations](../sources/sn-0943.md)
* [SN 0951 - Revisiting Browser Trust](../sources/sn-0951.md)
* [SN 0952 - Quantum Computing Breakthrough](../sources/sn-0952.md)
* [SN 0700 - 700 & Counting](../sources/sn-0700.md)
* [SN 0713 - Post-Coinhive Cryptojacking](../sources/sn-0713.md)
* [SN 0501 - Listener Feedback #209](../sources/sn-0501.md)
* [SN 0508 - Exploiting Keyless Entry](../sources/sn-0508.md)
* [SN 0528 - Breaches & Vigilante Worms](../sources/sn-0528.md)
* [SN 0533 - Listener Feedback #222](../sources/sn-0533.md)
* [SN 0318 - Listener Feedback #126](../sources/sn-0318.md)
* [SN 0396 - The Telnet-pocalypse](../sources/sn-0396.md)
* [SN 0397 - Listener Feedback #164](../sources/sn-0397.md)

# Citations

[1] [SN 0943 - The Top 10 Cybersecurity Misconfigurations](../sources/sn-0943.md)
[2] [SN 0951 - Revisiting Browser Trust](../sources/sn-0951.md)
[3] [SN 0952 - Quantum Computing Breakthrough](../sources/sn-0952.md)
[4] [SN 0700 - 700 & Counting](../sources/sn-0700.md)
[5] [SN 0713 - Post-Coinhive Cryptojacking](../sources/sn-0713.md)
[6] [SN 0501 - Listener Feedback #209](../sources/sn-0501.md)
[7] [SN 0508 - Exploiting Keyless Entry](../sources/sn-0508.md)
[8] [SN 0528 - Breaches & Vigilante Worms](../sources/sn-0528.md)
[9] [SN 0533 - Listener Feedback #222](../sources/sn-0533.md)
[10] [SN 0318 - Listener Feedback #126](../sources/sn-0318.md)
[11] [SN 0396 - The Telnet-pocalypse](../sources/sn-0396.md)
[12] [SN 0397 - Listener Feedback #164](../sources/sn-0397.md)
