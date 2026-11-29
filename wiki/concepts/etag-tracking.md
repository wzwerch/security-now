---
type: Concept
title: "ETag cache tracking"
description: "Cookieless tracking via cache headers."
tags: [security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0419.md, ../sources/sn-0312.md]
---

# ETag cache tracking

# Summary

Unique ETags let servers recognize returning browsers.

In August 2011 (episode 312) Steve explained the UC Berkeley finding that KISSmetrics, used by Hulu, Spotify and about a thousand top sites, stored tracking IDs in ETags and a cached i.js script. ETags are the opaque entity tags browsers send back to check whether cached objects have changed. The IDs respawned after cookies and Flash storage were deleted, survived until the whole cache was emptied, and were identical across sites, enabling cross-site correlation. KISSmetrics switched to cookies within days.

# Mentioned in

* [SN 0419 - Listener Feedback #174](../sources/sn-0419.md)
* [SN 0312 - Listener Feedback #123](../sources/sn-0312.md)

# Citations

[1] [SN 0419 - Listener Feedback #174](../sources/sn-0419.md)
[2] [SN 0312 - Listener Feedback #123](../sources/sn-0312.md)
