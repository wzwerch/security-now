---
type: Concept
title: "Pre-Internet encryption"
description: "Encrypting data locally before it leaves your machine."
tags: [security-now, tno]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0402.md, ../sources/sn-0409.md, ../sources/sn-0411.md, ../sources/sn-0413.md, ../sources/sn-0300.md, ../sources/sn-0302.md, ../sources/sn-0304.md, ../sources/sn-0306.md, ../sources/sn-0349.md, ../sources/sn-0365.md]
---

# Pre-Internet encryption

# Summary

Steve's repeated rule: cloud services only see noise; applied to GPG, Jungle Disk and BitTorrent Sync.

The idea started in episode 300 (May 2011) as "Pre-Egression Encryption" (PEE). Researchers had shown that many file-hosting sites used guessable URLs and that private files were being harvested, so Steve's advice was to encrypt files before uploading them and send the passphrase through a separate channel.

In episode 302 (May 2011) a listener's suggestion renamed Steve's "Pre-Egression Encryption" to PIE, Pre-Internet Encryption. Steve said Jungle Disk with a user-set key and LastPass qualify. Dropbox does not, because it encrypts with keys it holds and could decrypt under subpoena.

In episode 304 (June 2011) a listener offered a mnemonic for PIE: "PIE in the sky", meaning encrypt before you send anything to the cloud.

After Dropbox's four-hour authentication bug in June 2011 (episode 306), Steve said anyone who had stored only pre-encrypted files would have lost nothing. He pointed to SecretSync, which encrypts a dedicated folder with AES-256 before Dropbox syncs it.

In 2012 Steve said that if his data goes to the cloud it must be encrypted before it leaves his machine, citing Jungle Disk, which encrypts locally with the user's password, and add-ons such as SecretSync for Dropbox and CompletelyPrivateFiles for Box.net that bolt pre-Internet encryption onto services lacking it.

Asked in 2012 whether Pre-Internet Encryption can be done in JavaScript, Steve pointed to LastPass, which encrypts in the browser and stores only an encrypted blob in the cloud, but noted JavaScript's sandbox prevents it from encrypting arbitrary local files.

# Mentioned in

* [SN 0402 - BitTorrent Sync](../sources/sn-0402.md)
* [SN 0409 - Listener Feedback #170](../sources/sn-0409.md)
* [SN 0411 - Listener Feedback #171](../sources/sn-0411.md)
* [SN 0413 - How Much Tinfoil?](../sources/sn-0413.md)
* [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
* [SN 0302 - Listener Feedback #118](../sources/sn-0302.md)
* [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
* [SN 0306 - Listener Feedback #120](../sources/sn-0306.md)
* [SN 0349 - Cloud Solutions](../sources/sn-0349.md)
* [SN 0365 - Listener Feedback #149](../sources/sn-0365.md)

# Citations

[1] [SN 0402 - BitTorrent Sync](../sources/sn-0402.md)
[2] [SN 0409 - Listener Feedback #170](../sources/sn-0409.md)
[3] [SN 0411 - Listener Feedback #171](../sources/sn-0411.md)
[4] [SN 0413 - How Much Tinfoil?](../sources/sn-0413.md)
[5] [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
[6] [SN 0302 - Listener Feedback #118](../sources/sn-0302.md)
[7] [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
[8] [SN 0306 - Listener Feedback #120](../sources/sn-0306.md)
[9] [SN 0349 - Cloud Solutions](../sources/sn-0349.md)
[10] [SN 0365 - Listener Feedback #149](../sources/sn-0365.md)
