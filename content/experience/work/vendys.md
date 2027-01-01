---
title: "벤디스 (Vendys)"
description: "Senior Android Engineer (Android · iOS Native)"
summary: "식권대장 Android·iOS 네이티브 개발 및 모바일 CI/CD·결제 E2E 자동화"
date: 2025-05-26
showDate: true
showAuthor: false
---

## 기간

`2025.05.26 ~ 현재`

## 역할

- 식권대장 앱 개발 및 유지보수 (Android · iOS 네이티브)

## 주요 기여

- **Android · iOS 네이티브 양 플랫폼 직접 개발로 제품 출시 속도·동작 일관성 확보:** 단일 플랫폼에 머물지 않고 식권대장 Android(Kotlin)·iOS(Swift) 네이티브 앱을 모두 직접 구현하며, 두 네이티브 앱 간 동작 편차가 잦은 핵심 플로우(위치 기반 탐색·배달 주문·인증/토큰 갱신·공통 에러 처리)의 설계 기준을 맞춰 QA 회귀 및 플랫폼 간 불일치 이슈를 구조적으로 해소
- **네이티브 앱 공용 CI/CD 및 무중단 단계적 배포(Staged Rollout) 파이프라인 고도화:** Android·iOS 배포 과정의 수동 개입과 환경 의존성 문제를 줄이기 위해 GitHub Actions·Fastlane 기반 공용 파이프라인을 정비하고, Intel/ARM64 빌드 러너 분리·서명 자동화·이슈 트래커 연동으로 릴리즈 안정성과 배포 재현성 확보
- **결제 핵심 플로우 회귀 방지를 위한 네이티브 E2E·단위 테스트 CI 통합:** 매출과 직결되는 결제·결제 취소 시나리오의 배포 전 검증 리스크를 줄이기 위해 Android·iOS 네이티브 E2E 및 단위 테스트를 CI에 통합하고, 비정상 종료·중복 처리·시스템 팝업 등 엣지 케이스를 자동 검증 체계로 편입
