---
type: Entity
title: "Linksys"
description: "Router maker."
entity_type: organization
tags: [security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0443.md, ../sources/sn-0315.md, ../sources/sn-0335.md, ../sources/sn-0360.md, ../sources/sn-0387.md]
---

# Linksys

# Summary

The Moon worm infected E-series routers through a web-service flaw in February 2014.

In August 2011 (episode 315) Linksys was among the router brands, with Edimax, Sitecom and Thomson, found answering UPnP requests on their Internet-facing WAN interface, letting outsiders open ports into users' networks.

In January 2012 Steve warned that Cisco/Linksys routers kept WPS running even when it was disabled in their web interface, leaving them vulnerable to the WPS PIN brute force, and that a Linksys WRT-320 simply died after between 2 and 150 failed WPS attempts; reflashing with DD-WRT or Tomato was the only remedy until Cisco fixed it.

In July 2012 (episode 360) Cisco silently pushed firmware to its new Linksys EA3500 and EA4500 routers that removed the local admin interface and required a Cisco Connect Cloud account, whose terms allowed collecting traffic volume and Internet history. Steve called the routers spyware boxes; after a backlash Cisco published downgrade instructions and many buyers returned them.

In January 2013 (episode 387) DefenseCode showed a remote pre-authentication root exploit against Linksys routers, demonstrated from the LAN interface, still present in the latest WRT54GL firmware 4.30.14 although Cisco said it was fixed; DefenseCode believed it affected many Linux-based routers, some 70 million worldwide, and set a two-week disclosure deadline. A listener also reported that a year after Reaver most Linksys routers on Cisco's list were still vulnerable to the WPS attack.

# Related

* [Belkin](belkin.md)
* [The Moon worm](the-moon-worm.md)

# Mentioned in

* [SN 0443 - Sisyphus](../sources/sn-0443.md)
* [SN 0315 - Off The Grid](../sources/sn-0315.md)
* [SN 0335 - WiFi Protected (In)Security](../sources/sn-0335.md)
* [SN 0360 - Listener Feedback #147](../sources/sn-0360.md)
* [SN 0387 - Listener Feedback #159](../sources/sn-0387.md)

# Citations

[1] [SN 0443 - Sisyphus](../sources/sn-0443.md)
[2] [SN 0315 - Off The Grid](../sources/sn-0315.md)
[3] [SN 0335 - WiFi Protected (In)Security](../sources/sn-0335.md)
[4] [SN 0360 - Listener Feedback #147](../sources/sn-0360.md)
[5] [SN 0387 - Listener Feedback #159](../sources/sn-0387.md)
