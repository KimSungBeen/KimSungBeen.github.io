---
title: "Retrace — 제로인프라 Rust 모바일 Flight Recorder SDK"
description: "기술 케이스 스터디 · 오픈소스 모바일 SDK"
summary: "왜 네트워크 코드 0줄·권한 0개·Rust mmap·옵트인 RAM 마스킹으로 크래시 직전 30초를 26.3 KB MP4로 기록했는가"
date: 2026-12-26
showDate: true
showAuthor: false
tags: ["Rust", "Android", "iOS", "FFI", "SDK", "Case-Study"]
---

## 1. 문제 정의 (Problem)

프로덕션 모바일 장애 대응에서 가장 비싼 병목은 **재현 불가**입니다. Crashlytics 스택 트레이스만으로는 사용자가 크래시 직전 어떤 화면에서 어떤 버튼을 눌렀는지 알 수 없고, 기존 상용 세션 리플레이 SDK는 다음 3가지 도입 장벽을 갖습니다.

1. **인프라·비용 부담:** 별도 수집 서버·스토리지·과금 플랜이 필수
2. **보안·권한 심사 부담:** SDK 내부 네트워크 통신과 추가 권한 요구로 금융·커머스 앱 도입 난항
3. **런타임 오버헤드:** 메인 스레드 캡처·인코딩 부하로 프레임 드롭 유발

**목표:** 별도 서버 없이(Zero-Infra), 크래시·ANR·버그 리포트 직전 30초를 `26.3 KB` 수준 경량 비디오로 추출해 기존 업무 채널(Slack·Discord·Email·Jira)로 바로 전달하는 오픈소스 SDK 설계.

- **GitHub:** [retrace-sdk/retrace](https://github.com/retrace-sdk/retrace)
- **배포:** Maven Central (`io.github.retrace-sdk:retrace-android:0.1.1`) · SwiftPM XCFramework (`v0.1.1`)
- **타겟:** Android (API 21+, 16 KB ELF 정렬) · iOS (13+)

---

## 2. 핵심 아키텍처 의사결정 및 트레이드오프 (Decisions & Trade-offs)

### 결정 1. 왜 네트워크 코드 0줄 · Android `uses-permission` 0개를 택했는가?
- **대안 비교:** SDK에 업로드 클라이언트(HTTP/S3)를 내장하면 초기 설정은 편해지지만, 보안 감사 대상이 되고 백엔드 장애·재시도·인증 토큰 관리가 SDK 복잡도를 폭발시킵니다.
- **판단:** SDK는 오직 **온디바이스 기록과 경량 파일(`.mp4`/`.webp`) 생성**에만 집중하도록 경계를 잘랐습니다. 전송은 앱의 `onCrashReplay` 훅이나 OS 기본 공유 시트/이메일 컴포저에 위임해 **네트워크 코드 0줄·Android 권한 0개**를 달성했습니다.

### 결정 2. 왜 Rust `mmap` 링 버퍼 코어(`retrace-core`)로 통합했는가?
- **대안 비교:** Android(Kotlin)와 iOS(Swift)에 각각 캡처·버퍼링·인코딩 로직을 중복 구현하면 크래시 시 메모리 손실 처리와 파일 포맷 정합성을 유지하기 어렵습니다.
- **판단:** 크래시 직전 프레임이 프로세스 종료와 함께 날아가지 않도록 **Rust `mmap` 기반 링 버퍼**를 단일 네이티브 코어로 구현하고, Android(JNI, 16 KB ELF 정렬)와 iOS(SwiftPM XCFramework)에서 공유했습니다.

### 결정 3. 왜 자동 마스킹이 아닌 개발자 옵트인 RAM 마스킹을 선택했는가?
- **트레이드오프:** 휴리스틱 기반 "자동 마스킹"은 결제·개인정보 화면에서 누락(False Negative)이 치명적이거나, 반대로 일반 UI 텍스트까지 가려 디버깅 가치를 훼손(False Positive)합니다.
- **판단:** 픽셀이 디스크에 기록되기 전 네이티브 RAM 단계에서 마스킹하되, 제어권은 **개발자 옵트인 방식**(`maskAllText` · `Modifier.retraceMask()`)으로 명시화해 예측 가능성과 보안 신뢰도를 동시에 확보했습니다.

---

## 3. 정량 검증 및 결과 (Benchmarks & Results)

- **핫패스 오버헤드:** Pixel 5 실기기 기준 **`0.88 ms`** (프레임 버짓 16.6 ms 대비 5% 수준)
- **출력 용량:** 크래시 직전 30초 리플레이 **`26.3 KB` MP4** (별도 스토리지 서버 없이 Slack/Email/Jira 직접 첨부 가능)
- **정식 배포:** Maven Central (`v0.1.1`) 및 SwiftPM XCFramework (`v0.1.1`) 공개 배포 완료
