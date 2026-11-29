---
type: Concept
title: "Hardware entropy sources"
description: "Physical randomness for key generation."
tags: [randomness]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0625.md, ../sources/sn-0421.md, ../sources/sn-0422.md, ../sources/sn-0434.md, ../sources/sn-0439.md, ../sources/sn-0301.md, ../sources/sn-0312.md]
---

# Hardware entropy sources

# Summary

Cloudflare hashes lava-lamp camera images; Steve notes real-world sensors give good entropy once whitened.

Mixing Intel's hardware RNG with kernel events cannot reduce randomness.

Reverse-biased diode and quantum USB generators; GRC will seed its password page from one.

In episode 301 (May 2011) Steve surveyed physical randomness sources. They include CCD sensor noise in a dark box, the least significant bits of a sound card's analog-to-digital converter, radio hiss, Geiger counters, SGI's patented lava-lamp cameras (US Patent 5,732,138), photon counting behind a half-silvered mirror, and the thermal-noise hardware generator in a TPM.

A listener in episode 312 (August 2011) pointed to online true-random sources: Random.org (atmospheric noise) and Fourmilab's HotBits (cesium-137 radioactive decay), both available over SSL, plus SGI's former Lavarand. Steve noted browser scripts could fetch such data with AJAX-style queries.

# Related

* [Pseudorandom number generators](pseudorandom-number-generator.md)

# Mentioned in

* [SN 625 - Security Politics](../sources/sn-0625.md)
* [SN 0421 - The Perfect Accusation](../sources/sn-0421.md)
* [SN 0422 - Listener Feedback #175](../sources/sn-0422.md)
* [SN 0434 - Listener Feedback #179](../sources/sn-0434.md)
* [SN 0439 - Listener Feedback #181](../sources/sn-0439.md)
* [SN 0301 - Going Random, Part 2 of 2](../sources/sn-0301.md)
* [SN 0312 - Listener Feedback #123](../sources/sn-0312.md)

# Citations

[1] [SN 625 - Security Politics](../sources/sn-0625.md)
[2] [SN 0421 - The Perfect Accusation](../sources/sn-0421.md)
[3] [SN 0422 - Listener Feedback #175](../sources/sn-0422.md)
[4] [SN 0434 - Listener Feedback #179](../sources/sn-0434.md)
[5] [SN 0439 - Listener Feedback #181](../sources/sn-0439.md)
[6] [SN 0301 - Going Random, Part 2 of 2](../sources/sn-0301.md)
[7] [SN 0312 - Listener Feedback #123](../sources/sn-0312.md)
