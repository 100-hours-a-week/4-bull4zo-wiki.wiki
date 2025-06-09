# 개요
기존 서비스 메트릭 모니터링 구성에서 더 나아가 Transaction 단위의 상세 모니터링과 DB 호출 내용 등 애플리케이션 전반적 상세 모니터링을 위해 **APM(Application Monitoring)** 을 구성 및 설치하는 과정을 정리한 문서이다.
<br><br/>
APM을 통해 전체 호출의 흐름을 파악하고 각 단계별 지연시간을 시각적으로 모니터링 함으로써 병목지점의 확인과 처리량 기반, 또는 높은 지연시간을 근거로 수정해야 할 API를 확인할 수도 있다.

# 구성
![image](https://github.com/user-attachments/assets/f2591014-81cf-4ef5-8e8b-298c53cabed3)

## Elastic stack 구성
구성 요소 | 설명 | 비고
---- | ---- | ----
**APM Agent** | - HTTP 트랜잭션, DB 쿼리, 외부 호출, 에러 등을 자동 추적 <br> - JVM 메트릭, GC, 메모리, 스레드 등 시스템 지표 수집 | Java의 경우, javaagent를 통한 bytecode instrumentation을 통해 작동 <br> - 코드 수정 없이 method-level의 트랜잭션 추적이 가능하다
**APM Server** | - Agent에서 수신한 데이터를 ElasticSearch에 전달하는 중간 단계 역할 <br> - 수신한 Transaction, Error, Metric을 정제하고 인코딩하여 ElasticSearch로 전송 | - 보안, 버퍼링, 이벤트 필터링, 압축 처리 등의 역할을 추가 제공
**ElasticSearch** | - APM 데이터 저장소 역할 <br> - apm-transaction-, apm-span-, apm-error-, metrics- 형태의 데이터 처리 |    
**Kibana** | - 시각화 도구 <br> | 

---
> ### Bytecode Instrumentation
> 자바 프로그램 컴파일 시, .java 는 .class 파일로 바뀌고 .class 파일은 **바이트코드**로 구성되어 JVM이 실행
> <br>
> Bytecode Instrumentation은 이 바이트코드에 **추가적인 코드(로직)** 을 삽입하여, 실행 중에 동작을 감시하거나 수정하도록 한다.
> <br>
> 이를 통해 기존 코드에는 없는 로깅, 모니터링, 트레이싱 기능을 Runtime에 삽입할 수 있다.
---

# 설치 과정
## Dockerfile 수정 및 환경변수 추가
```dockerfile
COPY --from=docker.elastic.co/observability/apm-agent-java:latest \
/usr/agent/elastic-apm-agent.jar \
/elastic-apm-agent.jar

CMD ["java", "-javaagent:/elastic-apm-agent.jar", "-jar", "app.jar"]

# 해당 내용 수정 및 추가
```
```
ELASTIC_APM_SERVER_URL=[서버 주소]
ELASTIC_APM_SERVICE_NAME=[서비스명]
ELASTIC_APM_ENVIRONMENT=[환경 설정]
```
![ElasticAPM drawio](https://github.com/user-attachments/assets/9eddbb6b-c8b0-4f9b-a464-5f64ef861654)
## 필요 요소 설치
### ElasticSearch 설치
```bash
sudo docker run -d --name elasticsearch --network host \
  -e discovery.type=single-node \
  -e xpack.security.enabled=true \
  -e ELASTIC_PASSWORD=changeme \
  -e network.host=0.0.0.0 \
  -e xpack.security.transport.ssl.enabled=false \
  -e "ES_JAVA_OPTS=-Xms1g -Xmx1g" \
  docker.elastic.co/elasticsearch/elasticsearch:8.13.0
```

### 서비스 토큰 발행
```bash
curl -u elastic:changeme -X POST http://localhost:9200/_security/service/elastic/kibana/credential/token
```

- Kibana 활성화를 위한 토큰

### APM-Server 실행
```
sudo docker run -d --name apm-server --network host \
  docker.elastic.co/apm/apm-server:8.13.0 \
  --E output.elasticsearch.hosts=["http://127.0.0.1:9200"] \
  --E output.elasticsearch.username=elastic \
  --E output.elasticsearch.password=changeme \
  --E apm-server.host=0.0.0.0:8200
```

- `config` 파일과의 혼선으로 인해 오류 발생을 방지하기 위해 `--E` 옵션을 통해 강제 환경 변수 주입

### Kibana 실행
```bash
docker run -d --name kibana --network host \
  -e ELASTICSEARCH_HOSTS=http://34.22.77.133:9200 \
  -e ELASTICSEARCH_SERVICEACCOUNTTOKEN=[발행한 토큰] \
  docker.elastic.co/kibana/kibana:8.13.0
```

## 실행 화면 - Kibana 접속
![image](https://github.com/user-attachments/assets/32c583ac-70a9-44b7-9e3d-7848c5ca9c1d)

# Elastic APM을 활용한 Java 애플리케이션 모니터링 지표 및 기술 설명

Elastic APM은 Java 애플리케이션의 성능 모니터링, 병목 탐지, 오류 추적을 위해 다양한 메트릭과 트레이스를 수집합니다.

---

## 주요 확인 지표

### Transaction Duration (트랜잭션 처리 시간)
- **설명**: 사용자의 요청이 처리되기까지 걸리는 시간
- **기술 원리**: Java agent가 `Servlet`, `Spring`, `JAX-RS` 등의 진입 지점을 후킹하여 요청의 시작~종료 시간 측정
- **활용 예시**: 느린 API 식별, 병목 구간 추적, P95/P99 분석

---

### Throughput (트랜잭션 처리량)
- **설명**: 단위 시간(초/분)당 처리한 요청 수 (TPS, RPS)
- **기술 원리**: 수집된 트랜잭션 타임스탬프를 기반으로 집계
- **활용 예시**: 트래픽 급증/감소 감지, 성능 테스트 비교

---

### Error Rate (에러율)
- **설명**: 전체 요청 중 실패로 처리된 요청의 비율
- **기술 원리**: HTTP 5xx 응답 또는 예외(Exception) 발생 시 에러로 기록
- **활용 예시**: 배포 후 오류 발생 여부 확인, 특정 API의 장애 추적

---

### JVM Metrics
- **Heap / Non-Heap Memory**: 메모리 할당 및 사용량 확인
- **Garbage Collection Time**: GC 횟수 및 시간 측정
- **Thread Count**: 동시 실행 중인 스레드 수
- **CPU Usage**: JVM 프로세스의 CPU 사용률

---

## 회고 및 논의점
- APM의 도입으로 애플리케이션 내 요청 단위별 상세 추적이 가능해짐
- 부하테스트 시 병목 지점 파악 및 대응개선에 도움
- Error 로그 파악 및 문제 분석, 대응 가능
**논의점**
- APM 결과를 통한 서비스 내 문제 지점을 파악하는 Insight가 필요
- 현재 Elastic Log Service와 연동되어 있지 않아, 특정 지점 Transaction 당시의 로그 파악 어려움
- 부하테스트를 통한 문제 지점 파악 과정, Logging 서비스 추가 및 연동을 통한 해결 예정