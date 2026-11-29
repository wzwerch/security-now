---
type: Concept
title: "Stealth ports"
description: "Not replying to probes on closed ports."
tags: [firewall]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0590.md, ../sources/sn-0313.md, ../sources/sn-0314.md, ../sources/sn-0393.md, ../sources/sn-0396.md, ../sources/sn-0397.md]
---

# Stealth ports

# Summary

Mesh routers may lack it; DMZ-to-nowhere trick (SN 590).

In episode 313 (August 2011) Steve acknowledged that he popularized stealthing. Not answering pings hides a host from scanners and script-kiddie floods, at the cost of breaking the original protocol rules. He credited the early ZoneAlarm firewall with adaptive stealth, replying to pings only from hosts the user had contacted.

In episode 314 (August 2011) a listener reminded Steve that the adaptive behavior he credited to ZoneAlarm concerned IDENT on TCP port 113, which IRC, SMTP and FTP servers probed. ZoneAlarm stealthed unsolicited 113 probes but answered servers the user was connecting to, and some routers still leave 113 open to avoid timeouts.

In episode 393 (2013) Steve explained that pointing a router's DMZ at an unused internal IP outside the DHCP range blackholes unsolicited incoming traffic, making ports, ping and UPnP probes appear stealth in ShieldsUP; this helps routers such as Apple's AirPort that cannot disable WAN ping or UPnP. He also recalled coining 'stealth' for ShieldsUP after Star Trek.

In episode 396 (2013) Steve noted ShieldsUP checks Telnet port 23 in every test, and recalled that it originally greeted users with NetBIOS exposed by name, shocking first-time visitors.

In episode 397 (2013) Steve explained why some ShieldsUP users suddenly saw ports 135-139 as 'closed': he had added reporting of any packet that comes back, including ICMP destination-unreachable, and some ISPs reject rather than silently drop traffic to the NetBIOS ports, so the noise comes from the ISP, not the user. He considered adding a 'filtered' state, noting it also warns that neighbors inside the ISP might still reach those ports.

# Related

* [NAT](network-address-translation.md)

# Mentioned in

* [SN 0590 - Listener Feedback #245](../sources/sn-0590.md)
* [SN 0313 - How The Internet Works: ICMP & UDP](../sources/sn-0313.md)
* [SN 0314 - Listener Feedback #124](../sources/sn-0314.md)
* [SN 0393 - Listener Feedback #162](../sources/sn-0393.md)
* [SN 0396 - The Telnet-pocalypse](../sources/sn-0396.md)
* [SN 0397 - Listener Feedback #164](../sources/sn-0397.md)

# Citations

[1] [SN 0590 - Listener Feedback #245](../sources/sn-0590.md)
[2] [SN 0313 - How The Internet Works: ICMP & UDP](../sources/sn-0313.md)
[3] [SN 0314 - Listener Feedback #124](../sources/sn-0314.md)
[4] [SN 0393 - Listener Feedback #162](../sources/sn-0393.md)
[5] [SN 0396 - The Telnet-pocalypse](../sources/sn-0396.md)
[6] [SN 0397 - Listener Feedback #164](../sources/sn-0397.md)
