---
type: Concept
title: "Data Execution Prevention"
description: "OS and CPU feature (DEP, NX) that marks data memory as non-executable to block injected code."
aliases: ["DEP", "NX bit"]
tags: [exploit-mitigation, windows, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0331.md]
---

# Data Execution Prevention

# Summary

In December 2011 Steve explained Data Execution Prevention, which marks memory regions such as the stack as non-executable to stop stack overflow exploits, while describing Flash zero-days that bypassed both DEP and ASLR.

# Related

* [Address space layout randomization](address-space-layout-randomization.md)

# Mentioned in

* [SN 0331 - Mega Security News Update](../sources/sn-0331.md)

# Citations

[1] [SN 0331 - Mega Security News Update](../sources/sn-0331.md)
