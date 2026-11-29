---
type: Entity
title: "Cox Communications"
description: "US cable ISP that publishes its customer port-blocking policy."
aliases: ["Cox"]
entity_type: organization
tags: [isp, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0398.md]
---

# Cox Communications

# Summary

In episode 398 (2013) Steve praised Cox for publishing the ports it blocks for customers: outbound SMTP 25 against spam relays, inbound 80 against home web servers, NetBIOS 135-139 and 445, SQL Server 1433-1434, and UPnP's 1900, which a Cox representative said had been blocked 'forever'. Steve's assistant had needed an alternate mail port because of Cox's port 25 block.

# Related

* [UPnP exposure and CallStranger](../concepts/upnp-exposure.md)

# Mentioned in

* [SN 0398 - Distributed Hash Tables](../sources/sn-0398.md)

# Citations

[1] [SN 0398 - Distributed Hash Tables](../sources/sn-0398.md)
