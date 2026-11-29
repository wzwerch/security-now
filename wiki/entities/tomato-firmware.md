---
type: Entity
title: "Tomato firmware"
description: "Open-source router firmware targeted by the Muhstik botnet."
aliases: ["Tomato", "Fresh Tomato"]
entity_type: software
tags: [botnet, router]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0751.md, ../sources/sn-0400.md, ../sources/sn-0403.md, ../sources/sn-0452.md, ../sources/sn-0335.md, ../sources/sn-0354.md, ../sources/sn-0371.md]
---

# Tomato firmware

# Summary

Muhstik tried default admin credentials on Tomato routers exposing web administration on port 8080; Steve calls default credentials on WAN-facing admin malpractice.

Recommended for running a home OpenVPN server.

Recommended with DD-WRT after router backdoors.

In January 2012 Leo noted that the Tomato alternative router firmware does not implement WPS, so flashing compatible routers with it avoids the WPS PIN attack.

In 2012 Steve advised a listener with a Linksys WRT54G stuck on 2009 firmware to switch to Tomato or DD-WRT, which are actively maintained and would quickly pick up fixes such as bufferbloat solutions; Leo favored Tomato and noted the old router lacks WPS.

In 2012 Steve reassured a listener that Tomato is a trustworthy open-source router firmware with a friendly UI, alongside DD-WRT (widest hardware support), OpenWrt with X-Wrt, FreeWrt, Chillifire for hotspots and Gargoyle for bandwidth quotas.

# Related

* [Default credentials](../concepts/default-credentials.md)
* [IoT botnet](../concepts/iot-botnet.md)
* [Router Ethernet-level backdoor](../concepts/router-ethernet-backdoor.md)

# Mentioned in

* [SN 0751 - SHAmbles](../sources/sn-0751.md)
* [SN 0400 - VPN Solutions](../sources/sn-0400.md)
* [SN 0403 - Listener Feedback #167](../sources/sn-0403.md)
* [SN 0452 - Listener Feedback #186](../sources/sn-0452.md)
* [SN 0335 - WiFi Protected (In)Security](../sources/sn-0335.md)
* [SN 0354 - Listener Feedback #144](../sources/sn-0354.md)
* [SN 0371 - Listener Feedback #151](../sources/sn-0371.md)

# Citations

[1] [SN 0751 - SHAmbles](../sources/sn-0751.md)
[2] [SN 0400 - VPN Solutions](../sources/sn-0400.md)
[3] [SN 0403 - Listener Feedback #167](../sources/sn-0403.md)
[4] [SN 0452 - Listener Feedback #186](../sources/sn-0452.md)
[5] [SN 0335 - WiFi Protected (In)Security](../sources/sn-0335.md)
[6] [SN 0354 - Listener Feedback #144](../sources/sn-0354.md)
[7] [SN 0371 - Listener Feedback #151](../sources/sn-0371.md)
