---
type: Entity
title: "Amazon"
description: "Retail and cloud company behind Echo, Ring and Sidewalk."
entity_type: organization
tags: [cloud, echo, vendor]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0786.md, ../sources/sn-0795.md, ../sources/sn-0796.md, ../sources/sn-0660.md, ../sources/sn-0661.md, ../sources/sn-0662.md, ../sources/sn-0664.md, ../sources/sn-0665.md, ../sources/sn-1098.md, ../sources/sn-0320.md, ../sources/sn-0364.md, ../sources/sn-0398.md]
---

# Amazon

# Summary

Amazon announced Sidewalk and the Ring Always Home Cam drone and appears in DNS consolidation data via AWS.

Topics included Echo skill eavesdropping and fuzzy-match recordings, blocking domain fronting, and in-car trunk delivery.

Began blocking Meta's Muse agent from shopping on Amazon as an unauthorized AI agent (#1098).

In September 2011 Amazon announced the $199 Kindle Fire tablet and a $79 Kindle; Steve ordered one of each. The Fire's Silk browser routes browsing through Amazon's cloud, which raised privacy and SSL-interception concerns discussed in episode 320.

In 2012 Amazon support let a caller with only name, email and billing address add a credit card, then on a second call use that card to add a new email address, exposing the last four digits of all cards on file; this enabled the Mat Honan hack. Amazon closed the gap by no longer allowing account settings changes over the phone.

In episode 398 (2013) Steve described Amazon's Dynamo, its proprietary storage built on distributed hash tables: Amazon decided SQL was too heavy, since its pages are assembled from many tagged pieces looked up by key, and designed Dynamo above all for low latency, using MD5 to place keys on a ring of servers with replicas so servers can go down without affecting the site.

# Related

* [Amazon Sidewalk](amazon-sidewalk.md)
* [Ring](ring.md)
* [Voice assistant skill squatting](../concepts/voice-assistant-skill-squatting.md)
* [Domain fronting](../concepts/domain-fronting.md)

# Mentioned in

* [SN 0786 - Zerologon++](../sources/sn-0786.md)
* [SN 0795 - DNS Consolidation](../sources/sn-0795.md)
* [SN 0796 - Amazon Sidewalk](../sources/sn-0796.md)
* [SN 660 - Azure Sphere](../sources/sn-0660.md)
* [SN 661 - Securing Connected Things](../sources/sn-0661.md)
* [SN 662 - Spectre - NextGen](../sources/sn-0662.md)
* [SN 664 - SpectreNG Revealed](../sources/sn-0664.md)
* [SN 665 - VPNFilter](../sources/sn-0665.md)
* [SN 1098 - How Worried Should We Be?](../sources/sn-1098.md)
* [SN 0320 - Listener Feedback #127](../sources/sn-0320.md)
* [SN 0364 - Mat Honan's Weekend](../sources/sn-0364.md)
* [SN 0398 - Distributed Hash Tables](../sources/sn-0398.md)

# Citations

[1] [SN 0786 - Zerologon++](../sources/sn-0786.md)
[2] [SN 0795 - DNS Consolidation](../sources/sn-0795.md)
[3] [SN 0796 - Amazon Sidewalk](../sources/sn-0796.md)
[4] [SN 660 - Azure Sphere](../sources/sn-0660.md)
[5] [SN 661 - Securing Connected Things](../sources/sn-0661.md)
[6] [SN 662 - Spectre - NextGen](../sources/sn-0662.md)
[7] [SN 664 - SpectreNG Revealed](../sources/sn-0664.md)
[8] [SN 665 - VPNFilter](../sources/sn-0665.md)
[9] [SN 1098 - How Worried Should We Be?](../sources/sn-1098.md)
[10] [SN 0320 - Listener Feedback #127](../sources/sn-0320.md)
[11] [SN 0364 - Mat Honan's Weekend](../sources/sn-0364.md)
[12] [SN 0398 - Distributed Hash Tables](../sources/sn-0398.md)
