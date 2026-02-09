# Application Design

## 목적
전용비서의 일정 관리 기능을 안정적으로 운영하고, 입력/조회/알림 흐름을 명확히 정의한다.

## 범위
- 일정 생성, 수정, 취소
- 반복 일정
- 알림(푸시/이메일/캘린더 연동)
- 검색 및 필터

## 사용자 유형
- 개인 사용자(단일 사용자, self-management)

## 핵심 사용자 시나리오
- 사용자가 빠르게 일정을 추가하고 알림을 설정한다.
- 반복 일정이 자동으로 생성되고 변경 사항이 반영된다.

## 기능 요구사항
- 일정 CRUD
- 반복 규칙(주/월/년 단위)
- 알림 시간 다중 설정
- 충돌 감지 및 대체 시간 제안
- 태그/카테고리
- 외부 캘린더 동기화(옵션)

## 데이터 모델(요약)
- Event: id, title, start_at, end_at, timezone, location, description
- Recurrence: rule, exceptions
- Reminder: channel, offset
- Calendar: id, name, owner_id, visibility

## DB
- 저장소: 관계형 DB (PostgreSQL 기준)
- 인덱스: (calendar_id, start_at), (owner_id, updated_at)
- 정합성: 외래키 제약 + 삭제 시 연쇄 옵션 검토
- 단일 사용자 구조: tenant_id/조직 스키마 불필요
- 백업/보존: 일일 백업, 30일 보존

### Table: schedules
| 컬럼명 | 타입 | 설명 |
| :--- | :--- | :--- |
| id | UUID / INT | 기본키 (PK) |
| title | VARCHAR(255) | 일정 제목 (예: "AI 프로젝트 기획 회의") |
| description | TEXT | 상세 내용 (RAG의 주요 텍스트 소스) |
| category | VARCHAR(50) | 업무, 개인, 프로젝트 등 분류 |
| start_time | TIMESTAMP | 시작 일시 |
| end_time | TIMESTAMP | 종료 일시 |
| location | VARCHAR(255) | 장소 (오프라인/온라인 링크) |
| priority | INT | 우선순위 (1~5) |
| status | VARCHAR(20) | 대기, 진행중, 완료, 취소 |
| created_at | TIMESTAMP | 생성 시간 |

## 화면/흐름
- 캘린더 뷰 → 일정 상세 → 편집
- 일정 생성 모달 → 반복/알림 설정 → 저장
- 공유 설정 → 초대 발송 → 응답 수집

## 권한
- 단일 사용자: 본인만 생성/수정/조회

## 알림 정책
- 기본 알림: 시작 30분 전
- 다중 알림 허용(최대 3개)
- 시간대 변경 시 알림 시간 재계산

## 오류/예외
- 중복 일정 충돌 시 경고
- 외부 캘린더 동기화 실패 시 재시도
- 반복 규칙 예외 처리

## 비기능 요구사항
- 일정 생성 1초 이내 응답
- 알림 지연 1분 이내
- 99.9% 가용성 목표

## 의존성
- 알림 서비스
- 캘린더 동기화 API
- 사용자/권한 서비스

## 오픈 이슈
- 외부 캘린더 제공자 우선순위
- 알림 채널 기본값 정책
