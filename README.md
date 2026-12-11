<div align="center">

<img src="qflow_back/docs/qflow-header.svg" alt="Q-FLOW — Manufacturing Process Monitoring" width="100%"/>

### 마스크팩 제조 공정 실시간 모니터링 시스템

**2026.09.15 — 2026.10.16 · Team Project**

![Java](https://img.shields.io/badge/Java%2017-0D2B52?style=flat-square&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-0D2B52?style=flat-square&logo=springboot&logoColor=7DD3FC)
![JPA](https://img.shields.io/badge/Spring%20Data%20JPA-0D2B52?style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-0D2B52?style=flat-square&logo=mysql&logoColor=7DD3FC)
![React](https://img.shields.io/badge/React-0D2B52?style=flat-square&logo=react&logoColor=7DD3FC)
![Gradle](https://img.shields.io/badge/Gradle-0D2B52?style=flat-square&logo=gradle&logoColor=7DD3FC)
![Jira](https://img.shields.io/badge/Jira-0D2B52?style=flat-square&logo=jira&logoColor=7DD3FC)

</div>

## Overview

Q-FLOW는 마스크팩 제조 과정의 5단계 공정 이력과 측정 데이터를 LOT 단위로 연계하고, 이상 발생 처리 및 품질 판정을 지원하는 제조 모니터링 시스템입니다.

**단순 데이터 조회를 넘어, 공정 간 데이터 관계와 업무 조건을 반영한 생산 흐름 제어를 구현하는 것이 핵심입니다.** 실제 제조 설비 대신 서버 측 데이터 생성기로 공정별 측정 데이터를 생성하여 업무 흐름을 시뮬레이션합니다.

| 핵심 기능 | 설명 |
| --- | --- |
| LOT Traceability | LOT와 공정 실행번호를 기준으로 생산 이력 및 측정 데이터 연결 |
| Process Monitoring | 5단계 공정 진행 상태 및 생산·품질 현황 조회 |
| Anomaly Management | 활성 이상 규칙을 기준으로 측정값 판정, 알람 확인 및 조치 |
| Quality Control | 벌크 검사 승인, 최종 포장 검사, 폐기 및 완료 처리 |
| Access Control | 세션 기반 인증 및 공정별 관리자 권한 검증 |
| Simulation | 스케줄러 기반 가상 측정값 생성 및 기존 REST API 연계 |

## My Role — hsyonii

**공정 흐름 분석 · LOT 기반 데이터 조회 및 집계 · 사용자 인증 기능 개발**

| 개인 기여 | 구현 내용 | 커밋 |
| --- | --- | --- |
| 공정 데이터 연계 | 공정 실행 및 LOT 단위 조회 구조, 관련 Repository 조회 메서드 구성 | [981ad4a](https://github.com/hsyonii/qflow/commit/981ad4a) |
| 생산·품질 데이터 집계 | 포장 검사 차트 조회 및 집계 쿼리 관련 수정 | [e58bccb](https://github.com/hsyonii/qflow/commit/e58bccb) |
| 인증 로직 | 이름 기반 로그인에서 사원번호(PK) 기반 조회로 변경 | [aadd8b0](https://github.com/hsyonii/qflow/commit/aadd8b0) |
| API 연동 | 공통 CORS 설정 및 Controller 연동 개선 | [dc934dd](https://github.com/hsyonii/qflow/commit/dc934dd) |

아래 Core Engineering은 팀 프로젝트 전체의 구현 구조를 설명하며, 개인 기여와 구분합니다.

## System Architecture

```mermaid
flowchart LR
    UI["React Dashboard"] <-->|"REST / JSON · Session"| C["Spring MVC Controller"]
    subgraph BE["Spring Boot Backend"]
        A["Scheduler"] --> S["Simulation Service"]
        G["Data Generator"] --> S
        S --> R["RestClient"]
        R --> C
        C --> P["Access Policy"]
        P --> B["Business Service"]
        B --> J["JPA Repository"]
    end
    J <--> DB[("MySQL")]
    classDef core fill:#e5f3ff,stroke:#1685e8,color:#102c50
    class S,P,B,J core
```

가상 데이터 생성기도 Repository를 직접 호출하지 않고 기존 REST API를 사용합니다. 이를 통해 화면과 생성기에서 동일한 저장 및 공정 판정 로직을 재사용합니다. 이 저장소는 Spring Boot 백엔드 중심이며 React 프론트엔드 소스는 포함하지 않습니다.

## Core Engineering

### 01. LOT 기반 데이터 연계

```mermaid
flowchart LR
    A["원료 칭량"] --> B["가열/혼합"] --> C["냉각"] --> D["벌크 검사"] --> E["최종 포장 검사"]
    classDef step fill:#e5f3ff,stroke:#1685e8,color:#102c50
    class A,B,C,D,E step
```

LOT 식별자와 공정 실행 식별자를 기준으로 각 단계의 데이터를 추적합니다.

| 데이터 | 역할 |
| --- | --- |
| Batches | 생산 LOT 및 전체 생산 상태 |
| Process execution | 공정별 실행 이력과 진행 상태 |
| Material dispensing | 원료 목표량 및 실측량 |
| Sensor telemetry | 가열·냉각 공정 센서 측정값 |
| Bulk QC | 벌크 품질 검사 결과 |
| Filling packaging | 개별 제품 포장 검사 및 생산·품질 집계 |
| Anomaly rule / event | 이상 판정 기준 및 확인·조치 이력 |

### 02. 공정 전환 제어 — Process State Management

공정 종료 요청 시 다음 공정 존재 여부, 알람 조치 상태, 벌크 품질 조건을 함께 검사합니다. 조건을 충족하지 못하면 다음 공정 시작을 보류합니다.

```java
boolean alarmsHandled = checkAlarmStatus(entity);
String qcBlockReason = checkBulkQcStatus(entity);

boolean startNext = nextProcessCode != null
        && alarmsHandled
        && qcBlockReason == null;
```

공정 종료·재개·품질 승인에는 트랜잭션을 적용하고 LOT 및 실행 행을 잠금 조회하여 동시 변경에 따른 상태 불일치 위험을 줄입니다.

**Source:** [Process_execution_Service.java](qflow_back/src/main/java/springproject/service/Process_execution_Service.java)

### 03. 담당 공정 기반 권한 제어

클라이언트의 역할 정보만 신뢰하지 않고 서버 세션 및 DB의 현재 사용자 상태를 검증합니다. 공정별 변경 작업은 실행 정보에 대응하는 관리자 역할로 제한합니다.

- 미인증 요청: HTTP 401
- 비활성 계정 또는 권한 불일치: HTTP 403
- 최고관리자: 시스템 관리 및 이상 규칙 관리
- 내부 시뮬레이터: 별도 내부 인증값과 허용 작업 범위 적용

**Source:** [ApiAccessPolicy.java](qflow_back/src/main/java/springproject/config/ApiAccessPolicy.java) · [접근 권한 상세 문서](qflow_back/ACCESS_CONTROL.md)

### 04. 알람 중복 처리 및 데이터 정합성

알람 확인 및 조치 과정에서 LOT → 공정 실행 → 알람 순서로 잠금 조회하고, 잠금 이후 처리 상태를 다시 검사합니다. 이미 확인 또는 조치된 알람의 반복 확인 요청은 기존 결과를 반환합니다.

**Source:** [Anomaly_event_Service.java](qflow_back/src/main/java/springproject/service/Anomaly_event_Service.java)

### 05. 공정 시뮬레이션 및 재시도

| 구성 | 책임 |
| --- | --- |
| Scheduler | 기본 1초 간격으로 생성 서비스 호출 |
| Simulation Service | LOT·공정 상태, 대기 조건 및 미저장 요청 관리 |
| Data Generator | 공정별 가상 측정 데이터 생성 |
| Simulation API Client | 기존 REST API 호출, 저장 여부 확인 및 재전송 |

실패한 요청은 pending 상태로 유지하고 재시도 시 동일 데이터를 사용합니다. 생성기 상태는 메모리에 보관되므로 서버 재시작 후 복원되지 않습니다.

**Source:** [Simulation_Service.java](qflow_back/src/main/java/springproject/datagenerate/Simulation_Service.java) · [시뮬레이터 상세 문서](qflow_back/SIMULATION.md)

## Troubleshooting & Retrospective

### LOT 등록 재시도 이후 공정 시작 안내 누락

| 구분 | 내용 |
| --- | --- |
| Problem | LOT 저장 요청이 실패한 뒤 재시도에 성공해도 공정 시작 안내 상태가 누락될 수 있음 |
| Cause | 최초 등록 경로에서는 emit() 이후 waitingReason을 설정하지만, 재시도 경로는 savePending() 이후 즉시 반환 |
| Improvement | LOT 저장 성공 후 공통 상태 갱신 경로에서 안내 상태를 설정하도록 개선 검토 |
| Validation plan | HTTP 응답 실패 후 재시도를 재현하고 동일 LOT ID 유지 및 대기 안내 갱신 여부 검증 |

현재 저장소에서 해당 분기 구조를 확인했으며, 위 개선안은 향후 적용할 계획입니다. 수정 완료 또는 테스트 통과로 표시하지 않습니다.

**관련 코드:** [Simulation_Service.java](qflow_back/src/main/java/springproject/datagenerate/Simulation_Service.java)

### 향후 개선 방향

- 공정 종료 및 품질 판정 간 트랜잭션 경계 검토
- 실제 MySQL을 사용하는 동시 요청·실패 재시도 통합 검증
- 서버 재시작 시 시뮬레이터 상태 복원 및 저장 요청 추적 개선

## API Highlights

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | /mask/batches | LOT 목록 및 조건 검색 |
| GET | /mask/batches/{batchId} | LOT 상세 조회 |
| POST | /mask/process-executions | 공정 시작 |
| PATCH | /mask/process-executions/{execution_id}/finish | 공정 종료 및 전환 |
| PATCH | /mask/process-executions/{execution_id}/resume | 대기 공정 재개 |
| PATCH | /mask/process-executions/{execution_id}/qc-approval | 벌크 검사 승인 |
| GET | /mask/filling-packagings/summary | 생산·품질 차트 데이터 |
| GET | /mask/filling-packagings/dashboard-stats | 대시보드 집계 |
| GET | /mask/simulation/status | 시뮬레이터 상태 조회 |

## Getting Started

**Requirements:** Java 17, MySQL, Gradle Wrapper

1. 저장소를 복제합니다.
2. 개발 전용 MySQL 데이터베이스와 계정을 준비하고 application.properties의 접속 정보를 설정합니다.
3. DB 초기화 설정과 SQL 파일 경로를 확인합니다. 현재 설정에는 create-drop 및 자동 SQL 초기화가 포함되어 있으므로 운영 DB에 연결하지 마세요. 설정된 classpath SQL 파일은 현재 저장소 트리에서 확인되지 않아 실행 전 준비 또는 경로 수정이 필요합니다.
4. 아래 명령으로 백엔드를 실행합니다.

```bash
git clone https://github.com/hsyonii/qflow.git
cd qflow/qflow_back
./gradlew bootRun
```

Windows에서는 gradlew.bat bootRun을 사용합니다. 기본 서버 포트는 8080입니다. React 화면 실행에는 별도의 프론트엔드 프로젝트가 필요합니다.

### Verification

```bash
./gradlew verifyAccessPolicy
```

[AccessPolicyCheck.java](qflow_back/src/test/java/springproject/AccessPolicyCheck.java)는 DB 없이 역할 정책을 검증하는 코드입니다. 이번 문서 작성 과정에서 빌드나 테스트를 실행하지는 않았습니다.

## Repository Structure

```text
qflow_back/src/main/java/springproject/
├── config/           # 접근 정책 및 웹 설정
├── controller/       # REST API
├── service/          # 공정·품질·이상 처리 로직
├── model/
│   ├── dto/          # 요청 및 응답 데이터
│   ├── entity/       # JPA 엔티티
│   └── repository/   # 데이터 접근 및 조회
└── datagenerate/     # 공정 데이터 시뮬레이터
```

<div align="center">

<img src="qflow_back/docs/qflow-icon.png" width="48" alt="Q-FLOW"/>

**Q-FLOW · Connecting Process Data to Production Decisions**

</div>
