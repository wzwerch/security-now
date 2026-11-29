---
type: Entity
title: "Arq"
description: "Haystack Software's Mac backup app that encrypts locally and stores to the user's own cloud account."
aliases: ["Arq Backup"]
entity_type: software
tags: [backup, cloud-storage, encryption, macos, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0350.md, ../sources/sn-0351.md, ../sources/sn-0377.md]
---

# Arq

# Summary

In 2012 a listener pointed Steve to Arq from Haystack Software, a $29 one-time-purchase Mac backup tool that encrypts locally with AES-256 before sending data to the user's own Amazon S3 account, uses an open documented format with an open source restore utility, keeps hourly, daily and weekly versions, and throttles uploads; Steve saw it as the right model and fully TNO.

In May 2012 Steve said Arq, a $29 Mac front end for Amazon S3, made him wish he were a Mac user: TNO crypto with a published specification, an ArqView iOS app, an open source command-line restore tool, hourly, daily and weekly versioning, and a storage budget that prunes old versions. Arq and Jungle Disk were the only backup tools to pass Nathaniel Gray's Backup Bouncer test for preserving Mac file metadata.

In November 2012 Arq 3 for the Mac (HaystackSoftware.com, 29 dollars per computer, 15-dollar upgrade) added Amazon Glacier as a backup target at one cent per GB per month. Steve, who had vetted Arq's TNO symmetric encryption and tweeted in May that it made him wish he were a Mac user, called it a perfect fit for archival backup; Leo uses it.

# Related

* [Amazon Web Services](aws.md)
* [Pre-Internet encryption](../concepts/pre-internet-encryption.md)
* [Amazon Glacier](amazon-glacier.md)
* [Trust No One (TNO) encryption](../concepts/trust-no-one-encryption.md)

# Mentioned in

* [SN 0350 - Q&A #142 / Cloud Security](../sources/sn-0350.md)
* [SN 0351 - Three Hybrid Cloud Solutions](../sources/sn-0351.md)
* [SN 0377 - Listener Feedback #154](../sources/sn-0377.md)

# Citations

[1] [SN 0350 - Q&A #142 / Cloud Security](../sources/sn-0350.md)
[2] [SN 0351 - Three Hybrid Cloud Solutions](../sources/sn-0351.md)
[3] [SN 0377 - Listener Feedback #154](../sources/sn-0377.md)
