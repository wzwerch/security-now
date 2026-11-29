---
type: Entity
title: "BrowserID"
description: "Mozilla's 2011 decentralized, email-based browser sign-in system using public-key cryptography."
aliases: ["Mozilla Persona"]
entity_type: service
tags: [identity, authentication, mozilla, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0310.md, ../sources/sn-0328.md, ../sources/sn-0329.md]
---

# BrowserID

# Summary

In July 2011 (episode 310) many listeners asked about Mozilla's new BrowserID. Steve said it bases authentication on proving ownership of an email address through an email loop, involves serious crypto, and deserves a full episode.

In November 2011 a listener pointed Steve to Mozilla's BrowserID as superior to OneID: decentralized and not dependent on Mozilla, not informing the identity provider of the sites a user visits, usable immediately and free forever, using crypto cleverly to solve a hard problem. Steve made it the next episode's topic.

Episode 329 (December 2011) explained Mozilla's BrowserID: the user proves control of an email address by clicking an emailed link, the browser's JavaScript generates a key pair kept in HTML5 local storage and obtains a certificate, and sites verify the signed assertion using the public key held by BrowserID.org or by a supporting email provider. It is open source, ran in Safari, Chrome, IE and Firefox, and Mozilla planned to build it into Firefox with the identity shown beside the URL. Steve found it shockingly easy for both users and relying sites, and Leo signed in to the MyFavoriteBeer.org demo live from Chrome.

# Related

* [NSTIC (National Strategy for Trusted Identities in Cyberspace)](../concepts/nstic.md)
* [Mozilla / Firefox](mozilla.md)
* [OneID](oneid.md)

# Mentioned in

* [SN 0310 - Listener Feedback #122](../sources/sn-0310.md)
* [SN 0328 - Listener Feedback #131](../sources/sn-0328.md)
* [SN 0329 - BrowserID](../sources/sn-0329.md)

# Citations

[1] [SN 0310 - Listener Feedback #122](../sources/sn-0310.md)
[2] [SN 0328 - Listener Feedback #131](../sources/sn-0328.md)
[3] [SN 0329 - BrowserID](../sources/sn-0329.md)
