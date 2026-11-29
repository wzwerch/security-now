---
type: Concept
title: "SNMP"
description: "Legacy UDP network-management protocol with cleartext community strings."
aliases: ["Simple Network Management Protocol"]
tags: [networking]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-1045.md, ../sources/sn-0536.md, ../sources/sn-0315.md]
---

# SNMP

# Summary

Designed in 1988 without security, SNMPv3 adds crypto but is often unused. 2.3 million Cisco devices answered SNMP from the Internet to an exploited IOS bug.

NetWorx can monitor the whole network by reading the router's SNMP byte counters.

In August 2011 (episode 315) Steve explained how Anonymous was using SNMP for DDoS amplification. A single spoofed UDP query using the default "public" community string asks a device to dump its entire configuration tree (OID 1.3.6.1), so a tiny packet triggers megabytes of reply aimed at the victim. More than 100,000 devices on the Internet respond to such queries.

# Related

* [Cisco](../entities/cisco.md)
* [pfSense](../entities/pfsense.md)

# Mentioned in

* [SN 1045 - News and Listener Views](../sources/sn-1045.md)
* [SN 0536 - Listener Feedback #224](../sources/sn-0536.md)
* [SN 0315 - Off The Grid](../sources/sn-0315.md)

# Citations

[1] [SN 1045 - News and Listener Views](../sources/sn-1045.md)
[2] [SN 0536 - Listener Feedback #224](../sources/sn-0536.md)
[3] [SN 0315 - Off The Grid](../sources/sn-0315.md)
