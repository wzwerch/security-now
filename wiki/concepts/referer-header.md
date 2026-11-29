---
type: Concept
title: "Referer header trimming"
description: "Reducing URL data sent in Referer."
tags: [privacy]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0649.md, ../sources/sn-0300.md, ../sources/sn-0305.md]
---

# Referer header trimming

# Summary

Firefox 59 strips path and query in private browsing; about:config policies allow more.

Episode 300 (May 2011) described a classic Referer leak found by Symantec. Facebook apps received a URL containing the user's access token, and any ad or analytics content they loaded next received that URL in the Referer header. The tokens ended up in third-party server logs.

Episode 305 (June 2011) tied the Citi breach of about 210,000 customers, reportedly done by changing account numbers in URLs, to Referer leakage. Any third party serving content on those pages would also have received the account numbers.

# Related

* [Firefox](../entities/firefox.md)

# Mentioned in

* [SN 649 - Meltdown & Spectre Emerge](../sources/sn-0649.md)
* [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
* [SN 0305 - Ghostery](../sources/sn-0305.md)

# Citations

[1] [SN 649 - Meltdown & Spectre Emerge](../sources/sn-0649.md)
[2] [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
[3] [SN 0305 - Ghostery](../sources/sn-0305.md)
