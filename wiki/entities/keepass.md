---
type: Entity
title: "KeePass"
description: "Free open-source password manager."
aliases: ["KeePassXC"]
entity_type: software
tags: [password-manager]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0924.md, ../sources/sn-0365.md, ../sources/sn-0368.md, ../sources/sn-0395.md]
---

# KeePass

# Summary

A proof-of-concept recovered master password characters from leftover strings in memory dumps of KeePass 2.x; Steve says this is a local attack that applies to any password manager. A fix came in 2.54; KeePassXC is not affected.

In 2012 Leo suggested KeePass, an open-source password safe whose encrypted database can be carried on a USB key or even emailed, for users who move between locked-down computers.

A 2012 listener recommended KeePass Portable for locked-down workplaces: its encrypted database can be emailed, passwords stay masked, and copied passwords are cleared from the clipboard after 12 seconds.

In episode 395 (2013) Leo raised KeePass as an open-source alternative to LastPass; it stores an encrypted blob that the user must synchronize with a service like Dropbox, and lacked a Firefox extension at the time.

# Related

* [Password manager security](../concepts/password-manager-security.md)

# Mentioned in

* [SN 0924 - VCaaS - Voice Cloning as a Service](../sources/sn-0924.md)
* [SN 0365 - Listener Feedback #149](../sources/sn-0365.md)
* [SN 0368 - Listener Feedback #150](../sources/sn-0368.md)
* [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)

# Citations

[1] [SN 0924 - VCaaS - Voice Cloning as a Service](../sources/sn-0924.md)
[2] [SN 0365 - Listener Feedback #149](../sources/sn-0365.md)
[3] [SN 0368 - Listener Feedback #150](../sources/sn-0368.md)
[4] [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)
