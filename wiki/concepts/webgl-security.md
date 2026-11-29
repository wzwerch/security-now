---
type: Concept
title: "WebGL security risks"
description: "Attack surface created by letting web pages run code on the graphics hardware via WebGL."
aliases: ["WebGL"]
tags: [browsers, gpu, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0300.md, ../sources/sn-0302.md, ../sources/sn-0306.md]
---

# WebGL security risks

# Summary

In May 2011 (episode 300) Steve reported Context Information Security's findings that WebGL lets web pages compile and run shader code on the GPU, which is not preemptible and keeps no security boundaries. Proof-of-concept pages could blue-screen a machine. US-CERT advised disabling WebGL in current Firefox, Chrome and Safari.

In episode 302 (May 2011) a listener objected that Steve's WebGL warning blackballed a valuable API. Steve replied that implementations should improve, but until then he would disable WebGL and enable it only for sites that need it, applying the same minimum-attack-surface logic as a firewall.

In June 2011 (episode 306) Microsoft's TechNet blog post "WebGL Considered Harmful" agreed with Steve. It said WebGL would have difficulty passing Microsoft's Security Development Lifecycle because it exposes hardware too permissively, relies on graphics-driver vendors for security servicing, and enables system-wide denial of service, so Microsoft kept it out of IE.

# Related

* [Firefox](../entities/firefox.md)
* [Chrome](../entities/chrome.md)

# Mentioned in

* [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
* [SN 0302 - Listener Feedback #118](../sources/sn-0302.md)
* [SN 0306 - Listener Feedback #120](../sources/sn-0306.md)

# Citations

[1] [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
[2] [SN 0302 - Listener Feedback #118](../sources/sn-0302.md)
[3] [SN 0306 - Listener Feedback #120](../sources/sn-0306.md)
