---
title: "DroidToMac Mic — Rust 기반 저지연 무선 Android-to-macOS 마이크"
description: "크로스플랫폼 오디오 시스템 프로젝트"
summary: "Zero-allocation Rust 오디오 코어와 CoreAudio HAL·16 KB 정렬 JNI로 구현한 로컬 LAN 무선 마이크"
date: 2027-01-01
showDate: true
showAuthor: false
tags: ["Rust", "Android", "macOS", "Audio", "JNI", "CoreAudio", "Cross-Platform"]
---

## 개요

**DroidToMac Mic**은 Android 스마트폰을 macOS의 저지연 무선 외장 마이크로 활용할 수 있게 해주는 크로스플랫폼 오디오 시스템입니다. 클라우드나 계정 없이 100% 로컬 Wi-Fi(LAN UDP)로 동작하며, Google Play Alpha 트랙 배포를 진행했습니다.

- **GitHub:** [droidtomac/droidtomac-mic](https://github.com/droidtomac/droidtomac-mic)
- **플랫폼:** Android (API 26–36, Google Play Alpha) · macOS 13.0+ Universal Binary (`x86_64` + `arm64`)

## 핵심 구현

### 1. Zero-Allocation Rust 오디오 엔진
- Lock-free SPSC 링 버퍼(`rtrb`), 패킷 재정렬 및 PLC를 포함한 적응형 지터 버퍼(20–80 ms), EMA+PI 클럭 드리프트 보정(Cubic Hermite 리샘플링), 클릭 노이즈 방지용 5 ms 게인/뮤트 램프를 Rust 코어로 직접 구현했습니다.

### 2. Android(JNI) ↔ macOS(CoreAudio HAL) 크로스플랫폼 브릿지
- **Android:** `AudioRecord` 48 kHz PCM16, Foreground Service, `NsdManager` 자동 탐색, Android 14–17 대응 **16 KB ELF 페이지 정렬**(`0x4000`) JNI 라이브러리(`droidtomac-android-ffi`).
- **macOS:** Swift/SwiftUI 메뉴바 앱, Bonjour 자동 탐색, `x86_64`+`arm64` Universal Binary, BlackHole 2ch 가상 오디오 드라이버 연동 CoreAudio HAL 라우팅.

### 3. 4자리 PIN 신뢰 페어링 및 패킷 게이트
- 최초 연결 시 4자리 PIN 검증(60초 TTL, 최대 5회 시도, 상수 시간 비교)과 128-bit 재연결 토큰을 발급하고, Rust 수신단에서 `(source IP, session_id)` 단위로 비인가 패킷을 엄격히 차단합니다.
