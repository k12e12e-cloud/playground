# Main

## 목적
전용비서 프로젝트의 전체 구조와 문서 네비게이션을 제공한다.

## 문서 네비게이션
- [[requirements]]: 전체 요구사항 정의
- [[00_main_server/main]]: 메인 서버 설계
- [[01_work_management/main]]: 업무 관리 앱
- [[02_journal/main]]: 일기 앱
- [[03_calendar/main]]: 캘린더 앱
- [[04_planning/main]]: 계획/목표 관리 앱
- [[03_calendar/application_design]]: 일정 관리 애플리케이션 설계
- [[03_calendar/일정 관리]]: 일정 관리 노트(프로젝트 인덱스)

## 모듈 개요
- 메인 서버: 인증, 데이터 저장, 통합 API, RAG/에이전트 허브
- 업무 관리 앱: 개인 업무 기록/조회
- 일기 앱: 개인 기록 저장/검색
- 캘린더 앱: 일정 관리/알림
- 계획/목표 관리: 목표 설정/추적

## 진행 흐름(권장)
1. [[requirements]] 확정
2. 메인 서버 MVP 정의
3. [[03_calendar/application_design]] 확장(데이터/플로우/화면)
4. 앱별 세부 설계 및 구현

## 변경 로그
- 2026-02-05: Main/Overview 통합
