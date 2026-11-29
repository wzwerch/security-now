---
type: Concept
title: "Corporate TLS interception"
description: "Proxies decrypting HTTPS with a pushed root certificate."
tags: [security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0503.md, ../sources/sn-0507.md, ../sources/sn-0484.md, ../sources/sn-0489.md, ../sources/sn-0496.md, ../sources/sn-0499.md, ../sources/sn-0338.md, ../sources/sn-0381.md, ../sources/sn-0383.md, ../sources/sn-0385.md, ../sources/sn-0389.md, ../sources/sn-0398.md, ../sources/sn-0399.md]
---

# Corporate TLS interception

# Summary

Group policy can install the proxy root; Firefox's own store and EV pinning reveal it.

Used by employers and antivirus; detectable with GRC's fingerprint page; a shared private key as in Komodia or a rogue certificate like Gogo's makes it dangerous, and Steve prefers to avoid it unless needed.

In February 2012 a listener saw LastPass warn that a certificate came from his school, revealing an SSL-intercepting gateway; Steve explained that such a proxy sees every password typed into ordinary sites, but LastPass hashes the master password in the browser before sending it, so the proxy could at most impersonate the user rather than decrypt the vault. Leo noted employers commonly do this and courts have upheld it.

In episode 381 (2012) Steve explained how to check for employer SSL interception: open an HTTPS site such as Google, confirm the connection is secure, view the certificate chain, and make sure it ends at a public certificate authority rather than a root installed by the company to sign on-the-fly fake certificates.

Follow-ups in episode 383 (2012): a listener asked whether a company could install its own root named after a commercial CA so the chain looks normal, which Steve could not rule out; another reported Chrome warning him that a Sydney museum's Wi-Fi was intercepting SSL to Gmail, presumably for content filtering, which Steve credited to Chrome's knowledge of Google's own certificates.

In episode 385 (2013) a listener pointed out that a company owning the machine could replace the entire root store with look-alike CAs, generate matching fake chains, or even hook the browser UI to show HTTPS over HTTP; Steve agreed that someone else's computer is an unreliable platform for privacy, and Leo noted courts allow such monitoring. Listeners also showed that the Sydney museum case was most likely a terms-of-service captive portal rather than filtering.

In episode 389 (2013) Steve explained that a corporate interception proxy probably also requires a client certificate to identify the user, so bringing in another computer or browser would simply be refused until IT installed both the client certificate and the fraudulent CA; he also announced GRC's fingerprint page for checking for interception.

In episode 398 (2013) Steve cited an SSL-inspecting appliance vendor that had just removed an 'LGBT filtering' option after complaints, and Microsoft Forefront Threat Management Gateway's HTTPS inspection setting, which warns of possible legal implications, as signs of how common interception had become, launching GRC Fingerprints to detect it.

In episode 399 (2013) a listener argued employees shouldn't need to evade lawful workplace monitoring; Steve agreed employers may filter HTTPS for malware and liability, said his Fingerprints tool only informs users, and suggested monitored machines carry a permanent visible notice; Leo said employees should assume they are monitored.

# Related

* [Certificate pinning](certificate-pinning.md)
* [Komodia](../entities/komodia.md)
* [Gogo](../entities/gogo.md)
* [Antivirus TLS interception](antivirus-tls-interception.md)

# Mentioned in

* [SN 503 - Listener Feedback #210](../sources/sn-0503.md)
* [SN 0507 - Listener Feedback #212](../sources/sn-0507.md)
* [SN 0484 - Listener Feedback #202](../sources/sn-0484.md)
* [SN 0489 - Listener Feedback #204](../sources/sn-0489.md)
* [SN 0496 - Listener Feedback #207](../sources/sn-0496.md)
* [SN 0499 - Listener Feedback #208](../sources/sn-0499.md)
* [SN 0338 - Listener Feedback #136](../sources/sn-0338.md)
* [SN 0381 - Listener Feedback #156](../sources/sn-0381.md)
* [SN 0383 - Listener Feedback #157](../sources/sn-0383.md)
* [SN 0385 - Listener Feedback #158](../sources/sn-0385.md)
* [SN 0389 - Listener Feedback #160](../sources/sn-0389.md)
* [SN 0398 - Distributed Hash Tables](../sources/sn-0398.md)
* [SN 0399 - Listener Feedback #165](../sources/sn-0399.md)

# Citations

[1] [SN 503 - Listener Feedback #210](../sources/sn-0503.md)
[2] [SN 0507 - Listener Feedback #212](../sources/sn-0507.md)
[3] [SN 0484 - Listener Feedback #202](../sources/sn-0484.md)
[4] [SN 0489 - Listener Feedback #204](../sources/sn-0489.md)
[5] [SN 0496 - Listener Feedback #207](../sources/sn-0496.md)
[6] [SN 0499 - Listener Feedback #208](../sources/sn-0499.md)
[7] [SN 0338 - Listener Feedback #136](../sources/sn-0338.md)
[8] [SN 0381 - Listener Feedback #156](../sources/sn-0381.md)
[9] [SN 0383 - Listener Feedback #157](../sources/sn-0383.md)
[10] [SN 0385 - Listener Feedback #158](../sources/sn-0385.md)
[11] [SN 0389 - Listener Feedback #160](../sources/sn-0389.md)
[12] [SN 0398 - Distributed Hash Tables](../sources/sn-0398.md)
[13] [SN 0399 - Listener Feedback #165](../sources/sn-0399.md)
