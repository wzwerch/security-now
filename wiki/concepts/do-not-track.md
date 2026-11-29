---
type: Concept
title: "Do Not Track"
description: "Failed header proposal to opt out of tracking."
aliases: ["DNT"]
tags: [privacy, security, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0950.md, ../sources/sn-0869.md, ../sources/sn-0502.md, ../sources/sn-0520.md, ../sources/sn-0524.md, ../sources/sn-0525.md, ../sources/sn-0300.md, ../sources/sn-0312.md, ../sources/sn-0332.md, ../sources/sn-0342.md, ../sources/sn-0354.md, ../sources/sn-0356.md, ../sources/sn-0357.md, ../sources/sn-0364.md, ../sources/sn-0369.md, ../sources/sn-0370.md, ../sources/sn-0376.md, ../sources/sn-0377.md, ../sources/sn-0378.md, ../sources/sn-0379.md, ../sources/sn-0393.md, ../sources/sn-0394.md, ../sources/sn-0395.md]
---

# Do Not Track

# Summary

A Berlin court ruled LinkedIn must honour DNT; GPC is the successor signal.

Proposed 2009, undermined by the Internet Explorer default and abandoned by W3C in 2019.

Microsoft stopped enabling it by default to meet the W3C user-choice requirement.

EFF, Disconnect and others published a DNT policy in 2015; Steve hopes enforceable DNT could coexist with ad counting.

Episode 300 (May 2011) covered Senator Rockefeller's Do-Not-Track Online Act of 2011. Under it the FTC would write rules and companies would have to honor a consumer's opt-out, which would give the DNT header legal force. Steve and Leo also discussed industry opposition to California's SB 761 opt-out bill and whether such laws would affect simple IP logging such as Podtrac's.

After the KISSmetrics ETag respawning revelation in August 2011 (episode 312), Steve concluded that tracking technology had outrun technical defenses. The only lasting solution would be a Do Not Track header backed by law, with watchdogs like the Berkeley researchers checking compliance.

In December 2011 a listener found his Vodafone router rejected even its default password until he turned off Firefox's Do Not Track setting; Steve said DNT only adds a "DNT: 1" header, so a bug in the router's web server was the likeliest explanation, and noted header order can even identify browser families.

In February 2012 Google announced Do Not Track support, joining Firefox, IE, Safari and Opera, while the Obama administration endorsed it and the main online advertising group said it would comply. Steve called the header a good start even though it only expresses a wish, and predicted browsers would ship it disabled by default.

In May 2012 Twitter began tailoring follow suggestions from browsing data gathered by its embedded buttons, keeping only 10 days of data, letting users uncheck the feature to delete the tracking cookie, and switching it off by default for users sending Do Not Track. The EFF praised it and Steve called it a textbook example that vindicated his support for DNT, wishing for per-site DNT control like NoScript.

In June 2012 Microsoft said Internet Explorer 10 would enable Do Not Track by default, which Steve called huge news.

Within a week of announcing it in June 2012, Microsoft backed off enabling Do Not Track by default in IE10 after advertisers noted that the W3C draft, edited by Peter Eckersley, Tom Lowenthal and Jonathan Mayer, requires explicit user consent before a browser sends any tracking preference; Steve accepted the compromise and expected FTC enforcement once standardized.

In August 2012 Microsoft announced that IE10's express setup would enable the Do Not Track header by default. Steve welcomed it as a win over "the tyranny of the default," noting the tracking industry wanted the W3C spec to require off-by-default so it could ignore IE's header.

In September 2012 Apache's co-founder, a member of the W3C Do Not Track group, committed a change to the Apache web server that strips the DNT header from IE10 requests, arguing IE10's express setup sets it without an explicit user choice. Steve objected to the server altering client headers, while Leo read it as defending the open standard so advertisers cannot dismiss DNT.

In September 2012 Google added Do Not Track to Chrome developer builds for release by year's end, saying it was answering the Obama administration's request to the industry; Chrome had been the last major browser without it.

When IE10 shipped in late October 2012 with Do Not Track on by default, Yahoo joined Apache in saying it would ignore IE10's header as "signal abuse"; Microsoft planned to keep the default for IE10 on Windows 7, and Steve said he was proud of Microsoft for once.

In November 2012 Steve called DNT progress despite skeptics, noting Chrome 23 hides the option and says most sites ignore it, and predicted soft legislation during Obama's second term that would eventually become enforceable.

In November 2012 Steve read Microsoft general counsel Brad Smith's keynote to the 34th International Conference of Data Protection and Privacy Commissioners, which argued privacy now means control rather than secrecy, cited Microsoft research that about 75 to 80 percent of consumers in the US, UK, France and Germany want tracking blocked by default, and listed four needs: a final W3C standard, vendor freedom over defaults, clear disclosure to users, and a consent mechanism for responsible ad networks. The EU Commission backed vendor-chosen defaults with notice at install, and FTC chairman Jon Leibowitz threatened legislation.

Answering a listener who called DNT meaningless in 2012, Steve agreed it is only a signal but said it is the start of a process that will be regulated if industry does not honor it, doubted tracking adds much advertising value, and said he would like to see sites ask DNT users to opt in to tracking.

Episode 393 (2013) distinguished Do Not Track, a request header (Chrome sends 'DNT: 1') that recipients may honor or ignore, from third-party cookie blocking; Steve criticized the Apache web server for stripping the DNT header so applications cannot even see it, predicting that would be reversed.

In March 2013 (episode 394) Senator Jay Rockefeller's bill would have let the FTC enforce Do Not Track requests and limit data collection; the Digital Advertising Alliance said self-regulation was working and the ITIF warned it would hurt ad-supported content. Steve said ads are fine but covertly linking people across sites is not; Leo opposed government deciding business models, and both expected sites to deny service to DNT users. Steve repeated his view that Apache stripping DNT headers is pure political pique.

Episode 395 (2013) reported that Apache disabled by default its config rule that replaced IE10's DNT header with 'unset', after public debate; admins who want it can still uncomment it.

# Related

* [Global Privacy Control](global-privacy-control.md)
* [Tracking protection](tracking-protection.md)
* [Privacy Badger](../entities/privacy-badger.md)
* [Disconnect](../entities/disconnect.md)

# Mentioned in

* [SN 0950 - Leo Turns 67](../sources/sn-0950.md)
* [SN 0869 - Global Privacy Control](../sources/sn-0869.md)
* [SN 0502 - The TrueCrypt Audit](../sources/sn-0502.md)
* [SN 0520 - The Quest for Surfing Safety](../sources/sn-0520.md)
* [SN 0524 - Listener Feedback #218](../sources/sn-0524.md)
* [SN 0525 - Disconnect](../sources/sn-0525.md)
* [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
* [SN 0312 - Listener Feedback #123](../sources/sn-0312.md)
* [SN 0332 - Listener Feedback #133](../sources/sn-0332.md)
* [SN 0342 - Listener Feedback #138](../sources/sn-0342.md)
* [SN 0354 - Listener Feedback #144](../sources/sn-0354.md)
* [SN 0356 - Listener Feedback #145](../sources/sn-0356.md)
* [SN 0357 - Flame On!](../sources/sn-0357.md)
* [SN 0364 - Mat Honan's Weekend](../sources/sn-0364.md)
* [SN 0369 - Internet Identity Update](../sources/sn-0369.md)
* [SN 0370 - Mark Russinovich & Other News](../sources/sn-0370.md)
* [SN 0376 - Fully Homomorphic Encryption (FHE)](../sources/sn-0376.md)
* [SN 0377 - Listener Feedback #154](../sources/sn-0377.md)
* [SN 0378 - Microsoft: Security, Privacy & DNT](../sources/sn-0378.md)
* [SN 0379 - Listener Feedback #155](../sources/sn-0379.md)
* [SN 0393 - Listener Feedback #162](../sources/sn-0393.md)
* [SN 0394 - Tor 2.0 with Hidden Services](../sources/sn-0394.md)
* [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)

# Citations

[1] [SN 0950 - Leo Turns 67](../sources/sn-0950.md)
[2] [SN 0869 - Global Privacy Control](../sources/sn-0869.md)
[3] [SN 0502 - The TrueCrypt Audit](../sources/sn-0502.md)
[4] [SN 0520 - The Quest for Surfing Safety](../sources/sn-0520.md)
[5] [SN 0524 - Listener Feedback #218](../sources/sn-0524.md)
[6] [SN 0525 - Disconnect](../sources/sn-0525.md)
[7] [SN 0300 - Listener Feedback #117](../sources/sn-0300.md)
[8] [SN 0312 - Listener Feedback #123](../sources/sn-0312.md)
[9] [SN 0332 - Listener Feedback #133](../sources/sn-0332.md)
[10] [SN 0342 - Listener Feedback #138](../sources/sn-0342.md)
[11] [SN 0354 - Listener Feedback #144](../sources/sn-0354.md)
[12] [SN 0356 - Listener Feedback #145](../sources/sn-0356.md)
[13] [SN 0357 - Flame On!](../sources/sn-0357.md)
[14] [SN 0364 - Mat Honan's Weekend](../sources/sn-0364.md)
[15] [SN 0369 - Internet Identity Update](../sources/sn-0369.md)
[16] [SN 0370 - Mark Russinovich & Other News](../sources/sn-0370.md)
[17] [SN 0376 - Fully Homomorphic Encryption (FHE)](../sources/sn-0376.md)
[18] [SN 0377 - Listener Feedback #154](../sources/sn-0377.md)
[19] [SN 0378 - Microsoft: Security, Privacy & DNT](../sources/sn-0378.md)
[20] [SN 0379 - Listener Feedback #155](../sources/sn-0379.md)
[21] [SN 0393 - Listener Feedback #162](../sources/sn-0393.md)
[22] [SN 0394 - Tor 2.0 with Hidden Services](../sources/sn-0394.md)
[23] [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)
