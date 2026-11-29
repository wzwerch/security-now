---
type: Concept
title: "Zero-knowledge proof"
description: "Proving a statement true while revealing nothing else."
aliases: ["ZKP"]
tags: [cryptography]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-1034.md, ../sources/sn-1036.md, ../sources/sn-0336.md, ../sources/sn-0337.md, ../sources/sn-0363.md]
---

# Zero-knowledge proof

# Summary

Explained with Wally, locked ballot boxes and Ali Baba's cave; properties are completeness, soundness and zero knowledge. Relevant to age verification.

Steve explained in feedback why simply hashing purchase quantities fails because the small input space allows brute force, motivating the locked-box protocol he described earlier.

In January 2012 Steve explained that WPS tries to implement a mutual zero-knowledge proof: the client proves it knows the access point's PIN while the access point simultaneously proves it knows its own PIN, so a rogue access point cannot impersonate the real one, all without revealing the PIN; he scheduled a full episode on it.

In January 2012 Steve walked through the commitment technique behind WPS's attempt at a zero-knowledge proof: each party hashes the shared PIN together with its own 128-bit random nonce (salt), sends the hash as a commitment, then reveals the nonce so the other can recompute and verify the hash, proving knowledge of the PIN without transmitting it. He noted that with a low-entropy secret the transcript still enables an offline brute force. (Steve corrected this in episode 338: a Diffie-Hellman key agreement precedes the exchange, so passive eavesdroppers cannot crack a captured pairing, though active attacks remain possible.)

Episode 363 (August 2012) explained zero-knowledge interactive proofs with Peggy the prover and Victor the verifier and the three formal properties: completeness, soundness and zero knowledge, under which the verifier cannot later prove the fact to anyone else. Steve retold the Ali Baba's Cave story from "How to Explain Zero-Knowledge Protocols to Your Children": a researcher proves he knows the magic words by exiting whichever passage a coin toss picks 40 times, while an edited impostor tape is indistinguishable, showing the proof conveys no knowledge.

# Related

* [Online age verification](age-verification.md)

# Mentioned in

* [SN 1034 - Introduction to Zero-Knowledge Proofs](../sources/sn-1034.md)
* [SN 1036 - Inside the SharePoint 0-day RCE](../sources/sn-1036.md)
* [SN 0336 - Listener Feedback #135](../sources/sn-0336.md)
* [SN 0337 - WPS: A Troubled Protocol](../sources/sn-0337.md)
* [SN 0363 - Ali Baba's Cave ... and Zero-Knowledge Interactive Proofs](../sources/sn-0363.md)

# Citations

[1] [SN 1034 - Introduction to Zero-Knowledge Proofs](../sources/sn-1034.md)
[2] [SN 1036 - Inside the SharePoint 0-day RCE](../sources/sn-1036.md)
[3] [SN 0336 - Listener Feedback #135](../sources/sn-0336.md)
[4] [SN 0337 - WPS: A Troubled Protocol](../sources/sn-0337.md)
[5] [SN 0363 - Ali Baba's Cave ... and Zero-Knowledge Interactive Proofs](../sources/sn-0363.md)
