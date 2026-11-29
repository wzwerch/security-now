---
type: Entity
title: "Amazon Web Services"
description: "Cloud platform; its October 2025 outage and cryptomining abuse were covered."
aliases: ["AWS", "Amazon S3"]
entity_type: service
tags: [cloud]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-1048.md, ../sources/sn-1057.md, ../sources/sn-0813.md, ../sources/sn-0615.md, ../sources/sn-0622.md, ../sources/sn-0624.md, ../sources/sn-0625.md, ../sources/sn-0349.md, ../sources/sn-0350.md, ../sources/sn-0351.md]
---

# Amazon Web Services

# Summary

The October 20, 2025 us-east-1 outage (DNS and DynamoDB) took down 143 services and many apps; GuardDuty also exposed a campaign using stolen IAM credentials to run miners with termination protection enabled.

Ubiquiti's compromised cloud estate was reportedly on AWS, where tenants must secure their own access.

Steve pays about $2 a month for 88 GB on S3; breach and misconfiguration stories involved AWS keys and buckets.

In 2012 Steve explained why he prefers Amazon S3 for archival storage through Jungle Disk: he pays only for what he uses ($0.15 per GB per month plus transit and request fees), the client apps are decoupled from the storage, and tools like an S3 Explorer add-on for Firefox give direct access.

By April 2012 Amazon had dropped S3 upload fees and cut storage to about $0.125 per GB per month; Steve described nightly uploading a compressed, encrypted snapshot image of GRC's server to S3 and praised Amazon's redundancy across data centers.

In 2012 Steve noted Amazon S3 had cut storage to $0.125 per GB per month with free uploads, offered 5GB free for a year, and could lose any two data centers without losing data; Amazon's newly released Cloud Drive desktop app, however, was Java-based.

# Related

* [Cloud and platform monoculture](../concepts/cloud-monoculture.md)
* [Ubiquiti](ubiquiti.md)
* [CloudBerry Backup](cloudberry-backup.md)
* [OneLogin](onelogin.md)

# Mentioned in

* [SN 1048 - Mic-E-Mouse](../sources/sn-1048.md)
* [SN 1057 - GhostPoster](../sources/sn-1057.md)
* [SN 0813 - A Spy in Our Pocket](../sources/sn-0813.md)
* [SN 615 - Legacy's Long Tail](../sources/sn-0615.md)
* [SN 622 - Hack the Vote](../sources/sn-0622.md)
* [SN 624 - Twelve and Counting](../sources/sn-0624.md)
* [SN 625 - Security Politics](../sources/sn-0625.md)
* [SN 0349 - Cloud Solutions](../sources/sn-0349.md)
* [SN 0350 - Q&A #142 / Cloud Security](../sources/sn-0350.md)
* [SN 0351 - Three Hybrid Cloud Solutions](../sources/sn-0351.md)

# Citations

[1] [SN 1048 - Mic-E-Mouse](../sources/sn-1048.md)
[2] [SN 1057 - GhostPoster](../sources/sn-1057.md)
[3] [SN 0813 - A Spy in Our Pocket](../sources/sn-0813.md)
[4] [SN 615 - Legacy's Long Tail](../sources/sn-0615.md)
[5] [SN 622 - Hack the Vote](../sources/sn-0622.md)
[6] [SN 624 - Twelve and Counting](../sources/sn-0624.md)
[7] [SN 625 - Security Politics](../sources/sn-0625.md)
[8] [SN 0349 - Cloud Solutions](../sources/sn-0349.md)
[9] [SN 0350 - Q&A #142 / Cloud Security](../sources/sn-0350.md)
[10] [SN 0351 - Three Hybrid Cloud Solutions](../sources/sn-0351.md)
