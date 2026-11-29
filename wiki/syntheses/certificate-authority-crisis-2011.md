---
type: Synthesis
title: "Certificate authority crisis (2011)"
description: "The 2011 run of CA failures and proposed fixes, from Comodo and DigiNotar to Convergence and BEAST."
tags: [certificates, tls, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0316.md, ../sources/sn-0317.md, ../sources/sn-0318.md, ../sources/sn-0319.md, ../sources/sn-0320.md, ../sources/sn-0321.md, ../sources/sn-0325.md, ../sources/sn-0326.md]
---

# Certificate authority crisis (2011)

# Overview

The 2011 run of CA failures and proposed fixes, from Comodo and DigiNotar to Convergence and BEAST.

# Timeline

* **#316 (2011-09-01)** — A fraudulent DigiNotar-signed *.google.com certificate surfaces, and Microsoft, Chrome (257 blacklisted serials) and Firefox revoke trust in DigiNotar while Apple stays silent. ([source](../sources/sn-0316.md))
* **#317 (2011-09-08)** — Fox-IT finds that 534 fraudulent DigiNotar certificates were issued during a silent six-week breach and used against about 300,000 Iranian IPs. The Comodo attacker claims credit and names GlobalSign, which halts issuance, and Mozilla and Microsoft fully distrust DigiNotar while Apple stays silent. ([source](../sources/sn-0317.md))
* **#318 (2011-09-15)** — Apple finally removes DigiNotar trust from Mac OS X, iOS stays unpatched, and GlobalSign confirms only a web server breach. ([source](../sources/sn-0318.md))
* **#319 (2011-09-22)** — DigiNotar goes bankrupt, BEAST is previewed, and Steve presents Perspectives and Moxie Marlinspike's Convergence as notary-based alternatives to CA trust. ([source](../sources/sn-0319.md))
* **#320 (2011-09-29)** — The Chrome team explains why it will not build Convergence into Chrome, and Steve outlines the privacy and corporate-network limits of notary-based certificate checking. ([source](../sources/sn-0320.md))
* **#321 (2011-10-06)** — Steve explains the BEAST attack on SSL 3.0/TLS 1.0 CBC cipher suites and the push to deploy TLS 1.1. ([source](../sources/sn-0321.md))
* **#325 (2011-11-03)** — The EFF's SSL Observatory finds four certificate authorities revoked certificates for CA compromise within four months, and DigiNotar is bankrupt. ([source](../sources/sn-0325.md))
* **#326 (2011-11-10)** — Browsers remove a Malaysian intermediate CA signed by Entrust for issuing weak certificates, and KPN halts issuance after finding compromised servers. ([source](../sources/sn-0326.md))

# Related

* [DigiNotar](../entities/diginotar.md)
* [Comodo](../entities/comodo.md)
* [GlobalSign](../entities/globalsign.md)
* [Convergence](../entities/convergence.md)
* [BEAST attack](../concepts/beast-attack.md)
* [Root certificate authority risk](../concepts/root-certificate-authority.md)
* [SSL Observatory](../entities/ssl-observatory.md)
* [KPN](../entities/kpn.md)
* [Intermediate CA interception risk](../concepts/intermediate-ca-abuse.md)

# Citations

[1] [SN 0316 - Listener Feedback #125](../sources/sn-0316.md)
[2] [SN 0317 - TCP Part 1 - Getting Connected](../sources/sn-0317.md)
[3] [SN 0318 - Listener Feedback #126](../sources/sn-0318.md)
[4] [SN 0319 - CA Trust - Time to Change It?](../sources/sn-0319.md)
[5] [SN 0320 - Listener Feedback #127](../sources/sn-0320.md)
[6] [SN 0321 - The Beauty of B.E.A.S.T.](../sources/sn-0321.md)
[7] [SN 0325 - TCP Pt. 3 - Necessary Refinements](../sources/sn-0325.md)
[8] [SN 0326 - Listener Feedback #130](../sources/sn-0326.md)
