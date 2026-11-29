---
type: Concept
title: "Wi-Fi geolocation"
description: "Locating devices via known access point identifiers."
tags: [security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0503.md, ../sources/sn-0505.md, ../sources/sn-0330.md, ../sources/sn-0344.md, ../sources/sn-0346.md]
---

# Wi-Fi geolocation

# Summary

Explains phone location services and errors such as in-flight Wi-Fi.

In 2011 Steve observed that IP geolocation was becoming far more granular thanks to Google mapping WiFi access points and GPS-equipped smartphones, enabling merchants to compare a buyer's IP location with the card's billing address.

In 2012 a listener noted that phones and laptops broadcast their unique WiFi MAC addresses while searching for hotspots, so a chain like Starbucks could track visits even for cash customers; Steve agreed, adding that cell tower triangulation already tracks phones.

In March 2012 Mark Wuergler showed that Apple WiFi devices broadcast ARP queries containing the MAC addresses of the last three access points they had joined, and Robert Graham confirmed it with Wireshark at a Starbucks. Because Google and Skyhook map router MAC addresses to locations, an eavesdropper could learn where a person lives or works; Steve noted Google requires two nearby MAC addresses per lookup, which raises the bar, and suggested turning WiFi off until Apple fixed it.

# Mentioned in

* [SN 503 - Listener Feedback #210](../sources/sn-0503.md)
* [SN 0505 - Listener Feedback #211](../sources/sn-0505.md)
* [SN 0330 - Listener Feedback #132](../sources/sn-0330.md)
* [SN 0344 - Listener Feedback #139](../sources/sn-0344.md)
* [SN 0346 - Listener Feedback #140](../sources/sn-0346.md)

# Citations

[1] [SN 503 - Listener Feedback #210](../sources/sn-0503.md)
[2] [SN 0505 - Listener Feedback #211](../sources/sn-0505.md)
[3] [SN 0330 - Listener Feedback #132](../sources/sn-0330.md)
[4] [SN 0344 - Listener Feedback #139](../sources/sn-0344.md)
[5] [SN 0346 - Listener Feedback #140](../sources/sn-0346.md)
