---
type: Concept
title: "Hardware security module"
description: "Tamper-resistant device that signs with keys it never reveals."
aliases: ["HSM"]
tags: [security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0939.md, ../sources/sn-0940.md, ../sources/sn-0510.md, ../sources/sn-0359.md]
---

# Hardware security module

# Summary

Steve explains his USB code-signing HSM in episode 940 and argues Microsoft's Storm-0558 key loss would not have occurred had the key stayed in an HSM.

Steve describes Project Vault as a portable HSM.

In 2012 Steve described hardware security modules as the industry's answer to untrustworthy PCs, moving keys into a black box that performs crypto operations; the PKCS#1 v1.5 padding oracle research targeted inexpensive token-class devices rather than costly enterprise HSMs, and one product tested was still in debug mode, dumping a log of its operations.

# Related

* [Storm-0558](../entities/storm-0558.md)
* [Code signing](code-signing.md)
* [Project Vault](../entities/project-vault.md)

# Mentioned in

* [SN 0939 - LastMess](../sources/sn-0939.md)
* [SN 0940 - When Hashes Collide](../sources/sn-0940.md)
* [SN 0510 - Listener Feedback #213](../sources/sn-0510.md)
* [SN 0359 - Coddling Our Buffers](../sources/sn-0359.md)

# Citations

[1] [SN 0939 - LastMess](../sources/sn-0939.md)
[2] [SN 0940 - When Hashes Collide](../sources/sn-0940.md)
[3] [SN 0510 - Listener Feedback #213](../sources/sn-0510.md)
[4] [SN 0359 - Coddling Our Buffers](../sources/sn-0359.md)
