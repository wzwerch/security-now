---
type: Entity
title: "Amazon Silk"
description: "Amazon's cloud-accelerated browser for the Kindle Fire, which proxies browsing through Amazon's servers."
aliases: ["Silk browser"]
entity_type: software
tags: [browsers, privacy, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0320.md, ../sources/sn-0323.md]
---

# Amazon Silk

# Summary

Episode 320 (September 2011) discussed Amazon Silk, the browser announced with the Kindle Fire, which fetches pages and their assets in Amazon's EC2 cloud and delivers them over one connection. Amazon's wording suggested it would also terminate HTTPS connections on users' behalf, making Amazon a consented SSL man in the middle, though an off-cloud mode lets users opt out. Steve noted a possible upside: a secure link between the tablet and Amazon would protect users on open WiFi.

In October 2011 the EFF got Amazon's Silk lead developer to confirm that Silk never intercepts SSL connections, that its cloud optimization can be disabled on the first browser options page, and that the device talks to Amazon over a single persistent encrypted SPDY connection, which protects users on open WiFi. Amazon logs only the URL, a timestamp and an opaque session token for 30 days, honors caching headers, and passes users' IP addresses on with X-Forwarded-For, so Silk is not an anonymizer.

# Related

* [Amazon](amazon.md)
* [Man-in-the-middle attack](../concepts/man-in-the-middle-attack.md)

# Mentioned in

* [SN 0320 - Listener Feedback #127](../sources/sn-0320.md)
* [SN 0323 - TCP Pt. 2 - Attacking TCP](../sources/sn-0323.md)

# Citations

[1] [SN 0320 - Listener Feedback #127](../sources/sn-0320.md)
[2] [SN 0323 - TCP Pt. 2 - Attacking TCP](../sources/sn-0323.md)
