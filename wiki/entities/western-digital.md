---
type: Entity
title: "Western Digital"
description: "Storage vendor whose My Book Live and My Cloud OS 3 NAS devices were attacked in 2021."
aliases: ["WD"]
entity_type: organization
tags: [end-of-life, nas]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0825.md, ../sources/sn-0826.md, ../sources/sn-0645.md, ../sources/sn-0682.md, ../sources/sn-0384.md, ../sources/sn-0387.md]
---

# Western Digital

# Summary

WD's My Book Live NAS line, last updated in 2015, was hit by mass remote factory resets in June 2021 after a 2018 command-injection flaw and an unauthenticated reset endpoint were exploited. WD promised free data recovery and trade-ins. Its My Cloud OS 3 devices also carry unsupported, exploitable flaws.

Ten My Cloud models had hard-coded credentials, an upload flaw and CSRF; fixed in firmware late 2017, with a Metasploit module available.

Securify reported a trivial My Cloud login bypass in April 2017 that WD ignored; after public disclosure in September 2018 WD shipped firmware within about three days.

In Steve's 1990 talk replayed in episode 384, Western Digital's 1002-WX1 family of controllers for IBM-compatible clones defaulted to a 3:1 interleave to beat IBM's 6:1, but on many machines this was one sector too tight, forcing a full revolution per sector; Steve measured 17 revolutions per track until he reformatted at 4:1.

Episode 387 (2013) discussed Western Digital's patented helium-filled hard drives, developed by Hitachi: helium's much lower density cuts the drag that consumes much of a drive's power and lets heads fly closer and faster, raising density.

# Related

* [Exposed management interfaces](../concepts/exposed-management-interfaces.md)
* [End-of-support devices on the internet](../concepts/end-of-support-iot.md)
* [Hardcoded credentials](../concepts/hardcoded-credentials.md)
* [Coordinated disclosure](../concepts/coordinated-disclosure.md)

# Mentioned in

* [SN 0825 - Halfway Through 2021](../sources/sn-0825.md)
* [SN 0826 - The Kaseya Saga](../sources/sn-0826.md)
* [SN 645 - The Speculation Meltdown](../sources/sn-0645.md)
* [SN 682 - SNI Encryption](../sources/sn-0682.md)
* [SN 0384 - Once Upon a Time](../sources/sn-0384.md)
* [SN 0387 - Listener Feedback #159](../sources/sn-0387.md)

# Citations

[1] [SN 0825 - Halfway Through 2021](../sources/sn-0825.md)
[2] [SN 0826 - The Kaseya Saga](../sources/sn-0826.md)
[3] [SN 645 - The Speculation Meltdown](../sources/sn-0645.md)
[4] [SN 682 - SNI Encryption](../sources/sn-0682.md)
[5] [SN 0384 - Once Upon a Time](../sources/sn-0384.md)
[6] [SN 0387 - Listener Feedback #159](../sources/sn-0387.md)
