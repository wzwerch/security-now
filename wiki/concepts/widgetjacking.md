---
type: Concept
title: "WidgetJacking"
description: "Hijacking social-network sessions through session cookies leaked in plain-HTTP requests for embedded social widgets."
aliases: ["widget jacking", "social widget sidejacking"]
tags: [session-hijacking, privacy, tracking, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0386.md]
---

# WidgetJacking

# Summary

Episode 386 (January 2013) explained WidgetJacking: social widgets such as Facebook's Like, Google's +1 and Twitter's Tweet buttons are served from the same domains as the sites' login cookies, so every page that shows them makes the browser send the user's session cookies, usually over plain HTTP even when the social site itself enforces HTTPS. On open Wi-Fi a single page with a row of buttons can leak every social session cookie, which Steve called arguably worse than Firesheep's first-party sidejacking. In 2011 Facebook widgets appeared on 33 percent of the top 1,000 sites, Google's on 25 and Twitter's on 20.

# Related

* [Disconnect](../entities/disconnect.md)
* [Firesheep](../entities/firesheep.md)
* [Session cookies](session-cookies.md)
* [Facebook](../entities/facebook.md)

# Mentioned in

* [SN 0386 - Disconnect WidgetJacking](../sources/sn-0386.md)

# Citations

[1] [SN 0386 - Disconnect WidgetJacking](../sources/sn-0386.md)
