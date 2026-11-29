---
type: Entity
title: "Dropbox"
description: "Cloud storage firm that lost 130 GitHub repositories to a CircleCI-themed phishing attack in 2022."
entity_type: organization
tags: [cloud, disclosure, sync]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0896.md, ../sources/sn-0726.md, ../sources/sn-0727.md, ../sources/sn-0656.md, ../sources/sn-0412.md, ../sources/sn-0474.md, ../sources/sn-0477.md, ../sources/sn-1095.md, ../sources/sn-0302.md, ../sources/sn-0306.md, ../sources/sn-0308.md, ../sources/sn-0349.md, ../sources/sn-0350.md, ../sources/sn-0356.md, ../sources/sn-0361.md, ../sources/sn-0363.md, ../sources/sn-0367.md]
---

# Dropbox

# Summary

Attackers captured a developer's GitHub password and hardware-key code; Dropbox rotated credentials the same day and found no customer data accessed. Steve praised the response and urged breach drills.

Steve found Dropbox reliable for syncing working files between two locations, valuing versioning and online-only folders, while noting encryption must be added separately (for example VeraCrypt containers or Boxcryptor).

Pledged no DMCA or legal action for good-faith research and asked for reasonable fix time before publication.

Two-factor bypass via a dot-variant email account.

Said it was not hacked when hundreds of reused credentials appeared on Pastebin, and co-launched Simply Secure with Google.

Nearly 5,000 accounts were breached via a legacy Lenovo ID integration in August 2026 (#1095).

In May 2011 (episode 302) Steve said Dropbox is not PIE-compatible. It encrypts data in transit and at rest, but with keys it holds, so employees or a subpoena could expose users' data.

On June 19, 2011 (episode 306) a Dropbox code update disabled password checking from 1:54 to 5:46 p.m. Pacific, so any password worked. Steve called it the best example yet of why to use Pre-Internet Encryption, pointed users to Dropbox.com/events to review account activity, and mentioned SecretSync for client-side AES-256 encryption of a Dropbox folder.

In July 2011 (episode 308) Steve dissected Dropbox's rewritten terms. A few employees can access user data, Dropbox complies with US legal process and "will remove Dropbox's encryption" before turning files over, it encrypts after upload with keys it manages, retains data as legally required, and does not delete files users have in common. He also explained its cross-user deduplication and the Dropship hack that abused it.

In 2012 Steve noted Dropbox offered 2GB free and $10 per month for 50GB, and that its terms stated it would remove its own encryption and hand file contents to U.S. law enforcement with valid legal process, so it offers no protection to users who need privacy; Leo kept using it for its ubiquitous app support.

In April 2012 Steve confirmed that Dropbox hashes large files in 4MB blocks and uploads only changed blocks, which makes a TrueCrypt container stored in Dropbox practical; add-ons like SecretSync also work with Google Drive.

In 2012 a listener warned that mounting a Dropbox-synced TrueCrypt container on two machines at once could corrupt the file system as each allocates the same sectors; Steve agreed it would be horrific and Leo noted Dropbox creates conflict copies when files diverge.

In July 2012 European Dropbox users received casino spam at addresses used only for Dropbox, alongside a roughly 30-minute outage; Brian Krebs tracked the story while Dropbox said it was investigating.

On July 31, 2012 Dropbox said the spam reaching Dropbox-only addresses came from credentials stolen from other sites, including one reused by an employee whose account held a project document of user email addresses. It promised optional two-factor authentication, suspicious-activity detection and an active-logins page, and forced some password resets, which Leo disputed. A listener also reported a self-signed kitchensink.n0t certificate on dropbox.com.

On August 27, 2012 Dropbox launched two-step verification using a texted code or a TOTP authenticator app on iOS, Android, BlackBerry or Windows Phone, with a QR code or 26-character key for setup and a 16-character emergency backup code. Steve enabled it with Google Authenticator but found the setup UI awkward.

# Related

* [Phishing](../concepts/phishing.md)
* [Adversary-in-the-middle phishing](../concepts/adversary-in-the-middle-phishing.md)
* [GitHub](github.md)
* [File Synchronization](../concepts/file-synchronization.md)
* [Syncthing](syncthing.md)
* [Coordinated disclosure](../concepts/coordinated-disclosure.md)
* [Credential stuffing and spraying](../concepts/credential-stuffing.md)

# Mentioned in

* [SN 0896 - Something for Everyone](../sources/sn-0896.md)
* [SN 0726 - Steve's File Sync Journey](../sources/sn-0726.md)
* [SN 0727 - Black Hat and DEF CON](../sources/sn-0727.md)
* [SN 656 - TLS v1.3](../sources/sn-0656.md)
* [SN 0412 - SSL & Perfect Forward Secrecy](../sources/sn-0412.md)
* [SN 0474 - Listener Feedback #197](../sources/sn-0474.md)
* [SN 0477 - Payment Tokenization](../sources/sn-0477.md)
* [SN 1095 - AI-Driven Expertise Loss](../sources/sn-1095.md)
* [SN 0302 - Listener Feedback #118](../sources/sn-0302.md)
* [SN 0306 - Listener Feedback #120](../sources/sn-0306.md)
* [SN 0308 - Listener Feedback #121](../sources/sn-0308.md)
* [SN 0349 - Cloud Solutions](../sources/sn-0349.md)
* [SN 0350 - Q&A #142 / Cloud Security](../sources/sn-0350.md)
* [SN 0356 - Listener Feedback #145](../sources/sn-0356.md)
* [SN 0361 - Paul Vixie & DNS Changer](../sources/sn-0361.md)
* [SN 0363 - Ali Baba's Cave ... and Zero-Knowledge Interactive Proofs](../sources/sn-0363.md)
* [SN 0367 - What a Busy Week!](../sources/sn-0367.md)

# Citations

[1] [SN 0896 - Something for Everyone](../sources/sn-0896.md)
[2] [SN 0726 - Steve's File Sync Journey](../sources/sn-0726.md)
[3] [SN 0727 - Black Hat and DEF CON](../sources/sn-0727.md)
[4] [SN 656 - TLS v1.3](../sources/sn-0656.md)
[5] [SN 0412 - SSL & Perfect Forward Secrecy](../sources/sn-0412.md)
[6] [SN 0474 - Listener Feedback #197](../sources/sn-0474.md)
[7] [SN 0477 - Payment Tokenization](../sources/sn-0477.md)
[8] [SN 1095 - AI-Driven Expertise Loss](../sources/sn-1095.md)
[9] [SN 0302 - Listener Feedback #118](../sources/sn-0302.md)
[10] [SN 0306 - Listener Feedback #120](../sources/sn-0306.md)
[11] [SN 0308 - Listener Feedback #121](../sources/sn-0308.md)
[12] [SN 0349 - Cloud Solutions](../sources/sn-0349.md)
[13] [SN 0350 - Q&A #142 / Cloud Security](../sources/sn-0350.md)
[14] [SN 0356 - Listener Feedback #145](../sources/sn-0356.md)
[15] [SN 0361 - Paul Vixie & DNS Changer](../sources/sn-0361.md)
[16] [SN 0363 - Ali Baba's Cave ... and Zero-Knowledge Interactive Proofs](../sources/sn-0363.md)
[17] [SN 0367 - What a Busy Week!](../sources/sn-0367.md)
