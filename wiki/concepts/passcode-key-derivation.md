---
type: Concept
title: "Passcode key derivation"
description: "iOS entangles the passcode with a device key and iterates so each guess takes about 80 ms."
tags: [ios]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0548.md, ../sources/sn-0549.md, ../sources/sn-0347.md, ../sources/sn-0349.md]
---

# Passcode key derivation

# Summary

Long passcodes make brute force impractical even without the software delays and wipe the FBI asked Apple to remove.

Episode 347 (2012) calculated that because iOS key derivation allows only about four passcode guesses per second, a four-digit code can be exhausted in about 42 minutes by forensic tools that bypass the 10-failure wipe, while six characters from a full alphabet would take decades; Steve recommended disabling the simple passcode and using the Password Haystacks approach.

Asked in 2012 why switching to an alphanumeric iOS passcode was instant, Steve explained that the passcode does not encrypt the file system directly; it encrypts a long random file system key, so only that small wrapped key changes, the same indirection used by encrypted hard drives.

# Related

* [Apple Secure Enclave](../entities/apple-secure-enclave.md)
* [Apple](../entities/apple.md)

# Mentioned in

* [SN 0548 - DDoS Attack Mitigation](../sources/sn-0548.md)
* [SN 0549 - Listener Feedback #229](../sources/sn-0549.md)
* [SN 0347 - iOS Password Mis-Managers](../sources/sn-0347.md)
* [SN 0349 - Cloud Solutions](../sources/sn-0349.md)

# Citations

[1] [SN 0548 - DDoS Attack Mitigation](../sources/sn-0548.md)
[2] [SN 0549 - Listener Feedback #229](../sources/sn-0549.md)
[3] [SN 0347 - iOS Password Mis-Managers](../sources/sn-0347.md)
[4] [SN 0349 - Cloud Solutions](../sources/sn-0349.md)
