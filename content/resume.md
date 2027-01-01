---
title: "Resume"
description: "프로덕트 중심 시니어 Android 엔지니어 (+ iOS · Rust 확장 역량) 김성빈 이력서"
summary: "프로덕트 중심 시니어 Android 엔지니어 (+ iOS · Rust 확장 역량) Sungbeen Kim의 경력과 기술"
showDate: false
showAuthor: true
showLikes: true
showReadingTime: false
showTableOfContents: true
---

> **프로덕트 중심 시니어 Android 엔지니어 (+ iOS · Rust 확장 역량)**  
> 동료의 시간을 아끼는 구조 설계와 수치로 증명되는 성능 최적화에 집중합니다. Android·iOS 네이티브 프로덕트부터 Rust 기반 시스템 도구까지 병목을 끝까지 해결합니다. ([English Resume](/resume-en/))

## 👨‍💻 Work Experience

### 벤디스 (Vendys) <span class="resume-chip">2025.05.26 ~ 현재</span>

<div class="resume-company-frame">
<ul>
  <li><code>식권대장</code> 앱 개발 및 유지보수
    <ul>
      <li><strong>Android · iOS 네이티브 양 플랫폼 직접 개발로 제품 출시 속도·동작 일관성 확보:</strong> 단일 플랫폼에 머물지 않고 식권대장 Android(Kotlin)·iOS(Swift) 네이티브 앱을 모두 직접 구현하며, 두 네이티브 앱 간 동작 편차가 잦은 핵심 플로우(위치 기반 탐색·배달 주문·인증/토큰 갱신·공통 에러 처리)의 설계 기준을 맞춰 QA 회귀 및 플랫폼 간 불일치 이슈를 구조적으로 해소</li>
      <li><strong>네이티브 앱 공용 CI/CD 및 무중단 단계적 배포(Staged Rollout) 파이프라인 고도화:</strong> Android·iOS 배포 과정의 수동 개입과 환경 의존성 문제를 줄이기 위해 GitHub Actions·Fastlane 기반 공용 파이프라인을 정비하고, Intel/ARM64 빌드 러너 분리·서명 자동화·이슈 트래커 연동으로 릴리즈 안정성과 배포 재현성 확보</li>
      <li><strong>결제 핵심 플로우 회귀 방지를 위한 네이티브 E2E·단위 테스트 CI 통합:</strong> 매출과 직결되는 결제·결제 취소 시나리오의 배포 전 검증 리스크를 줄이기 위해 Android·iOS 네이티브 E2E 및 단위 테스트를 CI에 통합하고, 비정상 종료·중복 처리·시스템 팝업 등 엣지 케이스를 자동 검증 체계로 편입</li>
    </ul>
  </li>
</ul>
</div>

### TBU <span class="resume-chip">2022.01.10 ~ 2025.05.21</span>

<div class="resume-company-frame">
<ul>
  <li><code>elecvery</code> Android · WearOS · Android Auto 앱 개발 및 아키텍처 개선
    <ul>
      <li><strong>멀티모듈 아키텍처 전환으로 단일 파일 수정 빌드 시간 45% 단축 (3분 → 1분 40초):</strong> Clean Architecture 기반 멀티모듈 리팩터링(기여도 70%)으로 모듈 간 의존성을 분리하고, Phone·WearOS 간 코드 재활용 기반 확보 (<a href="/posts/work/multi-module-refactoring/">상세 글</a>)</li>
      <li><strong>코루틴 병렬화 및 지도 렌더링 최적화로 초기 렌더링 시간 63% 단축 (1.5초 → 0.55초):</strong> 순차 API 호출을 <code>async</code>/<code>awaitAll</code> 병렬 파이프라인으로 전환하고, 충전소 지도 View 마커를 <code>Bitmap</code>/<code>Canvas</code> 렌더링으로 교체해 Main Thread 부하 완화</li>
      <li><strong>Jenkins AI PR 자동화 · CI 표준화로 코드 리뷰 소요 시간 40%+ 단축:</strong> 커밋·변경 파일 기반 AI PR 초안 자동 생성 파이프라인(기여도 100%)과 <code>ktlint</code> CI 연동을 구축해 리뷰 품질·속도 개선 (<a href="/posts/work/jenkins-pr-automation/">상세 글</a>)</li>
    </ul>
  </li>
</ul>

<details class="resume-collapsible">
  <summary class="resume-collapsible__summary">기타 Elecvery 상세 기여 보기 (멀티 폼팩터 · 마이그레이션 · 자동화)</summary>
  <div class="resume-collapsible__content">
  <div class="resume-frame resume-frame--flat">

- **WearOS · Android Auto 멀티 폼팩터 상용화:** WearOS 워치앱(`MessageClient`/`DataClient`, 컴플리케이션, 기여도 100%) 및 Android Auto POI(`MapWithContentTemplate`) 구현 ([워치앱 글](/posts/work/watch-app/))
- **XML → Jetpack Compose 점진적 마이그레이션 (기여도 50%):** 반복 UI 코드와 디버깅 비용 절감 ([상세 글](/posts/work/xml-to-compose/))
- **실시간 채팅 기능 개발 (기여도 100%):** WebSocket/API/로컬 DB 동기화 및 네트워크 불안정 재연결 전략 설계 ([상세 글](/posts/work/chat-feature/))
- **글로벌 앱 대응 & 디자인 토큰 자동화 (기여도 100%):** `traduora` 및 디자인 토큰 변경을 Custom Gradle Task로 자동 동기화 ([글로벌 대응](/posts/work/global-app-localization/) · [디자인 토큰](/posts/work/design-token/))
- **운영 안정성 · UX 기반 구축:** Apple 로그인 연동(Firebase Auth), 시맨틱 컬러 기반 다크모드 적용, Amplitude 이벤트 로깅 체계 구축 ([다크모드](/posts/work/dark-mode/) · [Amplitude](/posts/work/amplitude/))

</div>
</div>
</details>
</div>

### BOXNET <span class="resume-chip">2020.05.06 ~ 2021.12.31</span>

<div class="resume-company-frame">
<ul>
  <li>B2B AndroidTV 앱 <code>PlayInTV</code>(LeanBack API/UI), QR 스캐너 앱 <code>씨네호텔</code>(ZXing), 웹툰 플랫폼 <code>애니툰</code> 개발 및 유지보수</li>
  <li>BLE Beacon 기반 건설현장 출퇴근 관리 앱 <code>근태도우미</code> 프로토타입 개발</li>
</ul>
</div>

## 🚀 Featured Systems & Open Source

### Retrace — Zero-Infra Rust Mobile Flight Recorder SDK <span class="resume-chip">2026 ~ 진행중</span>

<div class="resume-company-frame">
<ul>
  <li>Android(API 21+)·iOS(13+) 크래시 직전 30초를 <code>26.3 KB</code> MP4로 기록하는 제로인프라 Rust SDK 설계·배포</li>
  <li>네트워크 코드 <strong>0줄</strong> · Android <code>uses-permission</code> <strong>0개</strong> · Pixel 5 기준 핫패스 <strong>0.88 ms</strong> 달성</li>
  <li>개발자 옵트인 RAM 마스킹(<code>maskAllText</code> · <code>Modifier.retraceMask()</code>)으로 디스크 기록 전 민감 정보 차단</li>
  <li>Maven Central / SwiftPM XCFramework <code>v0.1.1</code> 배포 · <a href="/projects/retrace/">케이스 스터디</a> · <a href="https://github.com/retrace-sdk/retrace">GitHub</a></li>
</ul>
</div>

### DroidToMac Mic — Rust Low-Latency Wireless Mic <span class="resume-chip">2026 ~ 진행중</span>

<div class="resume-company-frame">
<ul>
  <li>Zero-allocation Rust 오디오 엔진(<code>rtrb</code>, 20–80 ms 적응형 지터 버퍼, PLC, EMA+PI 클럭 드리프트 보정) 직접 구현</li>
  <li>Android 16 KB ELF 정렬 JNI + macOS Universal Binary(<code>x86_64</code>+<code>arm64</code>) CoreAudio HAL 네이티브 연동</li>
  <li>4자리 PIN 신뢰 페어링·로컬 LAN UDP 세션 게이트 구현 및 Google Play Alpha 트랙 배포 · <a href="/projects/droidtomac-mic/">케이스 스터디</a> · <a href="https://github.com/droidtomac/droidtomac-mic">GitHub</a></li>
</ul>
</div>

## 🚴‍♂️ Side Projects & Library

### Chac · 모두의 보관함 · 플리 · ClickableText
<div class="resume-company-frame">
<ul>
  <li><strong>Chac (2026.01 ~ 2026.02):</strong> 촬영 시간·위치 메타데이터 기반 2단계 클러스터링 자동 앨범 생성 앱 (Android 기여도 70%) · <a href="/projects/chac/">상세</a></li>
  <li><strong>모두의 보관함 (2025.04 ~ 진행중):</strong> 전국 무인 보관함 정보 제공 앱 (Supabase Auth/Storage) · <a href="/projects/everyones-locker/">상세</a></li>
  <li><strong>ClickableText (2024.10 ~ 진행중):</strong> Jetpack Compose 연속 텍스트 내 특정 구간 클릭 액션 라이브러리 · <a href="/library/clickable-text/">상세</a></li>
  <li><strong>플리 (2020.09 ~ 2024.06):</strong> 프로젝트 팀 매칭 서비스 개발·운영 (Firebase Firestore) · <a href="/projects/plie/">상세</a></li>
</ul>
</div>

## 🔨 Skills

| Category | Stack |
| --- | --- |
| Primary (Android) | `Kotlin`, `Jetpack Compose`, `Coroutines / Flow`, `Hilt`, `WorkManager`, `Clean Architecture`, `Gradle Build-Logic`, `WearOS`, `Android Auto` |
| Native Expansion | `Swift`, `SwiftUI`, `Rust`, `JNI / C-FFI`, `Kotlin Multiplatform (KMP)`, `CoreAudio HAL`, `16 KB ELF Alignment` |
| CI / Automation | `GitHub Actions`, `Fastlane`, `Jenkins`, `Custom Gradle Tasks`, `E2E Testing`, `MCP` |
| Data / Networking | `Room`, `DataStore`, `OkHttp3`, `Ktor Client`, `WebSocket` |
