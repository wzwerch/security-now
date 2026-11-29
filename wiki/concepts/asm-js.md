---
type: Concept
title: "asm.js"
description: "Fast JavaScript subset."
tags: [javascript, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0410.md, ../sources/sn-0397.md]
---

# asm.js

# Summary

Compiled from C via Emscripten.

In March 2013 (episode 397) Steve described Mozilla's OdinMonkey in Firefox nightly builds: code that declares asm.js and restricts itself to a strict JavaScript subset is compiled ahead of time (AOT) and runs orders of magnitude faster, while failing validation simply falls back to normal JavaScript, keeping it cross-browser; he preferred this to Chrome's native-code approach and welcomed the Mozilla-Google competition.

# Mentioned in

* [SN 0410 - Interesting & Useful Intel History](../sources/sn-0410.md)
* [SN 0397 - Listener Feedback #164](../sources/sn-0397.md)

# Citations

[1] [SN 0410 - Interesting & Useful Intel History](../sources/sn-0410.md)
[2] [SN 0397 - Listener Feedback #164](../sources/sn-0397.md)
