# MOA 재해복구 대응 고가용성 DB 구성 보고서

## **☁️  개요**
본 문서는 MOA 서비스의 데이터베이스 인프라에 고가용성(High Availability) 구조를 적용하고,  
장애 발생 시 서비스 중단 없이 트래픽이 이중화된 DB로 자동 전환되도록 구성한 내용을 정리한 것이다.

MySQL 기반의 마스터–리플리카 구조를 수동으로 구성하고,  
HAProxy를 통해 애플리케이션 단에서 장애 인지 없이 자동 라우팅되도록 구현하였다.  
본 구성을 통해 단일 DB 장애 상황에서도 무중단 트랜잭션 처리가 가능함을 검증하였다.

<br></br>

## **☁️ 운영 구축 목표 및 구성도**

### 운영 구축 목표
- MySQL 마스터–리플리카 복제 환경 구성
- HAProxy를 통한 자동 라우팅 설정
- AZ, 리전 간 DB 장애 시 무중단 전환 시나리오 검증

### 시스템 구성도
[APP] ─▶ [HAProxy] <br></br>
├──▶ [DB1 (Master)] <br></br>
└──▶ [DB2 (Replica)] <br></br>

<br></br>

## **☁️ 시스템 구성**

### 인스턴스 구성

| 역할     | 호스트명       | 프라이빗 IP  | 주요 소프트웨어       |
|----------|----------------|---------------|------------------------|
| HAProxy  | proxy          | 10.0.1.10     | HAProxy 2.6            |
| DB1      | db-master      | 10.0.1.11     | MySQL 8.0 (Master)     |
| DB2      | db-replica     | 10.0.1.12     | MySQL 8.0 (Replica)    |

### 네트워크 및 보안 그룹

| 항목 | 설정 내용 |
|------|-----------|
| VPC  | 단일 프라이빗 서브넷 구성 |
| 보안 그룹 | DB는 HAProxy IP만 허용, HAProxy는 APP 서버 IP만 허용 |

<br></br>

## **☁️ MySQL 마스터–리플리카 구성**

### 설정 파일 (`mysqld.cnf`)
- `server-id`, `log-bin`, `read-only` 등 설정

### 복제 계정 생성 및 복제 설정
```sql
CREATE USER 'replica'@'%' IDENTIFIED BY 'password';
GRANT REPLICATION SLAVE ON *.* TO 'replica'@'%';

-- DB1에서 master log 위치 확인
SHOW MASTER STATUS;

-- DB2에서 복제 시작
CHANGE MASTER TO ...;
START SLAVE;
```
<br></br>

## ☁️ **HAProxy 구성 및 헬스체크**
### HAProxy 설치 및 설정 예시
```haproxy
listen mysql-cluster
  bind *:3306
  mode tcp
  option mysql-check user haproxy_check
  server db1 10.0.1.11:3306 check
  server db2 10.0.1.12:3306 check
```

```SQL
CREATE USER 'haproxy_check'@'%' IDENTIFIED BY 'password';
```

<br></br>

## **☁️ 장애 시나리오 테스트**

| 테스트 시나리오 | 기대 결과 |
|------------------|------------|
| DB1(MySQL Master) 종료<br>`sudo systemctl stop mysql` | HAProxy가 자동으로 DB2로 라우팅 전환 |
| DB1 재시작 후 복구<br>`sudo systemctl start mysql` | 기존 마스터로 복귀되지 않음 (리플리카 유지) |
| HAProxy 로그 확인 | 장애 감지 및 서버 제외 로그 출력 확인 |
| APP에서의 DB 연결 테스트 | 사용자 입장에서 연결 오류 없이 지속적 요청 처리 가능 |
| DB2를 마스터로 수동 승격 | 필요 시 `STOP SLAVE; RESET SLAVE ALL; SET GLOBAL read_only = OFF;` 수행 |

- 실제 테스트에서 HAProxy는 DB1이 비정상 상태일 경우 자동으로 DB2로 트래픽을 넘김
- MySQL 리플리카는 `read_only` 설정으로 쓰기 금지 상태 유지됨
- DB2를 마스터로 전환하면 `read_only = OFF`로 바꿔야 하며, 복제 재구성 필요

<br></br>

## **☁️ 운영 평가 및 개선 방향**

### 운영 평가

- HAProxy + MySQL 리플리카 구조를 통해 단일 DB 인스턴스 장애 시에도 서비스 중단 없이 처리 가능한 구조가 구현되었음
- 장애 시 HAProxy가 비정상 노드를 감지하고, 리플리카로 자동 전환하는 동작이 정상적으로 수행되었으며, 애플리케이션 관점에서의 연결 실패는 발생하지 않음
- 수동 복제 구성 기반이었음에도 불구하고, 운영 환경에 준하는 장애 대응 효과를 확인할 수 있었음

### 향후 개선 방향

| 항목 | 개선 방향 |
|------|-----------|
| 단일 HAProxy 장애 대응 | Keepalived 또는 LVS 기반의 HAProxy 이중화 구성 적용 검토 |
| 자동 승격 기능 도입 | Orchestrator 등의 MySQL 클러스터 관리 도구를 활용하여 장애 시 자동으로 마스터 승격 |
| 운영 가시성 확보 | Prometheus + Grafana 기반의 모니터링 시스템 구축 및 장애 시 알림 연동 |
| 클라우드 확장성 대응 | 추후 RDS 전환 시 Multi-AZ 및 Read Replica 구성으로 무중단 고가용성 전환 가능성 확보 |

> 본 구축을 통해 MOA 서비스의 DB 인프라에 대해 재해복구 및 고가용성 구조의 초기 기반을 마련하였으며,  
> 향후 매니지드 환경 전환 시에도 중단 없는 마이그레이션이 가능하도록 아키텍처 설계 경험을 내재화하였다.

(추후 캡처화면 업로드 예정)