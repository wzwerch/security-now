---
type: Concept
title: "PBKDF2 iteration count"
description: "Work factor protecting password-manager vaults from brute force."
tags: []
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0939.md, ../sources/sn-0940.md, ../sources/sn-0941.md, ../sources/sn-0365.md]
---

# PBKDF2 iteration count

# Summary

Old LastPass accounts kept counts of 1, 500 or 5,000; an RTX 3090 tries about 4 million guesses per second at 1,000 iterations but 8,000 at 500,000 (ep. 939).

In 2012 Steve explained LastPass's new Password Iterations (PBKDF2) setting: hashing is designed to be fast, so iterating it makes each offline guess slow for attackers while costing a user only a moment; LastPass recommended about 500 iterations, and Leo noted that, because the work is client-side, faster machines can afford more.

# Related

* [LastPass](../entities/lastpass.md)

# Mentioned in

* [SN 0939 - LastMess](../sources/sn-0939.md)
* [SN 0940 - When Hashes Collide](../sources/sn-0940.md)
* [SN 0941 - We Told You So!](../sources/sn-0941.md)
* [SN 0365 - Listener Feedback #149](../sources/sn-0365.md)

# Citations

[1] [SN 0939 - LastMess](../sources/sn-0939.md)
[2] [SN 0940 - When Hashes Collide](../sources/sn-0940.md)
[3] [SN 0941 - We Told You So!](../sources/sn-0941.md)
[4] [SN 0365 - Listener Feedback #149](../sources/sn-0365.md)
