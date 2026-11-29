---
type: Concept
title: "Trust No One (TNO) encryption"
description: "Design principle that providers cannot read user data."
aliases: ["zero-knowledge storage", "TNO"]
tags: [cloud, encryption, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0734.md, ../sources/sn-0652.md, ../sources/sn-0657.md, ../sources/sn-0507.md, ../sources/sn-0513.md, ../sources/sn-0414.md, ../sources/sn-0417.md, ../sources/sn-0418.md, ../sources/sn-0419.md, ../sources/sn-0447.md, ../sources/sn-0449.md, ../sources/sn-0349.md, ../sources/sn-0350.md, ../sources/sn-0351.md, ../sources/sn-0367.md, ../sources/sn-0380.md, ../sources/sn-0390.md, ../sources/sn-0397.md]
---

# Trust No One (TNO) encryption

# Summary

Steve's criterion for cloud sync: encrypt before upload, keep keys local, support versioning and secure sharing.

ProtonMail and SQRL are examples where recovery is the user's burden.

Steve conceded any cloud service reachable with a human password is below strict 2^256 TNO.

Steve's maxim: do not delegate security because delegates can be compelled.

Price cuts prompted a planned roundup.

Episode 349 (April 2012) surveyed about 20 cloud storage, sync and backup services and judged each by whether it offers Trust No One encryption, where only the user holds the key. Dropbox, Cubby, SkyDrive and SugarSync did not; Carbonite, CrashPlan and Jungle Disk offered it optionally; SpiderOak made it mandatory. Steve noted HIPAA compliance requires TNO-level protection, which should push providers toward it.

In 2012 Steve gave a simple test for TNO cloud storage: decrypted data never leaves the user's machine, only encrypted data does, and the keys never leave the user's control. Backblaze failed it because its servers hold the private key and perform decryption, whereas a TNO design also spares the provider from worrying about rogue employees or subpoenas.

In episode 351 (2012) Steve described "hybrid" cloud solutions: client-side encryption tools such as Cloudfogger, Boxcryptor and Arq that keep a TNO compartment inside feature-rich services like Google Drive, SkyDrive or Dropbox, so users get the provider's features for ordinary files while sensitive files remain pseudorandom noise the provider cannot read, index or copyright-check.

In 2012 Steve reviewed two new TNO tools: AppSense Labs' DataLocker, a tiny undocumented drag-and-drop file encrypter, and Duplicati, a full-featured open-source encrypted cloud backup client he expected might become the podcast's recommended solution.

Episode 380 judged CloudBerry Backup fully TNO-safe: the password never leaves the user's machine and everything is encrypted before upload, so data in the cloud is pseudorandom noise to any provider or authority.

In episode 390 (2013) Steve argued that a browser-based TNO service like Mega can never fully be Trust No One, because the JavaScript doing the encryption is downloaded from the provider each time and could be changed at will; native clients built on Mega's open API would improve matters.

In episode 397 (2013) Steve said the FBI's push for real-time cloud surveillance is the context for deciding how much to pre-encrypt cloud data; he backs up GRC's books nightly to Amazon with Jungle Disk's TNO encryption under a key from his own passwords page.

# Related

* [Sync.com](../entities/sync-com.md)
* [Syncthing](../entities/syncthing.md)
* [Cryptomator](../entities/cryptomator.md)
* [Proton](../entities/proton.md)
* [LastPass](../entities/lastpass.md)
* [End-to-end encryption](end-to-end-encryption.md)

# Mentioned in

* [SN 0734 - The Joy of Sync](../sources/sn-0734.md)
* [SN 652 - WebAssembly](../sources/sn-0652.md)
* [SN 657 - ProtonMail](../sources/sn-0657.md)
* [SN 0507 - Listener Feedback #212](../sources/sn-0507.md)
* [SN 0513 - Listener Feedback #215](../sources/sn-0513.md)
* [SN 0414 - Inflection Points](../sources/sn-0414.md)
* [SN 0417 - Listener Feedback #173](../sources/sn-0417.md)
* [SN 0418 - Considering PGP](../sources/sn-0418.md)
* [SN 0419 - Listener Feedback #174](../sources/sn-0419.md)
* [SN 0447 - iOS Security Part 2](../sources/sn-0447.md)
* [SN 0449 - Listener Feedback #185](../sources/sn-0449.md)
* [SN 0349 - Cloud Solutions](../sources/sn-0349.md)
* [SN 0350 - Q&A #142 / Cloud Security](../sources/sn-0350.md)
* [SN 0351 - Three Hybrid Cloud Solutions](../sources/sn-0351.md)
* [SN 0367 - What a Busy Week!](../sources/sn-0367.md)
* [SN 0380 - DTLS - Datagram Transport Layer Security](../sources/sn-0380.md)
* [SN 0390 - "Mega" Security Update](../sources/sn-0390.md)
* [SN 0397 - Listener Feedback #164](../sources/sn-0397.md)

# Citations

[1] [SN 0734 - The Joy of Sync](../sources/sn-0734.md)
[2] [SN 652 - WebAssembly](../sources/sn-0652.md)
[3] [SN 657 - ProtonMail](../sources/sn-0657.md)
[4] [SN 0507 - Listener Feedback #212](../sources/sn-0507.md)
[5] [SN 0513 - Listener Feedback #215](../sources/sn-0513.md)
[6] [SN 0414 - Inflection Points](../sources/sn-0414.md)
[7] [SN 0417 - Listener Feedback #173](../sources/sn-0417.md)
[8] [SN 0418 - Considering PGP](../sources/sn-0418.md)
[9] [SN 0419 - Listener Feedback #174](../sources/sn-0419.md)
[10] [SN 0447 - iOS Security Part 2](../sources/sn-0447.md)
[11] [SN 0449 - Listener Feedback #185](../sources/sn-0449.md)
[12] [SN 0349 - Cloud Solutions](../sources/sn-0349.md)
[13] [SN 0350 - Q&A #142 / Cloud Security](../sources/sn-0350.md)
[14] [SN 0351 - Three Hybrid Cloud Solutions](../sources/sn-0351.md)
[15] [SN 0367 - What a Busy Week!](../sources/sn-0367.md)
[16] [SN 0380 - DTLS - Datagram Transport Layer Security](../sources/sn-0380.md)
[17] [SN 0390 - "Mega" Security Update](../sources/sn-0390.md)
[18] [SN 0397 - Listener Feedback #164](../sources/sn-0397.md)
