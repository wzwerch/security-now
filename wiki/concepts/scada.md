---
type: Concept
title: "SCADA"
description: "Supervisory control and data acquisition systems that run industrial processes and utilities, and their security."
aliases: ["Industrial control systems", "ICS", "SCADA and industrial control system security", "ICS security", "Supervisory Control and Data Acquisition"]
tags: [ics, critical-infrastructure, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0328.md, ../sources/sn-0329.md, ../sources/sn-0380.md, ../sources/sn-0387.md]
---

# SCADA

# Summary

In November 2011 reports claimed an Illinois water district's SCADA system had been hacked from Russian IP addresses, with months of outages that left a critical pump without supervisory control until it burned out; DHS's ICS-CERT and the FBI emphatically said there was no evidence of intrusion, and Steve did not know what to believe. He confirmed that some SCADA systems ship with three-character passwords such as "100" that are never changed.

In December 2011 the Illinois water utility hack story collapsed: the Russian IP address in the logs belonged to a legitimate contractor who was traveling in Russia, and Steve said the industry should wait for the facts next time.

In November 2012 (episode 380) Steve described 'open season' on SCADA software: ReVuln showed zero-days in Siemens, GE and Schneider Electric applications, and an Exodus Intelligence researcher found more than 20 flaws in a few hours. Steve argued that software written before networking and security mattered cannot be made secure retroactively, and praised hardware-enforced one-way fiber links (a listener's company's DualDiode) that allow monitoring without any reverse control path.

In January 2013 (episode 387) ICS-CERT, the DHS Industrial Control Systems Cyber Emergency Response Team, reported USB-borne malware at two US power generation facilities: sophisticated malware on two engineering workstations critical to the control environment, and a turbine control system infected by a technician's USB drive that delayed a plant's restart by three weeks. Steve mocked the advice to clean USB devices before each use and recalled that Stuxnet crossed the air gap the same way.

# Related

* [Stuxnet](../entities/stuxnet.md)
* [Default credentials](default-credentials.md)
* [Exodus Intelligence](../entities/exodus-intelligence.md)

# Mentioned in

* [SN 0328 - Listener Feedback #131](../sources/sn-0328.md)
* [SN 0329 - BrowserID](../sources/sn-0329.md)
* [SN 0380 - DTLS - Datagram Transport Layer Security](../sources/sn-0380.md)
* [SN 0387 - Listener Feedback #159](../sources/sn-0387.md)

# Citations

[1] [SN 0328 - Listener Feedback #131](../sources/sn-0328.md)
[2] [SN 0329 - BrowserID](../sources/sn-0329.md)
[3] [SN 0380 - DTLS - Datagram Transport Layer Security](../sources/sn-0380.md)
[4] [SN 0387 - Listener Feedback #159](../sources/sn-0387.md)
