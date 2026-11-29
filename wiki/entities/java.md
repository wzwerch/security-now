---
type: Entity
title: "Java"
description: "Oracle Java runtime and browser plug-in."
entity_type: software
tags: [security-now]
timestamp: 2026-11-29T00:00:00Z
domain: [security]
status: active
sources: [../sources/sn-0414.md, ../sources/sn-0420.md, ../sources/sn-0422.md, ../sources/sn-0426.md, ../sources/sn-0302.md, ../sources/sn-0304.md, ../sources/sn-0305.md, ../sources/sn-0321.md, ../sources/sn-0322.md, ../sources/sn-0323.md, ../sources/sn-0329.md, ../sources/sn-0331.md, ../sources/sn-0346.md, ../sources/sn-0348.md, ../sources/sn-0349.md, ../sources/sn-0357.md, ../sources/sn-0358.md, ../sources/sn-0361.md, ../sources/sn-0362.md, ../sources/sn-0367.md, ../sources/sn-0368.md, ../sources/sn-0371.md, ../sources/sn-0374.md, ../sources/sn-0379.md, ../sources/sn-0380.md, ../sources/sn-0383.md, ../sources/sn-0387.md, ../sources/sn-0388.md, ../sources/sn-0390.md, ../sources/sn-0393.md, ../sources/sn-0394.md, ../sources/sn-0395.md, ../sources/sn-0398.md]
---

# Java

# Summary

Repeated warnings: Java 6 unpatched, attackers diff Java 7 patches, 51 fixes in 7u45, forgeable warning dialogs; remove plug-in from daily browsers.

In episode 302 (May 2011) Steve noted that the Banker rootkit entered through a hole in an obsolete Java, again urging users to remove Java if they don't need it. Because JavaScript is what launches Java applets, running with scripting off also reduces exposure.

Microsoft reported in June 2011 (episode 304) that seven of the top threats removed by its new bootable malware scanner had installed through Java exploits. Steve stressed again that Java is not JavaScript.

In June 2011 (episode 305) Oracle released Java 6 Update 26, fixing 17 vulnerabilities that all allowed remote code execution without authentication, nine of them rated 10 out of 10. Mac users had to wait for Apple. Steve complained about the default-on Yahoo toolbar offer and recommended changing Java's update check from monthly to daily in the Control Panel applet.

The 2011 BEAST demonstration used a Java applet as its in-browser agent together with a same-origin policy bypass Thai Duong found by reading the JVM source, and Mozilla considered disabling Java in response.

A 2011 CSIS study found the Java Runtime Environment was the most exploited component in drive-by exploit-kit infections at 37 percent, ahead of Adobe Reader and Flash, reinforcing Steve's advice to remove Java if it is not needed.

After BEAST in 2011 Oracle updated Java to version 6 Update 29, and Mozilla dropped its consideration of blocking Java in Firefox; Steve explained how to check the installed version with Oracle's verify page or `java -version`.

In late 2011 Brian Krebs reported an exploit for a recently patched critical Java flaw, affecting JDK and JRE 7 and 6 Update 27 and earlier, being folded into automated attack tools; Steve urged listeners to verify they had Java 6 Update 29 or Java 7 Update 1 at java.com.

In December 2011 Java 6 Update 30 fixed a flaw already being exploited through the Blackhole exploit kit; Steve found that java.com still reported Update 29 as current and he had to trigger the update from the Java Control Panel, and he repeated that users who do not need Java should not install it.

In March 2012 Brian Krebs reported that the Java flaw fixed in Java 6 update 31 and Java 7 update 3 had been added to popular exploit kits, sharply raising their success rates. Steve urged listeners to check their version at Java.com and to enable Java in only one browser used when needed.

In 2012 the Flashback botnet spread through a Java vulnerability Oracle had fixed in February, because Apple maintained its own Java build for OS X and lagged behind; Apple patched only OS X 10.6 and 10.7 and told older systems to disable Java, and OS X 10.7 no longer shipped Java at all.

In April 2012 Apple's second Java update removed the most common Flashback variants, disabled automatic execution of Java applets by default, and automatically turns the Java plug-in off again if no applets run for an extended period; Steve praised it while lamenting losing tools like Netalyzr. He also recommended IsJavaExploitable.com to check whether Java is current.

In June 2012 Oracle released Java 6 update 33 and Java 7 update 5 fixing 14 flaws, while Apple's matching update fixed only 11 of them; Steve noted Apple must keep maintaining Java for Macs that need it even though it no longer ships it.

In 2012 a listener noticed Java 7 updates silently installing JavaFX, which Steve explained is Oracle's rich-media platform competing with Flash, Adobe AIR and Silverlight, adding attack surface for users who never use it; he repeated that Java should be removed unless needed and praised Apple's auto-disabling.

In July 2012 F-Secure found a Java trojan (Trojan-Downloader:Java/GetShell.A) that reads os.name and installs a Windows, OS X or Linux payload; the OS X binary was PowerPC code needing Rosetta, and the command-and-control server had not yet sent instructions.

In 2012 Steve explained that Java is a powerful cross-platform plug-in able to write files and do networking (Netalyzr is written in Java) and a constant source of security problems, unlike the constrained, built-in JavaScript; uninstalling Java does not stop browser-based blog editing.

In late August 2012 a Java 7 zero-day dubbed the "Javapocalypse" let an applet combine two methods in new Java 7 classes to remove its own sandbox restrictions on Windows, Mac and Linux; it was quickly added to Metasploit and the Blackhole kit and used to install Poison Ivy. With Oracle silent and its next scheduled patch on October 16, Steve urged unplugging Java from browsers and argued no full-strength language should be invokable from a web link.

Oracle released an out-of-cycle Java 7 Update 7 on August 30, 2012, removing the getField and getMethod methods from sun.awt.SunToolkit that the zero-day abused, but Security Explorations promptly reported a new complete sandbox bypass in that release. Steve suggested keeping the Java plug-in out of the default browser and using a second browser only for Java-dependent sites, and criticized the pre-checked McAfee scan offer in Java's updater.

In late September 2012 Security Explorations reported a type-management flaw giving a complete sandbox bypass in Java SE 5, 6 and 7, demonstrated in all major browsers on patched Windows 7 and also affecting OS X, Linux and Solaris, potentially about a billion users. Steve worried about Java's presence in DVD players, phones and other embedded devices.

On October 16, 2012 Oracle fixed 30 security holes in Java, bringing Java 7 to Update 9 and Java 6 to Update 37; Steve again advised removing Java unless you know you need it, calling it, with Flash, the most routinely exploited malware entry point.

In 2012 a listener's children's laptop was full of Java exploits because they needed Java for Minecraft; Steve suggested disabling Java in browsers or running Java and Minecraft inside a virtual machine, doubting that Sandboxie isolates Java well enough.

In November 2012 (episode 380) Brian Krebs reported a hacker selling a zero-day in Java 7's MidiDevice.Info class, a flaw newly introduced by the latest update, for a five-figure sum, said to work reliably with Firefox and IE on Windows 7. Steve pointed listeners to Krebs' guide to unplugging Java from each browser.

In December 2012 (episode 383) Oracle's Java 7 Update 10 added a Java Control Panel switch to disable Java in all browsers and graded security levels that apply only to unsigned applets. Steve welcomed it but said all-or-nothing control is weaker than NoScript's per-site permission, self-signed malware would bypass the levels, and Adam Gowdiak advised staying on Java 6 because Java 7 is so full of flaws.

In January 2013 (episode 387) a Java 7 zero-day, analyzed by Adam Gowdiak, combined a JMX MBean flaw with recursive Reflection API use through MethodHandle.invokeWithArguments to let an unsigned applet call setSecurityManager and take full privileges on Windows, OS X and Linux; Java 6 was unaffected. After DHS's CERT notice the media reported the US government telling everyone to uninstall Java. Oracle issued an emergency update, and within a day Brian Krebs reported another Java zero-day for sale at 5,000 dollars to each of two buyers.

In January 2013 (episode 388) Ed Bott found that Java's updater, with the Ask Toolbar pre-checked, reports the toolbar installed but waits 10 minutes before installing it, so users who immediately look for it in the Control Panel find nothing; Leo called that malware. A listener's acronym: JAVA, Just Another Vulnerability Announcement.

In episode 390 (2013) Steve noted a Change.org petition asking Oracle to stop bundling the Ask Toolbar with the Java installer, likening it to asking a mass murderer to be tidier.

In late February 2013 (episode 393) two new flaws allowing escape from the browser plugin's sandbox were found in Java 7 Update 15, released only on February 19; Java 6 was unaffected, again implicating features new in 7. SANS editor John Pescatore quipped that Java vulnerabilities, like IIS and IE flaws a decade earlier, had earned Morse code 'dit' status. A listener's research institute disabled Java in Firefox and Chrome and kept it only in IE for internal university services, which Steve endorsed, adding IE security zones to confine Java to the intranet.

In March 2013 (episode 394), for the third week running, Oracle shipped an emergency Java update, also moving Java 6 to Update 43, fixing two flaws including one used to install the McRAT remote access trojan; Oracle had known of it for weeks and planned to wait until April. Steve argued Java is a fine cross-platform desktop platform but should stop installing into browsers by default.

By March 8, 2013 (episode 395) a listener, Michael Horowitz, counted 12 known, unpatched bugs in Java 7 Update 17, four days after its release; his JavaTester.org checks whether Java is really disabled in the browser, and Steve noted the control panel's 'Enable Java in the browser' setting can turn itself back on after updates. A listener's acronym: Just Another Valueless Add-on.

In episode 398 (2013) Steve showed a Websense chart of Java versions in use in browsers: the largest share ran October 2009's 1.6.16, some still ran 1.0, and only about 5 percent the current version, because old versions never got auto-update; roughly 94 percent of browsers were vulnerable to the latest exploits, so Steve wanted every browser to refuse outdated Java plugins as Firefox does.

# Related

* [Oracle](oracle.md)
* [Bit9](bit9.md)

# Mentioned in

* [SN 0414 - Inflection Points](../sources/sn-0414.md)
* [SN 0420 - Bitmessage](../sources/sn-0420.md)
* [SN 0422 - Listener Feedback #175](../sources/sn-0422.md)
* [SN 0426 - SQRL: Anti-Phishing & Revocation](../sources/sn-0426.md)
* [SN 0302 - Listener Feedback #118](../sources/sn-0302.md)
* [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
* [SN 0305 - Ghostery](../sources/sn-0305.md)
* [SN 0321 - The Beauty of B.E.A.S.T.](../sources/sn-0321.md)
* [SN 0322 - Listener Feedback #128](../sources/sn-0322.md)
* [SN 0323 - TCP Pt. 2 - Attacking TCP](../sources/sn-0323.md)
* [SN 0329 - BrowserID](../sources/sn-0329.md)
* [SN 0331 - Mega Security News Update](../sources/sn-0331.md)
* [SN 0346 - Listener Feedback #140](../sources/sn-0346.md)
* [SN 0348 - Listener Feedback #141](../sources/sn-0348.md)
* [SN 0349 - Cloud Solutions](../sources/sn-0349.md)
* [SN 0357 - Flame On!](../sources/sn-0357.md)
* [SN 0358 - Listener Feedback #146](../sources/sn-0358.md)
* [SN 0361 - Paul Vixie & DNS Changer](../sources/sn-0361.md)
* [SN 0362 - Listener Feedback #148](../sources/sn-0362.md)
* [SN 0367 - What a Busy Week!](../sources/sn-0367.md)
* [SN 0368 - Listener Feedback #150](../sources/sn-0368.md)
* [SN 0371 - Listener Feedback #151](../sources/sn-0371.md)
* [SN 0374 - ECC - Elliptic Curve Cryptography](../sources/sn-0374.md)
* [SN 0379 - Listener Feedback #155](../sources/sn-0379.md)
* [SN 0380 - DTLS - Datagram Transport Layer Security](../sources/sn-0380.md)
* [SN 0383 - Listener Feedback #157](../sources/sn-0383.md)
* [SN 0387 - Listener Feedback #159](../sources/sn-0387.md)
* [SN 0388 - Memory Hard Problems](../sources/sn-0388.md)
* [SN 0390 - "Mega" Security Update](../sources/sn-0390.md)
* [SN 0393 - Listener Feedback #162](../sources/sn-0393.md)
* [SN 0394 - Tor 2.0 with Hidden Services](../sources/sn-0394.md)
* [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)
* [SN 0398 - Distributed Hash Tables](../sources/sn-0398.md)

# Citations

[1] [SN 0414 - Inflection Points](../sources/sn-0414.md)
[2] [SN 0420 - Bitmessage](../sources/sn-0420.md)
[3] [SN 0422 - Listener Feedback #175](../sources/sn-0422.md)
[4] [SN 0426 - SQRL: Anti-Phishing & Revocation](../sources/sn-0426.md)
[5] [SN 0302 - Listener Feedback #118](../sources/sn-0302.md)
[6] [SN 0304 - Listener Feedback #119](../sources/sn-0304.md)
[7] [SN 0305 - Ghostery](../sources/sn-0305.md)
[8] [SN 0321 - The Beauty of B.E.A.S.T.](../sources/sn-0321.md)
[9] [SN 0322 - Listener Feedback #128](../sources/sn-0322.md)
[10] [SN 0323 - TCP Pt. 2 - Attacking TCP](../sources/sn-0323.md)
[11] [SN 0329 - BrowserID](../sources/sn-0329.md)
[12] [SN 0331 - Mega Security News Update](../sources/sn-0331.md)
[13] [SN 0346 - Listener Feedback #140](../sources/sn-0346.md)
[14] [SN 0348 - Listener Feedback #141](../sources/sn-0348.md)
[15] [SN 0349 - Cloud Solutions](../sources/sn-0349.md)
[16] [SN 0357 - Flame On!](../sources/sn-0357.md)
[17] [SN 0358 - Listener Feedback #146](../sources/sn-0358.md)
[18] [SN 0361 - Paul Vixie & DNS Changer](../sources/sn-0361.md)
[19] [SN 0362 - Listener Feedback #148](../sources/sn-0362.md)
[20] [SN 0367 - What a Busy Week!](../sources/sn-0367.md)
[21] [SN 0368 - Listener Feedback #150](../sources/sn-0368.md)
[22] [SN 0371 - Listener Feedback #151](../sources/sn-0371.md)
[23] [SN 0374 - ECC - Elliptic Curve Cryptography](../sources/sn-0374.md)
[24] [SN 0379 - Listener Feedback #155](../sources/sn-0379.md)
[25] [SN 0380 - DTLS - Datagram Transport Layer Security](../sources/sn-0380.md)
[26] [SN 0383 - Listener Feedback #157](../sources/sn-0383.md)
[27] [SN 0387 - Listener Feedback #159](../sources/sn-0387.md)
[28] [SN 0388 - Memory Hard Problems](../sources/sn-0388.md)
[29] [SN 0390 - "Mega" Security Update](../sources/sn-0390.md)
[30] [SN 0393 - Listener Feedback #162](../sources/sn-0393.md)
[31] [SN 0394 - Tor 2.0 with Hidden Services](../sources/sn-0394.md)
[32] [SN 0395 - Listener Feedback #163](../sources/sn-0395.md)
[33] [SN 0398 - Distributed Hash Tables](../sources/sn-0398.md)
