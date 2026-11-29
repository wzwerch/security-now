---
type: Concept
title: "Mixed content blocking"
description: "Browsers refusing to load insecure HTTP resources, especially active content, into HTTPS pages."
aliases: ["mixed content", "block_active_content"]
tags: [browsers, https, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0399.md]
---

# Mixed content blocking

# Summary

In episode 399 (2013) Steve reported that Firefox 23, due August 6, would turn on security.mixed_content.block_active_content by default, blocking insecure scripts, style sheets, plugin content, iframes, web fonts and WebSockets on HTTPS pages while still allowing passive images, video and audio; the setting had existed since Firefox 18 and Mozilla warned developers it could break sites.

# Related

* [Firefox](../entities/firefox.md)

# Mentioned in

* [SN 0399 - Listener Feedback #165](../sources/sn-0399.md)

# Citations

[1] [SN 0399 - Listener Feedback #165](../sources/sn-0399.md)
