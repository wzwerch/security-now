---
type: Entity
title: "Ruby on Rails"
description: "Web application framework for the Ruby language, hit by critical parameter-parsing flaws in 2013."
aliases: ["Rails", "RoR"]
entity_type: software
tags: [web, frameworks, security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0386.md]
---

# Ruby on Rails

# Summary

In January 2013 (episode 386) Rails contributor Aaron Patterson disclosed two extremely critical flaws present in all versions since 2.0, six years old: the parameter parser would cast user-supplied XML into Symbols and parse YAML, letting attackers bypass authentication, inject SQL, execute arbitrary code or cause denial of service. Versions 3.2.11, 3.1.10, 3.0.19 and 2.3.15 fixed them; otherwise XML parsing or Symbol and YAML support had to be disabled. Leo noted the bug is in the framework, not the Ruby language.

# Related

* [Insecure deserialization](../concepts/deserialization-vulnerabilities.md)

# Mentioned in

* [SN 0386 - Disconnect WidgetJacking](../sources/sn-0386.md)

# Citations

[1] [SN 0386 - Disconnect WidgetJacking](../sources/sn-0386.md)
