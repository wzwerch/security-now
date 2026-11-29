---
type: Concept
title: "SQL injection"
description: "Smuggling SQL commands via user input."
tags: [appsec]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0928.md, ../sources/sn-0304.md, ../sources/sn-0306.md, ../sources/sn-0335.md, ../sources/sn-0348.md, ../sources/sn-0361.md]
---

# SQL injection

# Summary

Documented in 1998, still behind MOVEit, Equifax and others; Steve blames insecure-by-default database usage.

In episode 304 (June 2011) Steve noted that the attacker behind Sony's 13th breach called SQL injection "standard". SQL mixes commands with data, which makes database-driven sites easy to build but easy to attack unless inputs are sanitized, and canned packages dropped onto servers are often wide open.

In episode 306 (June 2011) a listener asked whether encrypting everything stored in a database prevents SQL injection. Steve said no: injection abuses the SQL commands the server runs on live, decrypted data. Encryption only protects a copied database file.

In January 2012 a mass SQL injection campaign had compromised about 200,000 URLs; Steve explained that database-driven sites assemble pages from queries whose content is itself interpreted, so attackers who learn table and column names can post their own SQL, and that designs which allow everything by default and try to filter misbehavior will always have holes.

In 2012 a web developer reminded Steve that MySQL supports prepared statements that force parameters to be treated strictly as data, but that most developers skip them, along with salting, path checks and input validation, because secure code takes longer; Steve urged managers to give developers that time.

The 2012 Yahoo voice service breach, covered in episode 361, used SQL injection to query a back-end database that held about 450,000 plaintext passwords.

# Related

* [MOVEit Transfer](../entities/moveit.md)
* [OWASP](../entities/owasp.md)

# Mentioned in

* [SN 0928 - The Massive MOVEit Maelstrom](../sources/sn-0928.md)
* [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
* [SN 0306 - Listener Feedback #120](../sources/sn-0306.md)
* [SN 0335 - WiFi Protected (In)Security](../sources/sn-0335.md)
* [SN 0348 - Listener Feedback #141](../sources/sn-0348.md)
* [SN 0361 - Paul Vixie & DNS Changer](../sources/sn-0361.md)

# Citations

[1] [SN 0928 - The Massive MOVEit Maelstrom](../sources/sn-0928.md)
[2] [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
[3] [SN 0306 - Listener Feedback #120](../sources/sn-0306.md)
[4] [SN 0335 - WiFi Protected (In)Security](../sources/sn-0335.md)
[5] [SN 0348 - Listener Feedback #141](../sources/sn-0348.md)
[6] [SN 0361 - Paul Vixie & DNS Changer](../sources/sn-0361.md)
