---
title: "벤디스 (Vendys)"
description: "Senior Android Engineer (Android · iOS Native)"
summary: "식권대장 Android·iOS 네이티브 1인 병행 개발 및 공용 CI/CD·결제 E2E 자동화"
date: 2025-05-26
showDate: true
showAuthor: false
---

## 기간

`2025.05.26 ~ 현재`

## 역할

- 식권대장 앱 개발 및 유지보수 (Android · iOS 네이티브)

## 주요 기여

- **Android · iOS 2개 네이티브 플랫폼 1인 동시 개발로 양 OS 동시 출시 및 불일치 해소:** 단일 플랫폼에 머물지 않고 식권대장 Android(Kotlin)·iOS(Swift) 네이티브 앱의 핵심 플로우(위치 기반 탐색·배달 주문·인증/토큰 갱신·공통 에러 처리)를 1인이 병행 구현해 플랫폼 간 핸드오프 대기 없이 양 OS 동시 출시 및 QA 동작 불일치 이슈를 구조적으로 해소
- **네이티브 공용 CI/CD 파이프라인 통합으로 릴리즈당 수동 개입(약 30분+)을 워크플로 1회 실행으로 단축:** Android·iOS 배포의 반복 수동 작업(빌드·서명·이슈 트래커 전이·배포 공지)을 GitHub Actions·Fastlane 공용 파이프라인으로 통합하고, Intel/ARM64 빌드 러너 분리·단계적 배포(Staged Rollout) 안전장치를 구축해 배포 재현성과 릴리즈 안정성 확보
- **핵심 결제·취소 네이티브 E2E·단위 테스트 CI 통합으로 배포 전 회귀 검증 자동화:** 매출과 직결되는 결제·결제 취소·인증 핵심 시나리오를 Android·iOS 네이티브 E2E 및 단위 테스트로 자동화해 CI 파이프라인에 편입, 릴리즈 전 수동 회귀 검증 부담을 줄이고 크래시·중복 취소·시스템 팝업 등 엣지 케이스를 배포 전 사전 차단
