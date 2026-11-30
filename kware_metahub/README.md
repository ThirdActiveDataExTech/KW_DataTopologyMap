# metahub

써드파티 데이터 활용 통합 플랫폼의 다음 단계 시스템이다. 데이터 탐색 포털과 데이터허브(메타데이터 관리·검색 API, 에이전트용 도구)를 Java 백엔드와 React 프런트로 구성한다.

설계: 연결 방식 결정 전(문서 프로젝트 설계 배포본 연결 여부 미정)

## 상태

폴더만 준비했다. 기존 TypeScript 구현을 이식하기 전이며, 아래 구성은 계획이다.

## 구성(계획)

```
metahub/
├─ apps/web/          React + Vite + TypeScript 화면
├─ services/api/      Java(Spring Boot) API 서버
├─ contracts/         API 명세(OpenAPI)·데이터 스키마. 서버·화면 타입은 여기서 생성
├─ db/migrations/     DB 마이그레이션(PostgreSQL)
└─ deploy/            Dockerfile·compose·Kubernetes 매니페스트
```

## 이식 원칙

1. 기존 구현에만 있는 API 를 명세에 먼저 채워 계약을 완성한다.
2. 기존 구현으로 기준 응답 테스트를 만든다.
3. Java 구현이 같은 테스트를 통과하도록 옮긴다.
4. DB 는 기존 마이그레이션 결과를 첫 기준선으로 삼고 테이블 이름을 유지한다.
