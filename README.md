# Awesome macOS and iOS Security Related Tools with stars

[![Test](https://github.com/ashishb/osx-and-ios-security-awesome/actions/workflows/test.yaml/badge.svg)](https://github.com/ashishb/osx-and-ios-security-awesome/actions/workflows/test.yaml)
[![Lint Markdown](https://github.com/ashishb/osx-and-ios-security-awesome/actions/workflows/lint-markdown.yaml/badge.svg)](https://github.com/ashishb/osx-and-ios-security-awesome/actions/workflows/lint-markdown.yaml)
[![Lint Shell scripts](https://github.com/ashishb/osx-and-ios-security-awesome/actions/workflows/lint-shell-script.yaml/badge.svg)](https://github.com/ashishb/osx-and-ios-security-awesome/actions/workflows/lint-shell-script.yaml)
[![Lint YAML](https://github.com/ashishb/osx-and-ios-security-awesome/actions/workflows/lint-yaml.yaml/badge.svg)](https://github.com/ashishb/osx-and-ios-security-awesome/actions/workflows/lint-yaml.yaml)

![GitHub contributors](https://img.shields.io/github/contributors/ashishb/osx-and-ios-security-awesome)

## Contents

* [macOS and iOS Security Related Tools](#macos-and-ios-security-related-tools--)
  * [Contents](#contents)
  * [macOS Security](#macos-security)
  * [iOS Security](#ios-security)
  * [iOS Jailbreaks](#ios-jailbreaks)
    * [Other Awesome Lists](#other-awesome-lists)
  * [License](#license)

## macOS Security

1. [REA](https://github.com/morluto/rea) ⭐ 485,853 | 🐛 1,115 | 🌐 TypeScript | 📅 2026-12-01 - Local CLI and MCP tools for agent-assisted inspection of macOS application bundles, Mach-O binaries, and Electron apps, with evidence provenance; native deep analysis uses separately installed Hopper, Ghidra, or IDA.
2. [osquery](https://github.com/facebook/osquery) ⭐ 23,818 | 🐛 504 | 🌐 C++ | 📅 2026-11-29 - Cross-platform tool for data collection and forensic analysis.
3. [Santa](https://github.com/google/santa) ⚠️ Archived - Binary whitelisting/blacklisting system.
4. [Malimite](https://github.com/LaurieWired/Malimite) ⭐ 3,254 | 🐛 14 | 🌐 Java | 📅 2025-08-26 - iOS and macOS Decompiler
5. [OSX auditor](https://github.com/jipegit/OSXAuditor) ⭐ 3,129 | 🐛 9 | 🌐 JavaScript | 📅 2020-07-27 - Forensic analysis.
6. [OSX collector](https://github.com/Yelp/OSXCollector) ⚠️ Archived - Forensic analysis.
7. [stronghold](https://github.com/alichtman/stronghold) ⭐ 1,193 | 🐛 11 | 🌐 Python | 📅 2026-11-10 - Easily configure macOS security settings from the terminal.
8. [mac\_apt](https://github.com/ydkhatri/mac_apt) ⭐ 1,109 | 🐛 8 | 🌐 Python | 📅 2026-11-09 - macOS Artifact Parsing Tool for forensic analysis.
9. [macOS (& iOS) Artifact Parsing Tool](https://github.com/ydkhatri/mac_apt) ⭐ 1,109 | 🐛 8 | 🌐 Python | 📅 2026-11-09 - mac\_apt is a DFIR (Digital Forensics and Incident Response) tool to process Mac computer full disk images (or live machines) and extract data/metadata useful for forensic investigation.
10. [Mach inject](https://github.com/rentzsch/mach_inject) ⭐ 831 | 🐛 15 | 🌐 C | 📅 2016-11-08 - Inter process code injection for macOS.
11. ~~[MIDAS](https://github.com/etsy/MIDAS) ⚠️ Archived - macOS Intrusion Detection Analysis System.~~ Abandoned.
12. [swiftGuard](https://github.com/Lennolium/swiftGuard) ⭐ 477 | 🐛 6 | 🌐 Python | 📅 2026-12-01 - A lightweight app that safeguards your System's USB Ports from any Unauthorized Access and performs various countermeasures.
13. [Pareto Security](https://github.com/paretoSecurity/pareto-mac/) ⭐ 469 | 🐛 4 | 🌐 Swift | 📅 2026-12-01 - A MenuBar app to automatically audit your Mac for basic security hygiene.
14. [Crashwalk](https://github.com/bnagy/crashwalk) ⭐ 364 | 🐛 10 | 🌐 Go | 📅 2024-10-19 - Bucket and triage on-disk crashes
15. [Mac4n6](https://github.com/pstirparo/mac4n6) ⭐ 346 | 🐛 0 | 🌐 Python | 📅 2021-11-11 - A collection of macOS and iOS forensic artifacts.
16. [PassiveFuzzFrameworks](https://github.com/SilverMoonSecurity/PassiveFuzzFrameworkOSX) ⭐ 229 | 🐛 1 | 🌐 C | 📅 2017-10-18
17. [Lockpaw](https://github.com/sorkila/lockpaw) ⭐ 191 | 🐛 11 | 🌐 Swift | 📅 2026-11-12 - macOS menu bar screen guard that locks and unlocks your display with a hotkey. Open source, no telemetry.
18. [MacOSCleaner](https://github.com/AlexTkDev/MacOSCleaner) ⭐ 165 | 🐛 1 | 🌐 Swift | 📅 2026-11-30 - Free Apple Silicon app with a Privacy Inspector (TCC permissions viewer and reset, active network connections, browser extension permission risks) and a code-signature check for launch agents and login items. Source-available (GPLv3 + Commons Clause).
19. [Raccoon](https://github.com/thousandflowers/Raccoon) ⭐ 131 | 🐛 2 | 🌐 Shell | 📅 2026-11-30 - CLI toolkit for macOS security audits, fleet management via SSH, baseline drift detection, and remediation reports. Zero dependencies, agentless.
20. [Masochist](https://github.com/squiffy/Masochist) ⚠️ Archived - Framework for creating XNU-based rootkits.
21. [fort](https://github.com/djadmin/fort) ⭐ 82 | 🐛 0 | 🌐 Go | 📅 2026-07-09 - CLI to audit, fix, and prove macOS endpoint security. 15 checks, auto-remediation, SOC 2 evidence report. Single binary, no agent.
22. [Task vaccine](https://github.com/rodionovd/task_vaccine) ⭐ 55 | 🐛 4 | 🌐 C | 📅 2015-03-02 - Similar to mach inject.
23. [Mach-O diff](https://github.com/samdmarshall/machodiff) ⭐ 52 | 🐛 0 | 🌐 C | 📅 2015-07-16 - Mach-o diffing tool.
24. [XGuardian scanner](https://github.com/openscanner/XGuardian) ⭐ 44 | 🐛 0 | 🌐 Swift | 📅 2015-10-04 - Security Scanner for macOS.
25. ~~[Mana Security](https://github.com/manasecurity/mana-security-app) ⭐ 28 | 🐛 15 | 🌐 JavaScript | 📅 2023-01-07 - Vulnerability Management app for individuals. It helps to keep macOS and installed applications updated.~~ Looks abandoned.
26. [Hostwatch](https://github.com/everythings-gonna-be-alright/Hostwatch) ⭐ 24 | 🐛 0 | 🌐 Swift | 📅 2026-12-01 - Behavior-based intrusion detection. Learns what's normal on the Mac, links process, file and network events into a story, and can block unknown connections. Source-available (PolyForm Shield).
27. [macharden](https://github.com/jankesec/macharden) ⭐ 9 | 🐛 0 | 🌐 Shell | 📅 2026-11-11 - Enterprise-grade macOS security audit, posture assessment, and baseline drift engine. 54 CIS/NIST/MITRE controls, OASIS SARIF v2.1.0, and interactive Liquid Glass HTML5 dashboard.
28. [SecretBar](https://github.com/secretbar/secretbar) ⭐ 1 | 🐛 4 | 🌐 Shell | 📅 2026-11-29 - Command line tool and menu bar app that stores secrets in the Secure Enclave, reads them with Touch ID and injects them into one process environment.
29. [Class-dump](http://stevenygard.com/projects/class-dump/) - Command-line utility to dump Objective-C runtime information.
30. [Hopper](http://www.hopperapp.com/) - Hopper disassembler (not free).
31. [BlockBlock](https://objective-see.com/products/blockblock.html) - BlockBlock continually monitors common persistence locations and displays an alert whenever a persistent component is added to the OS.
32. [Dylib Hijack Scanner](https://objective-see.com/products/dhs.html) - A Simple utility that will scan your computer for applications that are either susceptible to dylib hijacking or have been hijacked.
33. [KextViewer](https://objective-see.com/products/kextviewr.html) - View all modules loaded in the OS kernel.
34. [KnockKnock](https://objective-see.com/products/knockknock.html) - See what's persistently installed on your Mac.
35. [LinkLiar](http://halo.github.io/LinkLiar) -  Link-Layer MAC spoofing GUI for macOS.
36. [LockDown](https://objective-see.com/products/lockdown.html) - Open-source tool for El Capitan that audits and remediates security configuration settings.
37. [MalwareBytes](https://www.malwarebytes.com/mac-download/) - Malwarebytes crushes the growing threat of Mac malware, so you are protected and your machine keeps running silky smooth.
38. [OverSight](https://objective-see.com/products/oversight.html) - Monitor mic and webcam, alerting you when the internal mic is activated or whenever a process accesses the webcam.
39. [RansomWhere?](https://objective-see.com/products/ransomwhere.html) - Ransomware Detection.
40. [TaskExplorer](https://objective-see.com/products/taskexplorer.html) - Explore all processes running on your Mac with TaskExplorer.
41. [What's Your Sign?](https://objective-see.com/products/whatsyoursign.html) - Adds a menu item to Finder.app to display the cryptographic signing information for any file.
42. [FSMonitor](http://fsmonitor.com/) - Monitor all changes in the file system.
43. [Wardlume](https://wardlume.github.io) - Locks the keyboard, mouse, and trackpad at the event-tap level while the screen stays visible. Sandboxed with no network entitlement; unlocks with Touch ID or Apple Watch.
44. [Kage](https://gitlab.com/YKupriyanov/Kage) - Native C/Objective-C macOS menu bar network stealth and telemetry shield featuring TLS SNI fragmentation, autonomous CDN VIP failover, DNS-over-TLS sinkholing across 9 threat feeds, live C2 process freezing, and LaunchAgents/LaunchDaemons stealer watchdog (`GPLv3`).

## iOS Security

A collection of iOS security-related resources

### Testing apps

1. [DVIA v2](https://github.com/prateek147/DVIA-v2) ⭐ 1,136 | 🐛 9 | 🌐 Swift | 📅 2024-03-29 - Damn Vulnerable iOS App v2 for learning
2. [IDB](https://github.com/dmayer/idb) ⭐ 954 | 🐛 36 | 🌐 Ruby | 📅 2023-03-25 - iOS App Security Assessment Tool
3. [iRET](https://github.com/S3Jensen/iRET) ⭐ 420 | 🐛 22 | 🌐 Shell | 📅 2024-06-14 - iOS Reverse Engineering Toolkit
4. [DVMA](https://github.com/cpeoples/dvma) ⭐ 11 | 🐛 1 | 🌐 Dart | 📅 2026-12-01 - Damn Vulnerable Mobile App, an intentionally vulnerable Flutter app for Android and iOS
5. [EvilCorp iOS](https://github.com/jankesec/evilcorp-ios) ⭐ 3 | 🐛 0 | 🌐 Swift | 📅 2026-11-12 - An intentionally vulnerable iOS application built with SwiftUI for modern iOS security training (30 challenges mapped to OWASP MASVS).
6. [DVIA](http://damnvulnerableiosapp.com/) - Damn Vulnerable iOS App for learning

### iOS Security Tools

1. [objection](https://github.com/sensepost/objection) ⭐ 9,544 | 🐛 58 | 🌐 Python | 📅 2026-10-27 - A runtime mobile exploration toolkit, powered by Frida, built to help you assess the security posture of your mobile applications, without needing a jailbreak
2. [LibiMobileDevice](https://github.com/libimobiledevice/libimobiledevice) ⭐ 8,404 | 🐛 849 | 🌐 C | 📅 2026-11-25 - A cross-platform protocol library to communicate with iOS devices
3. [Themis](https://github.com/cossacklabs/themis) ⭐ 1,985 | 🐛 31 | 🌐 C | 📅 2026-04-24 - a multi-platform programming library for solving typical data security tasks: secure data storage, secure messaging, zero-knowledge proof authentication, etc. Recommended by OWASP MASVS.
4. ~~[Needle](https://github.com/mwrlabs/needle) ⚠️ Archived - iOS App Pentesting Tool.~~ Abandoned in 2025. The devs recommend using [objection](https://github.com/sensepost/objection) ⭐ 9,544 | 🐛 58 | 🌐 Python | 📅 2026-10-27 instead
5. [IPA-Decrypt](https://github.com/Re13orn/IPA-Decrypt) ⭐ 430 | 🐛 2 | 🌐 Go | 📅 2026-12-01 - Graphical App Store and TestFlight IPA downloader and FairPlay decryptor for macOS and iOS. Downloads the store package and decrypts it against the matching license, and can recover a FairPlay model on a supported Apple Silicon Mac without a jailbroken device
6. [iMessage Fuzzing](https://github.com/googleprojectzero/iOS-messaging-tools) ⚠️ Archived - iMessage fuzzing tools from Google's Project Zero
7. [imobax](https://github.com/Siguza/imobax) ⭐ 203 | 🐛 2 | 🌐 C | 📅 2022-05-28 - iOS Mobile Backup Extractor
8. [rasp](https://github.com/Ostorlab/rasp) ⭐ 11 | 🐛 8 | 🌐 C++ | 📅 2026-12-01 - Open-source RASP runtime that protects a built IPA without source changes: jailbreak, debugger, Frida and hook, simulator and app-virtualizer checks
9. [lazyios](https://github.com/Manuel-1312/lazyios) ⭐ 4 | 🐛 1 | 🌐 Python | 📅 2026-11-30 - Terminal UI that captures an iPhone's traffic over USB and maps each connection to its app, domain and tracker company, plus a basic device check (passcode, Developer Mode, profiles). No jailbreak
10. [NowSecure Lab Automated](https://www.nowsecure.com/blog/2016/09/19/announcing-nowsecure-lab-automated/) is an enterprise tool for mobile app security testing. Lab Automated features dynamic and static analysis on real devices in the cloud and returns results in minutes.
11. [iosy](https://opensyntaxx.com/) - A CLI decompiler from .ipa files to Swift source code (Xcode projects)
12. [iPhone Data Manager](https://iphonedatamanager.com) - Native macOS tool for read-only iOS backup inspection, backup diffing, SHA-256 verified WhatsApp/SMS transcript extraction, crash report analysis, live system log streaming, and consent-based network capture. No free version.
13. ~~[AppCritique](https://appcritique.boozallen.com) - iOS App Security Assessment Tool~~

## iOS Jailbreaks

1. [CFW Guide](https://ios.cfw.guide) - A complete iOS jailbreaking guide, from stock to jailbroken.
2. [Dopamine](https://ellekit.space/dopamine) - Rootless Jailbreak for iOS 15.0 - 16.6.1, A8 - A16, and M1 - M2.
3. [Nathanlr](https://nathan4s.lol/nathanlr/nathanlr.tipa) - Rootless Semi-Jailbreak for 16.5.1-16.6.1.
4. [Taurine](https://taurine.app) - Rootful Jailbreak for iOS 14.0 - 14.8.1.
5. [Odyssey](https://theodyssey.dev) - Rootful Jailbreak for iOS 13.0 - 13.7.
6. [Chimera](https://chimera.coolstar.org) - Rootful Jailbreak for iOS 12 — 12.5.7.
7. [Electra](https://coolstar.org/electra) - Rootful Jailbreak for 11.0 – 11.4.1.
8. [TotallyNotSpyware](https://totally.not.spyware.lol) - Rootful Jailbreak for iOS 10.0 - 10.3.3 64-bit devices.
9. [kok3shi9all](https://kok3shidoll.web.app/kok3shi9.html) Rootful Jailbreak for 9.3.2 - 9.3.6, as well as 64-bit devices on 9.2 - 9.3.1.
10. [PhoenixPwn](https://phoenixpwn.com) - Rootful Jailbreak for 9.3.5 32-bit devices.

***

## License

[![Creative Commons License](https://licensebuttons.net/l/by-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-sa/4.0/)

This work is licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/).

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2026-12-01._
