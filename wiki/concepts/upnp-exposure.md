---
type: Concept
title: "UPnP exposure and CallStranger"
description: "Unauthenticated router UPnP reachable from outside enables proxies, botnets and inbound port mapping."
aliases: ["CallStranger", "Universal Plug and Play on the WAN"]
tags: [iot, router]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0770.md, ../sources/sn-0600.md, ../sources/sn-0608.md, ../sources/sn-0689.md, ../sources/sn-0692.md, ../sources/sn-0696.md, ../sources/sn-0697.md, ../sources/sn-0445.md, ../sources/sn-0315.md, ../sources/sn-0316.md, ../sources/sn-0332.md, ../sources/sn-0385.md, ../sources/sn-0386.md, ../sources/sn-0387.md, ../sources/sn-0389.md, ../sources/sn-0390.md, ../sources/sn-0391.md, ../sources/sn-0392.md, ../sources/sn-0393.md, ../sources/sn-0395.md, ../sources/sn-0397.md, ../sources/sn-0398.md, ../sources/sn-0399.md]
---

# UPnP exposure and CallStranger

# Summary

UPnP implementations derived from Intel sample code have repeatedly been vulnerable; CallStranger lets devices be abused to send traffic to chosen targets, enabling reflection and exfiltration. Steve's long-standing advice is to disable UPnP and test with ShieldsUP.

DefenseCode's 2017 paper detailed the 2013 router flaw; ShieldsUP had found 51,854 exposed routers.

UPnP Hunter, EternalSilence and CastHack all abused UPnP; Steve urges disabling it, rebooting the router and testing with GRC tools.

Xbox owners can isolate consoles behind a second NAT router.

In August 2011 (episode 315) Steve called Daniel Garcia's finding the highest-priority alert in a long time. Edimax, Linksys, Sitecom and Thomson (SpeedTouch) routers answered UPnP requests on their WAN interface, so anyone on the Internet could reconfigure them and map ports into the LAN, and Garcia's freely downloadable scanner quickly found 125,000 of them. Steve's advice: disable UPnP, or at least its WAN side, turn off remote administration, and forward the few ports an Xbox needs by hand.

Follow-up in episode 316 (September 2011): the WAN-side UPnP flaw lives in vendor firmware, so DD-WRT-flashed routers are not affected. Some listeners said ISPs want it for administration, and Steve said to enable it only temporarily. Because UPnP runs over UDP, a spoofed source address could accomplish any single-packet action, unlike IP-restricted TCP administration.

In December 2011 Steve warned that many Windows apps open incoming exceptions in the Windows firewall and that Universal Plug and Play lets any machine inside a network open ports through the router; he advised disabling UPnP unless needed and forwarding ports manually, for example for an Xbox.

In episode 385 (2013) a PS3 owner asked whether to enable UPnP. Steve recalled warning for years that UPnP had no security and that malware would use it to open router ports, which now happens, and noted many routers do not even show UPnP mappings; but since malware must already be on the LAN, a careful user need not avoid console features, and Xbox ports can be mapped manually. Leo noted Microsoft invented UPnP.

In episode 386 (2013) Steve reported that the UPnP 'Extended Security' option, seen mainly on Thomson routers, is useless: it only locks down a few capabilities UPnP should never have had, would not slow malware, and is often blamed for breaking things.

In episode 387 (2013) a listener suggested putting a second, UPnP-enabled router for a PS3 in the main router's DMZ; Steve liked it and noted that a three-router 'Y' arrangement would also keep a compromised console away from the private network.

In January 2013 (episode 389) Rapid7's HD Moore reported scanning every IPv4 address about weekly from June 1 to November 17, 2012: 81 million unique IPs, 2.2 percent of the space, answered UPnP discovery from the Internet, a number that should be zero; about 17 million also exposed the unauthenticated SOAP control API, over 1,500 vendors and 6,900 products had at least one flaw, and 23 million ran libupnp versions with remote code execution bugs triggered by a single spoofable UDP packet. Steve urged ISPs to block UDP port 1900, which no subscriber needs, and users to disable UPnP, update or replace firmware, or switch to DD-WRT or Tomato, warning that some routers keep the WAN side open even when UPnP is off.

In episode 390 (February 2013) Steve announced GRC's Instant UPnP Exposure Test in ShieldsUP, which sends a discovery probe to UDP 1900 and reports stealth, rejected or exposed, about 790 exposures found so far. His protocol-less Wireshark honeypot on 64 idle GRC IPs logged 21 unique sources probing port 1900 within a week, some hosted on Amazon, showing attackers were starting to scan; a new MiniUPnP release gave vendors fixed code.

By episode 391 (February 2013) GRC's UPnP test had found 1,790 exposed routers, jumping by about 200 after Leo mentioned it on his radio show, with no word from any router maker, which Steve attributed to fear of liability.

By episode 392 (February 2013) GRC's UPnP test had found 2,290 discrete IPs with UPnP publicly exposed, with growth slowing.

In episode 393 (2013) Steve retracted his advice that ISPs block UDP port 1900: ports above 1024 serve as ephemeral source ports (often 1025 to 5000), so replies to a user's own queries sent from port 1900 would be dropped, and such backbone filtering causes random failures. He suggested routers that cannot disable UPnP use a DMZ to a nonexistent IP instead; GRC's test had found 2,641 exposed IPs.

By episode 395 (March 2013) GRC's UPnP test had found about 3,200 exposures, and a listener reported two D-Link routers compromised from outside, one running a trojan relay and the other with all ports opened.

In episode 397 (2013) a listener pointed out that ISPs could use deep packet inspection to drop only genuine UPnP discovery probes on UDP 1900, which have a fixed format (Steve wrote one for ShieldsUP), without breaking other traffic using that port; Steve agreed.

By episode 398 (April 2013) GRC's UPnP test had found 4,060 exposed routers, and Cox was found to block UDP 1900 for its customers; Steve noted that for customers using Cox's own DNS even the rare source-port collision he had worried about would not occur.

In episode 399 (2013) a UK listener found his YouView TV box had used UPnP to forward router port 1024 to its port 8081, which a scanner labeled 'blackice-icecap' only because BlackICE once used that port; Steve explained this is UPnP working as designed but exposes the box to anyone if its code is weak.

# Related

* [DDoS attack](ddos-attack.md)
* [Internet-wide scanning](internet-wide-scanning.md)
* [Intel](../entities/intel.md)
* [Ubiquiti](../entities/ubiquiti.md)
* [Gibson Research Corporation](../entities/grc.md)
* [IoT botnet](iot-botnet.md)

# Mentioned in

* [SN 0770 - Zoom's E2EE Debacle](../sources/sn-0770.md)
* [SN 600 - The MMU Side-Channel Attack](../sources/sn-0600.md)
* [SN 608 - News & Feedback Potpourri](../sources/sn-0608.md)
* [SN 689 - Self-Decrypting Drives](../sources/sn-0689.md)
* [SN 692 - GPU RAM Image Leakage](../sources/sn-0692.md)
* [SN 696 - Here Comes 2019!](../sources/sn-0696.md)
* [SN 697 - Zerodium](../sources/sn-0697.md)
* [SN 0445 - Listener Feedback #184](../sources/sn-0445.md)
* [SN 0315 - Off The Grid](../sources/sn-0315.md)
* [SN 0316 - Listener Feedback #125](../sources/sn-0316.md)
* [SN 0332 - Listener Feedback #133](../sources/sn-0332.md)
* [SN 0385 - Listener Feedback #158](../sources/sn-0385.md)
* [SN 0386 - Disconnect WidgetJacking](../sources/sn-0386.md)
* [SN 0387 - Listener Feedback #159](../sources/sn-0387.md)
* [SN 0389 - Listener Feedback #160](../sources/sn-0389.md)
* [SN 0390 - "Mega" Security Update](../sources/sn-0390.md)
* [SN 0391 - Listener Feedback #161](../sources/sn-0391.md)
* [SN 0392 - The Internet Underworld](../sources/sn-0392.md)
* [SN 0393 - Listener Feedback #162](../sources/sn-0393.md)
* [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)
* [SN 0397 - Listener Feedback #164](../sources/sn-0397.md)
* [SN 0398 - Distributed Hash Tables](../sources/sn-0398.md)
* [SN 0399 - Listener Feedback #165](../sources/sn-0399.md)

# Citations

[1] [SN 0770 - Zoom's E2EE Debacle](../sources/sn-0770.md)
[2] [SN 600 - The MMU Side-Channel Attack](../sources/sn-0600.md)
[3] [SN 608 - News & Feedback Potpourri](../sources/sn-0608.md)
[4] [SN 689 - Self-Decrypting Drives](../sources/sn-0689.md)
[5] [SN 692 - GPU RAM Image Leakage](../sources/sn-0692.md)
[6] [SN 696 - Here Comes 2019!](../sources/sn-0696.md)
[7] [SN 697 - Zerodium](../sources/sn-0697.md)
[8] [SN 0445 - Listener Feedback #184](../sources/sn-0445.md)
[9] [SN 0315 - Off The Grid](../sources/sn-0315.md)
[10] [SN 0316 - Listener Feedback #125](../sources/sn-0316.md)
[11] [SN 0332 - Listener Feedback #133](../sources/sn-0332.md)
[12] [SN 0385 - Listener Feedback #158](../sources/sn-0385.md)
[13] [SN 0386 - Disconnect WidgetJacking](../sources/sn-0386.md)
[14] [SN 0387 - Listener Feedback #159](../sources/sn-0387.md)
[15] [SN 0389 - Listener Feedback #160](../sources/sn-0389.md)
[16] [SN 0390 - "Mega" Security Update](../sources/sn-0390.md)
[17] [SN 0391 - Listener Feedback #161](../sources/sn-0391.md)
[18] [SN 0392 - The Internet Underworld](../sources/sn-0392.md)
[19] [SN 0393 - Listener Feedback #162](../sources/sn-0393.md)
[20] [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)
[21] [SN 0397 - Listener Feedback #164](../sources/sn-0397.md)
[22] [SN 0398 - Distributed Hash Tables](../sources/sn-0398.md)
[23] [SN 0399 - Listener Feedback #165](../sources/sn-0399.md)
