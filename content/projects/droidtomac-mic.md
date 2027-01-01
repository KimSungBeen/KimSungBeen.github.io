---
title: "DroidToMac Mic — Rust 기반 저지연 무선 Android-to-macOS 마이크"
description: "기술 케이스 스터디 · 크로스플랫폼 오디오 시스템"
summary: "왜 Zero-allocation Rust 오디오 코어·16 KB ELF 정렬 JNI·CoreAudio HAL·로컬 LAN PIN 게이트를 설계했는가"
date: 2027-01-01
showDate: true
showAuthor: false
tags: ["Rust", "Android", "macOS", "Audio", "JNI", "CoreAudio", "Case-Study"]
---

## 1. 문제 정의 (Problem)

스마트폰을 데스크톱 무선 마이크로 활용하려는 기존 도구들은 대개 **① Wi-Fi 패킷 지터·클럭 드리프트로 인한 음끊김/지연 누적, ② JVM/GC 스파이크에 의한 오디오 글리치, ③ 클라우드 경유·불투명한 로컬 네트워크 보안** 문제를 겪습니다.

**목표:** 계정·클라우드 없이 100% 로컬 Wi-Fi(LAN UDP)로 동작하면서, 장시간 통화·녹음에서도 클릭 노이즈나 지연 누적 없이 안정적인 오디오 스트리밍을 제공하는 Android ↔ macOS 네이티브 시스템 설계.

- **GitHub:** [droidtomac/droidtomac-mic](https://github.com/droidtomac/droidtomac-mic)
- **배포:** Android Google Play Alpha 트랙 · macOS 13.0+ Universal Binary (`x86_64` + `arm64`)

---

## 2. 핵심 아키텍처 의사결정 및 트레이드오프 (Decisions & Trade-offs)

### 결정 1. 왜 Zero-Allocation Rust 오디오 코어를 직접 구현했는가?
- **병목:** 실시간 오디오 콜백(10 ms 프레이밍) 경로에서 힙 할당·락 경합·GC가 발생하면 즉시 팝 노이즈와 드롭아웃으로 이어집니다.
- **판단:**
  - Lock-free SPSC 링 버퍼(`rtrb`)로 오디오 스레드 무잠금(Lock-free) 파이프라인 구성
  - 패킷 재정렬 및 손실 보간(PLC)을 포함한 **20–80 ms 적응형 지터 버퍼** 구현
  - 송신기(Android)와 수신기(macOS) 크리스탈 오차로 발생하는 지연을 막기 위해 **EMA + PI 클럭 드리프트 보정(Cubic Hermite 리샘플링)** 및 5 ms 클릭 방지 게인/뮤트 램프 적용

### 결정 2. Android 16 KB ELF 정렬 JNI + macOS Universal Binary CoreAudio HAL
- **Android:** `AudioRecord` 48 kHz PCM16, Foreground Service, `NsdManager` 자동 탐색, Android 14–17 기기 호환을 위한 **16 KB ELF 페이지 정렬(`0x4000`)** JNI 라이브러리(`droidtomac-android-ffi`) 검증.
- **macOS:** Intel(`x86_64`)과 Apple Silicon(`arm64`)을 단일 번들로 지원하는 Universal Binary Swift/SwiftUI 메뉴바 앱과 CoreAudio HAL(BlackHole 2ch 가상 입력 라우팅) 연동.

### 결정 3. 왜 4자리 PIN 신뢰 페어링과 Rust 패킷 게이트를 두었는가?
- **리스크:** 공용·사내 LAN에서 단순 UDP 포트 개방은 무단 오디오 주입 위험이 있습니다.
- **판단:** 최초 연결 시 AirPlay 방식의 4자리 PIN 검증(60초 TTL, 최대 5회 시도, 상수 시간 비교)과 128-bit 영속 재연결 토큰을 발급하고, Rust 수신단에서 `(source IP, session_id)` 단위로 비인가 패킷이 CoreAudio에 도달하기 전 차단하도록 설계했습니다.

---

## 3. 결과 (Delivery)

- Android **Google Play Alpha** 트랙 배포 및 macOS **Universal Binary (`x86_64` + `arm64`)** 릴리즈 패키징 완료
- 외부 의존성·계정·클라우드 없는 100% 로컬 LAN 실시간 오디오 파이프라인 구축
