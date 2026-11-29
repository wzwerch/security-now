---
type: Concept
title: "Session cookies"
description: "Browser tokens that keep a user logged in."
aliases: ["browser cookies"]
tags: [web]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-1021.md, ../sources/sn-1023.md, ../sources/sn-1024.md, ../sources/sn-0340.md, ../sources/sn-0360.md, ../sources/sn-0362.md, ../sources/sn-0386.md]
---

# Session cookies

# Summary

Invented at Netscape in 1994; persistent versus session-only cookies explain Trust this computer prompts (SN 1023, 1024).

In episode 340 Steve answered a listener who could bookmark an admin page and skip its login: properly built sites check for a valid, unexpired session cookie on every request to a protected area, revoke it on logout, and deliver it only over SSL so that tools like Firesheep cannot steal it.

Episode 360 (2012) revealed that since Firefox 4 session cookies, including SSL logins, survive a browser restart through session restore (a crash-recovery feature), and Chrome behaves similarly while IE forgets them. Steve set browser.sessionstore.privacy_level to 2 in about:config to restore the traditional behavior.

Following up in 2012, Steve agreed with a web developer that because Chrome, Firefox and Safari now keep session cookies across restarts and suspended apps, servers must expire sessions after inactivity; GRC's own customer-service back end embeds a timestamp and requires re-login after an hour.

Episode 386 (2013) explained that because browsers return cookies by domain with every request, any request for an image or button from a social site carries the user's session cookie, even an expired one that still identifies them; this enables both cross-site tracking by Facebook and session hijacking when the request travels over plain HTTP.

# Related

* [Device Bound Session Credentials](device-bound-session-credentials.md)

# Mentioned in

* [SN 1021 - Device Bound Session Credentials](../sources/sn-1021.md)
* [SN 1023 - Preventing Windows Sandbox Abuse](../sources/sn-1023.md)
* [SN 1024 - Don't Blame Signal](../sources/sn-1024.md)
* [SN 0340 - Listener Feedback #137](../sources/sn-0340.md)
* [SN 0360 - Listener Feedback #147](../sources/sn-0360.md)
* [SN 0362 - Listener Feedback #148](../sources/sn-0362.md)
* [SN 0386 - Disconnect WidgetJacking](../sources/sn-0386.md)

# Citations

[1] [SN 1021 - Device Bound Session Credentials](../sources/sn-1021.md)
[2] [SN 1023 - Preventing Windows Sandbox Abuse](../sources/sn-1023.md)
[3] [SN 1024 - Don't Blame Signal](../sources/sn-1024.md)
[4] [SN 0340 - Listener Feedback #137](../sources/sn-0340.md)
[5] [SN 0360 - Listener Feedback #147](../sources/sn-0360.md)
[6] [SN 0362 - Listener Feedback #148](../sources/sn-0362.md)
[7] [SN 0386 - Disconnect WidgetJacking](../sources/sn-0386.md)
