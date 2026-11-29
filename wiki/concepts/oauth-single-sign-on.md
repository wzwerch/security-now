---
type: Concept
title: "OAuth single sign-on"
description: "Using one identity provider to sign in elsewhere."
aliases: ["Login with Facebook"]
tags: [authentication]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0913.md, ../sources/sn-0307.md, ../sources/sn-0308.md, ../sources/sn-0310.md, ../sources/sn-0318.md, ../sources/sn-0329.md, ../sources/sn-0331.md, ../sources/sn-0346.md, ../sources/sn-0362.md, ../sources/sn-0368.md, ../sources/sn-0369.md, ../sources/sn-0371.md, ../sources/sn-0373.md, ../sources/sn-0375.md, ../sources/sn-0377.md]
---

# OAuth single sign-on

# Summary

Steve notes single sign-on is inherent credential reuse: stolen Facebook credentials can unlock every service where the user chose Login with Facebook.

In episode 307 (June 2011) Steve placed OpenID single sign-on and OAuth delegated access, along with SAML and User-Managed Access, among the pieces NSTIC and the Kantara Initiative aimed to combine. He noted that Google already acts as an OpenID provider and supports multifactor login.

In July 2011 (episode 308) Steve praised Google's free kit and the open-source PHP package HybridAuth, which let sites accept logins from Google, Facebook, Twitter, Yahoo, LinkedIn, OpenID, PayPal and others via OAuth. He walked through a demo showing Google's consent screen listing exactly what would be shared, and noted OAuth WRAP had fixed earlier OAuth flaws.

In episode 310 (July 2011) a listener worried that OAuth logins invite phishing. Steve explained that real OAuth redirects you over SSL to Google itself, so no other site ever sees your Google password. A site that asks for your Google credentials directly is a social engineering attack, not OAuth. He said he would rather authenticate through PayPal than give his card to an unfamiliar merchant.

In episode 318 (September 2011) a listener worried about apps asking for Twitter or Facebook logins. Steve and Leo explained that with OAuth you should always be sent to the real site over HTTPS to log in, and should never enter those credentials into a third party's page. Both Twitter and Facebook had deprecated other methods.

In December 2011 Steve compared OpenID v2 and OAuth logins through Facebook, Twitter or Google with Mozilla's BrowserID: the former require being known to another service, which learns the sites a user logs in to, while BrowserID uses just an email address. Leo lamented that the market favored Facebook Connect, which TWiT also supported due to user demand.

In December 2011 Leo described a fake Twitter OAuth page that phishes credentials, and Steve showed that bitly, to link a new account, asked Twitter for rights to read his timeline, follow people, update his profile and post tweets, with no way to grant only some of them, which explained a listener's account being altered by a site he authorized.

In 2012 headlines claimed major flaws in single sign-on from Google, Facebook and OpenID. Steve explained that the researchers, who had disclosed in 2011, found implementation errors in first-generation kits, such as relying parties accepting data without verifying its signature, all fixed promptly, and that the underlying protocols were sound.

In 2012 Steve named OAuth sign-ins via Facebook or Twitter as a pet peeve because the requesting site often demands rights such as posting to the user's stream, with no option to authenticate without granting them.

Episode 368 (2012) distinguished OAuth, the use-one-site-to-authenticate-another protocol then controversially at version 2, from OATH, the open authentication initiative behind TOTP, noting a project leader had quit OAuth in disgust over committee design.

In 2012 Steve predicted OAuth sign-in ("log in with Amazon, Facebook, Google or Twitter"), which he encountered on IMDB, would win over OpenID because nothing beats not creating another account. He explained it uses browser redirection to the provider and also grants persistent delegated permissions, as seen in Twitter's list of authorized apps, while the provider learns which sites you visit.

A 2012 listener warned, and Steve agreed it will happen, that because the site you are logging into controls where its "log in with Facebook" button sends you, a malicious site could redirect to a lookalike Facebook, Amazon or Google page and harvest credentials from users who no longer check the URL.

In 2012 a listener proposed that Facebook show photos of the user's friends on its login page to prove authenticity against spoofed OAuth redirects, similar to Bank of America's SiteKey; Steve liked it but doubted one-click redirects can ever be fully safe.

A 2012 listener showed the friend-photos idea cannot authenticate an OAuth provider, because a spoofed page could fetch the same photos from Facebook; Steve suggested logging into Facebook separately first so the redirect needs no credentials, admitting that defeats OAuth's convenience. Leo noted Facebook already uses friend photos to verify users to Facebook.

In November 2012 listeners suggested checking for HTTPS and the right domain, or noticing when LastPass declines to autofill, to catch spoofed OAuth pages; Steve agreed but worried about less savvy users, and explained that security images or phrases cannot help because a spoofing site can relay the user's identifier to the real provider and display its genuine response as a man in the middle.

# Related

* [Credential stuffing and spraying](credential-stuffing.md)

# Mentioned in

* [SN 0913 - A Fowl Incident](../sources/sn-0913.md)
* [SN 0307 - The Future of Identity](../sources/sn-0307.md)
* [SN 0308 - Listener Feedback #121](../sources/sn-0308.md)
* [SN 0310 - Listener Feedback #122](../sources/sn-0310.md)
* [SN 0318 - Listener Feedback #126](../sources/sn-0318.md)
* [SN 0329 - BrowserID](../sources/sn-0329.md)
* [SN 0331 - Mega Security News Update](../sources/sn-0331.md)
* [SN 0346 - Listener Feedback #140](../sources/sn-0346.md)
* [SN 0362 - Listener Feedback #148](../sources/sn-0362.md)
* [SN 0368 - Listener Feedback #150](../sources/sn-0368.md)
* [SN 0369 - Internet Identity Update](../sources/sn-0369.md)
* [SN 0371 - Listener Feedback #151](../sources/sn-0371.md)
* [SN 0373 - Listener Feedback #152](../sources/sn-0373.md)
* [SN 0375 - Listener Feedback #153](../sources/sn-0375.md)
* [SN 0377 - Listener Feedback #154](../sources/sn-0377.md)

# Citations

[1] [SN 0913 - A Fowl Incident](../sources/sn-0913.md)
[2] [SN 0307 - The Future of Identity](../sources/sn-0307.md)
[3] [SN 0308 - Listener Feedback #121](../sources/sn-0308.md)
[4] [SN 0310 - Listener Feedback #122](../sources/sn-0310.md)
[5] [SN 0318 - Listener Feedback #126](../sources/sn-0318.md)
[6] [SN 0329 - BrowserID](../sources/sn-0329.md)
[7] [SN 0331 - Mega Security News Update](../sources/sn-0331.md)
[8] [SN 0346 - Listener Feedback #140](../sources/sn-0346.md)
[9] [SN 0362 - Listener Feedback #148](../sources/sn-0362.md)
[10] [SN 0368 - Listener Feedback #150](../sources/sn-0368.md)
[11] [SN 0369 - Internet Identity Update](../sources/sn-0369.md)
[12] [SN 0371 - Listener Feedback #151](../sources/sn-0371.md)
[13] [SN 0373 - Listener Feedback #152](../sources/sn-0373.md)
[14] [SN 0375 - Listener Feedback #153](../sources/sn-0375.md)
[15] [SN 0377 - Listener Feedback #154](../sources/sn-0377.md)
