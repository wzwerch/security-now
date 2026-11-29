---
type: Concept
title: "Trust on first use (TOFU)"
description: "Accepting an unauthenticated key the first time it is seen and checking for changes afterwards."
aliases: ["TOFU", "self-signed certificates"]
tags: [certificates, tls, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0319.md]
---

# Trust on first use (TOFU)

# Summary

In episode 319 (September 2011) Steve introduced TOFU, Trust On First Use, as what happens when a user accepts a self-signed certificate, such as his own 100-year certificate for his local "steve" test server. It gives privacy but no authentication, and a man in the middle at first contact would go unnoticed. Because the warnings drive visitors away, many sites forgo SSL entirely, and notary systems like Perspectives and Convergence aim to make such certificates trustworthy.

# Related

* [Convergence](../entities/convergence.md)
* [Certificate Patrol](../entities/certificate-patrol.md)

# Mentioned in

* [SN 0319 - CA Trust - Time to Change It?](../sources/sn-0319.md)

# Citations

[1] [SN 0319 - CA Trust - Time to Change It?](../sources/sn-0319.md)
