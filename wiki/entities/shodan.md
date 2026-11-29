---
type: Entity
title: "Shodan"
description: "Search engine for internet-connected devices, used to find exposed SMB, DVRs and IoT."
aliases: ["Shodan.io"]
entity_type: service
tags: [scanning]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0528.md, ../sources/sn-0536.md, ../sources/sn-0537.md, ../sources/sn-0538.md, ../sources/sn-0545.md, ../sources/sn-0554.md, ../sources/sn-0555.md, ../sources/sn-0339.md]
---

# Shodan

# Summary

Steve used Shodan repeatedly as the explanation for how exposed debuggers, webcams, cable modems, databases and vendor services are found by researchers and attackers alike. It identified a public Werkzeug debugger at Patreon, hundreds of thousands of Arris modems and exposed MongoDB servers.

Cited as how attackers locate vulnerable devices at scale after a flaw is found.

In February 2012 Steve introduced Shodan (shodanhq.com), a search engine named after the AI in System Shock that indexes the banners, version strings and authentication realms servers return on connection; searching "netcam" listed nearly 10,000 vulnerable TRENDnet webcams, about 2,734 in the U.S., 1,309 in Germany, 961 in France, 717 in Hong Kong and 620 in Mexico, and a search for GRC's header found his six servers. Listener traffic slowed the site during the show.

# Related

* [Exposed internet-facing services](../concepts/exposed-internet-services.md)
* [MongoDB](mongodb.md)
* [Arris](arris.md)
* [Patreon](patreon.md)
* [IoT network isolation](../concepts/iot-network-isolation.md)

# Mentioned in

* [SN 0528 - Breaches & Vigilante Worms](../sources/sn-0528.md)
* [SN 0536 - Listener Feedback #224](../sources/sn-0536.md)
* [SN 0537 - A Mega News Week](../sources/sn-0537.md)
* [SN 0538 - Listener Feedback #225](../sources/sn-0538.md)
* [SN 0545 - Three Dumb Routers](../sources/sn-0545.md)
* [SN 0554 - Listener Feedback #231](../sources/sn-0554.md)
* [SN 0555 - WhatsApp](../sources/sn-0555.md)
* [SN 0339 - "ScriptNo" for Chrome](../sources/sn-0339.md)

# Citations

[1] [SN 0528 - Breaches & Vigilante Worms](../sources/sn-0528.md)
[2] [SN 0536 - Listener Feedback #224](../sources/sn-0536.md)
[3] [SN 0537 - A Mega News Week](../sources/sn-0537.md)
[4] [SN 0538 - Listener Feedback #225](../sources/sn-0538.md)
[5] [SN 0545 - Three Dumb Routers](../sources/sn-0545.md)
[6] [SN 0554 - Listener Feedback #231](../sources/sn-0554.md)
[7] [SN 0555 - WhatsApp](../sources/sn-0555.md)
[8] [SN 0339 - "ScriptNo" for Chrome](../sources/sn-0339.md)
