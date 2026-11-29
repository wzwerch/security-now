---
type: Concept
title: "RDP brute force and account lockout"
description: "Credential guessing against Remote Desktop and lockout policies."
tags: [authentication, windows]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0881.md, ../sources/sn-0882.md, ../sources/sn-0316.md]
---

# RDP brute force and account lockout

# Summary

Windows 11 added a default 10-attempt, 10-minute lockout; a listener explains indefinite lockouts would allow denial of service.

In late August 2011 (episode 316) a worm emerged that spreads purely by scanning the Internet for Remote Desktop on TCP port 3389 and trying a dictionary of usernames and passwords, needing no software bug. Once in, it copies itself over and acts as a bot. It was detected through a jump in SYN packets to port 3389. Steve noted that most home PCs are shielded by NAT and by RDP being off or absent, and that ShieldsUP! flags an open 3389.

# Related

* [Windows 11](../entities/microsoft-windows-11.md)

# Mentioned in

* [SN 0881 - The MV720](../sources/sn-0881.md)
* [SN 0882 - Rowhammer's Nine Lives](../sources/sn-0882.md)
* [SN 0316 - Listener Feedback #125](../sources/sn-0316.md)

# Citations

[1] [SN 0881 - The MV720](../sources/sn-0881.md)
[2] [SN 0882 - Rowhammer's Nine Lives](../sources/sn-0882.md)
[3] [SN 0316 - Listener Feedback #125](../sources/sn-0316.md)
