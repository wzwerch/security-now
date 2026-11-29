---
type: Concept
title: "Data URI phishing"
description: "Embedding a complete phishing page in a data: URL so no hosting server is needed."
aliases: ["data: URL phishing"]
tags: [phishing, browsers, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0368.md]
---

# Data URI phishing

# Summary

A 2012 paper showed that an RFC 2397 data: URL can carry an entire base64-encoded phishing page, including scripts, so a shortened link delivers a fake login page with no hosting server. Steve noted Firefox and Opera render it fully, Safari did so without warning in Leo's test, Chrome shows a warning that can be clicked through, and IE limits the data length.

# Related

* [Phishing](phishing.md)

# Mentioned in

* [SN 0368 - Listener Feedback #150](../sources/sn-0368.md)

# Citations

[1] [SN 0368 - Listener Feedback #150](../sources/sn-0368.md)
