---
type: Entity
title: "Carna botnet"
description: "Research botnet built on devices with default Telnet logins to produce the 2012 Internet Census."
aliases: ["Internet Census 2012"]
entity_type: software
tags: [botnet, telnet, iot, internet-scanning, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0396.md, ../sources/sn-0397.md]
---

# Carna botnet

# Summary

In March 2013 (episode 396) Steve described the anonymous 'Internet Census 2012': its author found devices with Telnet open and blank, admin:admin or root:root logins, built a worm-like botnet he called Carna on about 420,000 of them (roughly a quarter of the unprotected devices found), and used it to scan all of IPv4 repeatedly, identifying 1.2 million unique unprotected devices by MAC address, many of them printers, webcams and routers running embedded Linux. He ran only on capable devices, at low priority, self-removing, avoided industrial controls, and published anonymously with a PGP signature. Steve called the disclosure the worst news of the year because attackers now know these never-to-be-fixed appliances exist, sitting in front of private LANs.

Episode 397 (2013) added a librarian's explanation of what the Carna census's Telnet devices are: printers, managed switches, UPS management cards and print servers that ship with Telnet enabled and default passwords.

# Related

* [Default credentials](../concepts/default-credentials.md)
* [Internet-wide scanning and Censys](../syntheses/internet-wide-scanning-and-censys.md)

# Mentioned in

* [SN 0396 - The Telnet-pocalypse](../sources/sn-0396.md)
* [SN 0397 - Listener Feedback #164](../sources/sn-0397.md)

# Citations

[1] [SN 0396 - The Telnet-pocalypse](../sources/sn-0396.md)
[2] [SN 0397 - Listener Feedback #164](../sources/sn-0397.md)
