---
type: Entity
title: "TRENDnet"
description: "Networking and webcam vendor whose 2012 cameras exposed live video without authentication."
entity_type: organization
tags: [iot, webcams, privacy, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0339.md, ../sources/sn-0388.md]
---

# TRENDnet

# Summary

In February 2012 a hacker examining his TRENDnet webcam's firmware found a CGI script at /anony/mjpg.cgi that streams live video without any authentication, even from the Internet, on current firmware. TRENDnet estimated fewer than 50,000 affected cameras, few registered, so it could not notify owners; Steve advised taking them offline until updated.

In January 2013 (episode 388) a site plotted still-exposed TRENDnet webcams, which identify themselves to scanners, on a Google Maps world map where a click opened a live view into people's homes, a year after the flaw was publicized and despite TRENDnet saying it had told owners to update firmware. Google cut off the site's Maps API access.

# Related

* [Shodan](shodan.md)
* [Insecure consumer IoT devices](../concepts/iot-device-security-failures-concept.md)

# Mentioned in

* [SN 0339 - "ScriptNo" for Chrome](../sources/sn-0339.md)
* [SN 0388 - Memory Hard Problems](../sources/sn-0388.md)

# Citations

[1] [SN 0339 - "ScriptNo" for Chrome](../sources/sn-0339.md)
[2] [SN 0388 - Memory Hard Problems](../sources/sn-0388.md)
