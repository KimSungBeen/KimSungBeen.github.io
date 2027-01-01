---
title: "Retrace — 제로인프라 Rust 모바일 Flight Recorder SDK"
description: "오픈소스 모바일 시스템 SDK"
summary: "네트워크 코드 0줄·권한 0개·0.88 ms 핫패스로 크래시 직전 30초를 26.3 KB MP4로 기록하는 Rust/Android/iOS SDK"
date: 2026-12-26
showDate: true
showAuthor: false
tags: ["Rust", "Android", "iOS", "FFI", "SDK", "Systems"]
---

## 개요

**Retrace**는 별도의 백엔드 서버나 스토리지 인프라 없이, 크래시·ANR·버그 리포트 직전 30초의 화면과 터치 컨텍스트를 경량 비디오(`26.3 KB` MP4)로 추출해 Slack·Discord·Email·Jira 등으로 바로 전달할 수 있는 **제로인프라 모바일 Flight Recorder SDK**입니다.

- **GitHub:** [retrace-sdk/retrace](https://github.com/retrace-sdk/retrace)
- **배포:** Maven Central (`io.github.retrace-sdk:retrace-android:0.1.1`) · SwiftPM XCFramework (`v0.1.1`)
- **타겟 플랫폼:** Android (API 21+, 16 KB ELF 정렬) · iOS (13+)

## 핵심 설계 및 정량 성과

### 1. Zero-Infrastructure & Zero-Permission 설계
- SDK 내부 **네트워크 코드 0줄**, Android **`uses-permission` 0개**로 설계해 보안 심사 부담과 외부 서버 운영 비용을 원천 제거했습니다.
- 앱 크래시 시에도 손실되지 않도록 Rust `mmap` 기반 링 버퍼(`retrace-core`)에 프레임을 유지하고, 다음 실행 시 `onCrashReplay` 훅이나 OS 공유 시트로 즉시 전달합니다.

### 2. Pixel 5 기준 `0.88 ms` 핫패스 & `26.3 KB` MP4 압축
- 캡처·인코딩 핫패스를 Rust 네이티브 코어로 통합해 Pixel 5 실기기 기준 **`0.88 ms`** 오버헤드로 프레임 드롭을 방지했습니다.
- 30초 세션 리플레이를 **`26.3 KB` MP4**로 압축해 슬랙/이메일/이슈 트래커에 별도 스토리지 없이 즉시 첨부할 수 있습니다.

### 3. 개발자 옵트인 기반 네이티브 RAM 마스킹
- 민감 정보(결제 카드, 개인정보 등)가 디스크에 기록되기 전 네이티브 RAM 단계에서 마스킹되도록 설계했습니다.
- 오탐이나 과도한 블라인드를 막기 위해 **개발자 옵트인 방식**(`maskAllText` · `Modifier.retraceMask()`)으로 정밀한 마스킹 범위를 제어합니다.
