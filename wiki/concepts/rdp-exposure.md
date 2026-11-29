---
type: Concept
title: "Exposed Remote Desktop"
description: "Internet-reachable RDP as top ransomware entry point."
tags: []
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0781.md, ../sources/sn-0344.md]
---

# Exposed Remote Desktop

# Summary

Reports ranked RDP above phishing as an initial vector, with exposed ports jumping during COVID and low-skilled actors using Masscan and brute-force tools; advice is VPN with MFA, IP allow-listing or SSH tunnelling.

In March 2012 Microsoft's sole critical bulletin, MS12-020, fixed a Remote Desktop flaw exploitable over the network before authentication, running in kernel mode as system, and Microsoft expected working exploits within 30 days. Steve noted Remote Desktop is off by default and NAT routers block unsolicited probes to port 3389, so the people at risk are those who deliberately forward that port; enabling Network Level Authentication was the interim mitigation.

# Related

* [RDP brute force and account lockout](rdp-brute-force.md)
* [Exposed management interfaces](exposed-management-interfaces.md)

# Mentioned in

* [SN 0781 - SpiKey](../sources/sn-0781.md)
* [SN 0344 - Listener Feedback #139](../sources/sn-0344.md)

# Citations

[1] [SN 0781 - SpiKey](../sources/sn-0781.md)
[2] [SN 0344 - Listener Feedback #139](../sources/sn-0344.md)
