---
title: "Resume (English)"
description: "Sungbeen Kim — Product-Focused Senior Android Engineer (+ iOS & Rust)"
summary: "Product-focused Senior Android Engineer with native iOS and Rust systems capabilities."
showDate: false
showAuthor: true
showLikes: true
showReadingTime: false
showTableOfContents: true
---

## Summary

**Product-Focused Senior Android Engineer (+ iOS & Rust)** with 6+ years of production mobile experience. I focus on modular architecture, measurable performance optimization, and developer productivity—extending from native Android and iOS product engineering to low-overhead Rust SDKs and audio systems.

- **GitHub:** [github.com/KimSungBeen](https://github.com/KimSungBeen) · **Blog:** [sbeenx.io](https://sbeenx.io) · **LinkedIn:** [linkedin.com/in/sbeen](https://www.linkedin.com/in/sbeen) · **Email:** sbeenx.io@gmail.com

## Key Impact Highlights

- **45% faster incremental builds** (3m → 1m 40s) via Clean Architecture multi-module refactoring and shared Phone/WearOS modules.
- **63% faster app cold-start home rendering** (1.5s → 0.55s) by refactoring sequential API calls into parallel Coroutine `async`/`awaitAll` pipelines.
- **40%+ reduction in code review turnaround** through Jenkins AI PR draft automation, `ktlint` CI enforcement, and Crashlytics Slack triage automation (MCP).

## Work Experience

### Vendys (벤디스) — `2025.05.26 ~ Present`
- **Dual Native Mobile Engineering (Android & iOS):** Directly engineered core `Sikkwondaejang` user flows (location-based discovery, delivery ordering, auth/token refresh, and unified error handling) across both **native Android (Kotlin)** and **native iOS (Swift)** codebases, eliminating cross-OS behavioral drift and QA friction without relying on hybrid wrappers.
- **Shared Native CI/CD & Staged Rollout Automation:** Reduced manual release overhead and build flakiness by unifying GitHub Actions and Fastlane pipelines for native Android and iOS—implementing Intel/ARM64 runner isolation, automated signing, issue-tracker synchronization, and staged rollout safeguards.
- **Payment Regression Prevention via Native E2E & Unit Testing:** Protected mission-critical payment and cancellation flows by integrating native Android/iOS E2E and unit test suites into CI, catching edge-case regressions (duplicate cancellations, auth crashes, system overlays) before release.

### TBU — `2022.01.10 ~ 2025.05.21`
- **Multi-Module Refactoring (45% Build Speedup):** Refactored `elecvery` into Clean Architecture modules (70% ownership), cutting single-file incremental build time from 3m to 1m 40s and enabling Phone/WearOS code reuse.
- **Startup & Map Rendering Optimization (63% Faster Rendering):** Converted sequential home API calls into parallel Coroutine `async`/`awaitAll` pipelines (1.5s → 0.55s) and migrated map markers from View-based to `Bitmap`/`Canvas` rendering to reduce Main Thread load.
- **Engineering Productivity & Multi-Form-Factor Delivery:** Built Jenkins AI PR automation and `ktlint` CI (40%+ faster reviews), delivered WearOS (`MessageClient`/`DataClient`) and Android Auto (`MapWithContentTemplate`) apps, and drove incremental XML-to-Compose migration.

### BOXNET — `2020.05.06 ~ 2021.12.31`
- Developed and maintained B2B Android TV (`PlayInTV`), QR scanner (`CineHotel`), webtoon platform (`Anytoon`), and BLE beacon attendance prototype.

## Featured Systems & Open Source Case Studies

### Retrace — Zero-Infrastructure Rust Mobile Flight Recorder SDK (`Rust`, `Android`, `iOS`)
- Built a crash-resilient Rust `mmap` ring-buffer SDK capturing the last 30 seconds before any crash into a **26.3 KB MP4**.
- Engineered with **0 lines of networking code**, **0 Android permissions (`uses-permission`)**, and a **0.88 ms** hot path on Pixel 5.
- Implemented developer opt-in in-RAM masking (`maskAllText`, `Modifier.retraceMask()`) prior to disk serialization.
- Published `v0.1.1` on **Maven Central** and **SwiftPM (XCFramework)** · [Case Study](/projects/retrace/) · [GitHub](https://github.com/retrace-sdk/retrace)

### DroidToMac Mic — Rust Low-Latency Wireless Android-to-macOS Mic (`Rust`, `Kotlin`, `Swift`)
- Engineered a zero-allocation Rust audio core with a lock-free SPSC ring buffer (`rtrb`), 20–80 ms adaptive jitter buffer with PLC, and EMA+PI clock drift cubic Hermite resampling.
- Delivered Android `arm64-v8a` JNI (16 KB ELF page-aligned) and macOS Universal Binary (`x86_64` + `arm64`) with CoreAudio HAL routing and 4-digit PIN LAN session authorization; launched on **Google Play Alpha** · [Case Study](/projects/droidtomac-mic/) · [GitHub](https://github.com/droidtomac/droidtomac-mic)

## Core Skills

- **Primary (Android):** Kotlin, Jetpack Compose, Coroutines/Flow, Hilt, WorkManager, Clean Architecture, Gradle Build-Logic, WearOS, Android Auto
- **Native Expansion:** Swift, SwiftUI, Rust, JNI / C-FFI, Kotlin Multiplatform (KMP), CoreAudio HAL, 16 KB ELF Alignment
- **CI & Automation:** GitHub Actions, Fastlane, Jenkins, Custom Gradle Tasks, E2E Testing, MCP
