---
title: "Resume (English)"
description: "Sungbeen Kim — Mobile & Systems Engineer (Android / Rust / Cross-Platform)"
summary: "Mobile & Systems Engineer specializing in Android architecture, performance optimization, and Rust-powered cross-platform SDKs."
showDate: false
showAuthor: true
showLikes: true
showReadingTime: false
showTableOfContents: true
---

## Summary

Mobile & Systems Engineer with 6+ years of production Android experience, focused on measurable performance improvements, modular architecture, and developer productivity. Beyond production mobile apps (Android, WearOS, Android Auto), I design and ship low-overhead native systems in Rust across Android, iOS, and macOS.

- **GitHub:** [github.com/KimSungBeen](https://github.com/KimSungBeen) · **Blog:** [sbeenx.io](https://sbeenx.io) · **LinkedIn:** [linkedin.com/in/sbeen](https://www.linkedin.com/in/sbeen) · **Email:** sbeenx.io@gmail.com

## Key Impact Highlights

- **45% faster incremental builds** (3m → 1m 40s) via Clean Architecture multi-module refactoring and shared Phone/WearOS modules.
- **63% faster app cold-start home rendering** (1.5s → 0.55s) by refactoring sequential API calls into parallel Coroutine `async`/`awaitAll` pipelines.
- **40%+ reduction in code review turnaround** through Jenkins AI PR draft automation, `ktlint` CI enforcement, and Crashlytics Slack triage automation (MCP).

## Work Experience

### Vendys (벤디스) — `2025.05.26 ~ Present`
- **Cross-Platform Mobile Feature Delivery (Android & iOS):** Delivered and aligned core `Sikkwondaejang` features across both Android and iOS—including location-based merchant discovery (map, search, filters), delivery ordering, unified error-code handling, and auth/token-refresh stability.
- **Shared Mobile CI/CD & Release Automation:** Architected and stabilized shared GitHub Actions and Fastlane pipelines for Android and iOS, covering branch test builds, staged store rollouts, Intel/ARM64 runner label isolation, signing automation, issue-tracker transitions, and release notifications.
- **Payment E2E & Unit Test Automation:** Integrated end-to-end payment/cancellation tests and unit tests into CI across Android and iOS, hardening edge-case handling to catch regressions prior to release.

### TBU — `2022.01.10 ~ 2025.05.21`
- Developed and maintained EV charging platform `elecvery` across Android, WearOS (complications, `MessageClient`/`DataClient`), and Android Auto (`MapWithContentTemplate`).
- Replaced View-based map markers with `Bitmap`/`Canvas` rendering to reduce Main Thread load.
- Led Clean Architecture multi-module refactoring, incremental XML-to-Jetpack Compose migration, WebSocket real-time chat sync, automated design-token & i18n Gradle pipelines, and Jenkins AI PR automation.

### BOXNET — `2020.05.06 ~ 2021.12.31`
- Developed and maintained B2B Android TV (`PlayInTV`), QR scanner (`CineHotel`), webtoon platform (`Anytoon`), and BLE beacon attendance prototype.

## Featured Systems & Open Source Projects

### Retrace — Zero-Infrastructure Mobile Flight Recorder SDK (`Rust`, `Android`, `iOS`)
- Built a crash-resilient Rust `mmap` ring-buffer SDK capturing the last 30 seconds before any crash into a **26.3 KB MP4**.
- Engineered with **0 lines of networking code**, **0 Android permissions (`uses-permission`)**, and a **0.88 ms** hot path on Pixel 5.
- Implemented developer opt-in in-RAM masking (`maskAllText`, `Modifier.retraceMask()`) prior to disk serialization.
- Published `v0.1.1` on **Maven Central** and **SwiftPM (XCFramework)** · [Project Details](/projects/retrace/) · [GitHub](https://github.com/retrace-sdk/retrace)

### DroidToMac Mic — Wireless Android-to-macOS External Microphone (`Rust`, `Kotlin`, `Swift`)
- Engineered a zero-allocation Rust audio core with a lock-free SPSC ring buffer (`rtrb`), 20–80 ms adaptive jitter buffer with PLC, and EMA+PI clock drift cubic Hermite resampling.
- Delivered Android `arm64-v8a` JNI (16 KB ELF page-aligned) and macOS Universal Binary (`x86_64` + `arm64`) with CoreAudio HAL routing and 4-digit PIN LAN session authorization; launched on **Google Play Alpha** · [Project Details](/projects/droidtomac-mic/) · [GitHub](https://github.com/droidtomac/droidtomac-mic)

## Core Skills

- **Mobile:** Kotlin, Java, Jetpack Compose, Kotlin Multiplatform (KMP), Coroutines/Flow, Hilt, WorkManager, WearOS, Android Auto, Gradle Build-Logic
- **Systems & Cross-Platform:** Rust, JNI / C-FFI, Swift / SwiftUI, CoreAudio HAL, 16 KB ELF Alignment
- **Automation & Tooling:** Jenkins, GitHub Actions, Custom Gradle Tasks, MCP / AI Workflows
