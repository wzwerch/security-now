---
type: Entity
title: "MySQL"
description: "Widely used open source relational database server."
aliases: ["MariaDB"]
entity_type: software
tags: [database, software, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0357.md, ../sources/sn-0358.md]
---

# MySQL

# Summary

In June 2012 HD Moore described CVE-2012-2122 in MySQL and MariaDB: on some platforms and compiler optimizations memcmp returned values outside the expected signed-char range, so about one in 256 authentication attempts succeeded with any password, giving root via a bash one-liner; a Metasploit module soon dumped password hashes for later use. Moore counted about 1.74 million MySQL servers exposed to the Internet, which Steve called indefensible.

In June 2012 Steve corrected the record on CVE-2012-2122: the C memcmp function was fine; MySQL's own code coerced memcmp's integer return value to a byte, discarding the more significant bytes, so one comparison in 256 falsely matched.

# Related

* [HD Moore](hd-moore.md)
* [Metasploit](metasploit.md)

# Mentioned in

* [SN 0357 - Flame On!](../sources/sn-0357.md)
* [SN 0358 - Listener Feedback #146](../sources/sn-0358.md)

# Citations

[1] [SN 0357 - Flame On!](../sources/sn-0357.md)
[2] [SN 0358 - Listener Feedback #146](../sources/sn-0358.md)
