---
type: Concept
title: "iOS UDID"
description: "Apple's permanent per-device Unique Device Identifier, misused by apps as an identity token until deprecated."
aliases: ["UDID", "Unique Device Identifier"]
tags: [ios, privacy, tracking, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0368.md, ../sources/sn-0369.md, ../sources/sn-0382.md]
---

# iOS UDID

# Summary

In September 2012 hackers posted one million of a claimed 12,367,232 iOS UDIDs with names, push tokens and other details, saying the file came from an FBI agent's laptop breached via Java; the FBI and Apple denied it. Steve cited Aldo Cortesi's finding that 74 percent of tested apps sent UDIDs to servers and five of seven social gaming networks let anyone log in with only a UDID, and noted Apple had deprecated UDIDs in iOS 5.

In September 2012 researcher David Schuetz noticed that devices linked to BlueToad, a maker of per-publisher iPad apps, were heavily overrepresented in the leaked million UDIDs; BlueToad confirmed it was the source, discrediting the hackers' FBI-laptop claim. Steve suggested APIs return a different identifier to each app so no cross-app global ID can leak.

Episode 382 (2012) explained that iOS 6 removed the API for the per-device UDID, which all apps received and trackers used to cross-associate apps on one device, and replaced it with the Identifier for Advertisers (IDFA), which differs for every app on the same device. Steve showed the hidden switch under Settings, General, About, Advertising, where 'Limit Ad Tracking' is off by default and must be turned on to deny the IDFA to apps.

# Related

* [Apple](../entities/apple.md)
* [FBI](../entities/fbi.md)
* [App Tracking Transparency](app-tracking-transparency.md)

# Mentioned in

* [SN 0368 - Listener Feedback #150](../sources/sn-0368.md)
* [SN 0369 - Internet Identity Update](../sources/sn-0369.md)
* [SN 0382 - QR Codes](../sources/sn-0382.md)

# Citations

[1] [SN 0368 - Listener Feedback #150](../sources/sn-0368.md)
[2] [SN 0369 - Internet Identity Update](../sources/sn-0369.md)
[3] [SN 0382 - QR Codes](../sources/sn-0382.md)
