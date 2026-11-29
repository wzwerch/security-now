---
type: Concept
title: "FireWire DMA attack"
description: "Reading or writing a computer's memory through FireWire's direct memory access to steal keys and passwords."
aliases: ["Passware FireWire attack"]
tags: [hardware, encryption, physical-access, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0311.md, ../sources/sn-0350.md]
---

# FireWire DMA attack

# Summary

In July 2011 (episode 311) Steve covered Passware's 995 dollar kit, which plugs into a target Mac or PC over FireWire and, because FireWire is a DMA bus master, reads memory to recover login passwords, Keychain contents and FileVault or TrueCrypt keys, even when the machine is locked, sleeping or encrypted. He advised disabling FireWire on machines that don't use it.

In April 2012 Steve covered Inception, a tool from BreaknEnter.org that uses FireWire SBP-2 direct memory access to read and patch the RAM of a running computer, aimed at extracting BitLocker, FileVault, TrueCrypt or Pointsec keys; it replaced the older winlockpwn. He advised disabling or removing FireWire drivers or ports when unused, noting PCIe FireWire cards give the same access.

# Related

* [Thunderbolt DMA attack](thunderbolt-dma-attack.md)
* [TrueCrypt](../entities/truecrypt.md)
* [Cold boot attack](cold-boot-attack.md)

# Mentioned in

* [SN 0311 - Anatomy of a Security Mistake](../sources/sn-0311.md)
* [SN 0350 - Q&A #142 / Cloud Security](../sources/sn-0350.md)

# Citations

[1] [SN 0311 - Anatomy of a Security Mistake](../sources/sn-0311.md)
[2] [SN 0350 - Q&A #142 / Cloud Security](../sources/sn-0350.md)
