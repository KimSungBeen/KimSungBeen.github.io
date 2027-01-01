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

**Product-Focused Senior Android Engineer (+ iOS · Rust · AI-Native Engineering)** with 6+ years of production mobile experience. I combine modular architecture, measurable performance optimization, and verification-driven AI-Native workflows to ship across native Android, native iOS, and Rust systems.

- **GitHub:** [github.com/KimSungBeen](https://github.com/KimSungBeen) · **Blog:** [sbeenx.io](https://sbeenx.io) · **LinkedIn:** [linkedin.com/in/sbeen](https://www.linkedin.com/in/sbeen) · **Email:** sbeenx.io@gmail.com

## Key Impact Highlights

- **45% faster incremental builds** (3m → 1m 40s) via Clean Architecture multi-module refactoring and shared Phone/WearOS modules.
- **63% faster app cold-start home rendering** (1.5s → 0.55s) by refactoring sequential API calls into parallel Coroutine `async`/`awaitAll` pipelines.
- **40%+ reduction in code review turnaround** through Jenkins AI PR draft automation, `ktlint` CI enforcement, and Crashlytics Slack triage automation (MCP).

## Work Experience

### Vendys (벤디스) — `2025.05.26 ~ Present`
- **Dual Native Mobile Engineering (Android & iOS, Single-Owner Parallel Delivery):** Directly engineered core `Sikkwondaejang` user flows (location-based discovery, delivery ordering, auth/token refresh, and unified error handling) across both **native Android (Kotlin)** and **native iOS (Swift)** codebases in parallel—eliminating cross-OS handoff delays and behavioral drift without hybrid wrappers.
- **Shared Native CI/CD & Staged Rollout Automation (30m+ Manual Release → Single-Trigger Workflow):** Unified GitHub Actions and Fastlane pipelines for native Android and iOS (Intel/ARM64 runner isolation, automated signing, issue-tracker synchronization, staged rollout safeguards), reducing manual release overhead per release to a single automated workflow trigger.
- **Payment Regression Prevention via Native E2E & Unit Testing in CI:** Automated mission-critical payment, cancellation, and auth scenarios across native Android and iOS E2E/unit suites in CI, cutting pre-release manual regression overhead and catching crashes, duplicate cancellations, and system-overlay edge cases prior to rollout.

### TBU — `2022.01.10 ~ 2025.05.21`
- **Multi-Module Refactoring (45% Build Speedup):** Refactored `elecvery` into Clean Architecture modules (70% ownership), cutting single-file incremental build time from 3m to 1m 40s and enabling Phone/WearOS code reuse.
- **Startup & Map Rendering Optimization (63% Faster Rendering):** Converted sequential home API calls into parallel Coroutine `async`/`awaitAll` pipelines (1.5s → 0.55s) and migrated map markers from View-based to `Bitmap`/`Canvas` rendering to reduce Main Thread load.
- **Engineering Productivity & Multi-Form-Factor Delivery:** Built Jenkins AI PR automation and `ktlint` CI (40%+ faster reviews), delivered WearOS (`MessageClient`/`DataClient`) and Android Auto (`MapWithContentTemplate`) apps, and drove incremental XML-to-Compose migration.

### BOXNET — `2020.05.06 ~ 2021.12.31`
- Developed and maintained B2B Android TV (`PlayInTV`), QR scanner (`CineHotel`), webtoon platform (`Anytoon`), and BLE beacon attendance prototype.

## AI-Native Engineering

- **Team-Scale AI CI/CD Automation (40%+ Faster Reviews):** Built a Jenkins CI pipeline generating AI PR drafts from commit/diff context paired with `ktlint`, cutting average code review turnaround by 40%+.
- **MCP-Powered Incident Triage Automation:** Designed a Slack + Crashlytics MCP workflow connecting a single crash link to root-cause analysis, team commentary, and fix decisions.
- **Verification-Driven Multi-Domain Execution:** Paired AI coding agents with strict automated verification gates (CI, native E2E/unit suites, `0.88 ms` on-device benchmarks, 16 KB ELF validation) to ship production-grade native iOS (`Swift`), a Rust mobile SDK (`Retrace` v0.1.1), and a zero-allocation Rust audio engine (`DroidToMac Mic`, Google Play Alpha).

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
- **AI-Native Workflow:** AI Coding Agents, MCP (Model Context Protocol), Jenkins AI PR Automation, Test/Benchmark-Driven Verification
