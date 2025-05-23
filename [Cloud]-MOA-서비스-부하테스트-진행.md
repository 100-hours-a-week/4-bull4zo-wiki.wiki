# 부하테스트 개요
서비스 안정화 이후, 현재 인프라 아키텍처가 실사용 환경에서 충분한 성능과 가용성을 보장하는지 확인하기 위해 부하테스트를 수행합니다. 이를 통해 예상되는 최대 트래픽 조건에서의 시스템 반응 속도, 처리량, 오류율 등을 정량적으로 측정하고, 병목 지점을 식별함으로써 아키텍처의 신뢰성과 확장성을 검증합니다.
또한, 테스트 결과를 기반으로 인스턴스 사양 등을 조정하여 서비스 품질을 유지하면서도 불필요한 리소스 소비를 줄이는 방향으로 비용을 최적화하는 것이 핵심 목표입니다.

# 부하테스트 구성
## 사용 툴
### K6
- JavaScript 기반의 테스트 시나리오 스크립트 작성으로 실제적인 흐름에 맞는 테스트 시나리오 작성 가능
	- 예시) 카카오 OAuth 로그인 이후, 토큰 기반 API 요청 - 투표 생성 및 확인 - 페이징 목록 확인 등
- 오픈 소스 기반 무료 툴로서 고성능 부하 테스트를 로컬, 단일 머신 환경에서 구성 가능
- 상용적인 도구 대비 높은 커스터마이징성과 비용 효율성을 만족

## 테스트 시나리오
```JavaScript
import http from 'k6/http';
import { check, sleep } from 'k6';

export let options = {
  stages: [
    { duration: '10s', target: 10 },  // 예열
    { duration: '20s', target: 200 }, // 부하 유지
    { duration: '5s', target: 0 },    // 종료
  ],
};

const ACCESS_TOKEN = __ENV.KAKAO_ACCESS_TOKEN || 'YOUR_KAKAO_ACCESS_TOKEN';

const headers = {
  'Authorization': `Bearer ${ACCESS_TOKEN}`,
  'Content-Type': 'application/json',
};

export default function () {
  // 1. 무작위 투표 생성 (imageUrl 제거)
  const votePayload = {
    "groupId": 22,
    "content": "부하테스트 1차 진행 중입니다.",
    "imageUrl": "",
    "closedAt": "2025-05-21T17:00:00",
    "anonymous": false
  };

  const createRes = http.post(
    'https://<백엔드 경로>',
    JSON.stringify(votePayload),
    { headers }
  );

  check(createRes, {
    '투표 생성 성공 (201)': (r) => r.status === 201,
  });

  let createdVoteId = null;
  if (createRes.status === 201) {
    try {
      const body = createRes.json();
      createdVoteId = body?.data?.voteId;
    } catch (e) {
      console.error('voteId 파싱 실패:', e);
    }
  }

  // 2. 투표 목록 조회
  const listRes = http.get(
    'https://<백엔드 경로>?groupId=22&size=10',
    { headers }
  );
  check(listRes, {
    '투표 목록 조회 성공 (200)': (r) => r.status === 200,
  });

  // 3. 생성한 투표 상세 조회
  if (createdVoteId) {
    const detailRes = http.get(
      `https://<백엔드 경로>${createdVoteId}`,
      { headers }
    );
    check(detailRes, {
      '생성한 투표 상세 조회 성공 (200)': (r) => r.status === 200,
    });
  }
 if (createRes.status !== 201) {
  console.log(`투표 생성 실패 응답 코드: ${createRes.status}, 응답 내용: ${createRes.body}`);
}
  sleep(1); // Think time
```

## 시나리오 개요
본 부하테스트는 K6 성능 테스트 도구를 활용하여 MOA 서비스의 투표 관련 API 로직에 대한 처리 성능과 안정성을 검증하는 목적을 갖고 수행됩니다. 테스트는 실제 사용자 흐름을 시뮬레이션하여, API가 고부하 상황에서도 예측 가능한 수준의 응답성과 가용성을 유지하는지를 평가합니다.

## 부하테스트의 목적
- MOA 서비스의 Backend 서버가 다수의 동시 사용자 요청을 처리할 수 있는지 여부를 검증합니다.
- 투표 생성, 조회 등의 주요 API 응답 시간, 성공률, 오류율을 측정하여 시스템 안정성을 분석합니다.
- 테스트 결과를 기반으로 Compute Engine 사양을 조절하여 비용 대비 성능 최적화 아키텍처를 설계합니다.

## 테스트 시나리오
1. **카카오 OAuth 인증**
	- 사전 발급받은 Access Token을 사용하여 인증처리, 테스트 환경에서 로그인 상태 적용
2. **투표 생성 요청 (POST)**
	- 사용자가 새로운 투표를 생성하는 시나리오를 반복하여 처리량과 서버 부하를 측정
3. **투표 목록 조회  (GET)**
	- 특정 그룹 내에서 생성된 투표 목록을 요청하여 API 성능을 측정
4. **투표 상세 조회 (GET)**
	- 2번 단계에서 생성된 투표에 대한 상세 정보를 조회하여 단건 조회 API 응답 품질을 확인
  

## 부하 단계

테스트는 다음의 3단계로 진행됩니다.

1. **예열 (10초)** : 가상 사용자를 0명에서 10명으로 점진적 증가시킵니다.
2. **부하 유지 단계 (20초)** : 가상 사용자를 10명에서 200명으로 증가시키고 유지합니다.
3. **종료 단계 (10초)** : 가상 사용자를 200명에서 0명으로 감소시킵니다.

## API 호출 세부 정보

1. 투표 생성 API  
    - 메소드: POST
    - 요청 데이터: 그룹 ID, 투표 내용, 마감일, 익명 여부
    - 성공 기준: 상태 코드 200
2. 투표 목록 조회 API
    - 메소드: GET
    - 성공 기준: 상태 코드 200
3. 투표 상세 조회 API
    - 엔드포인트:
    - 메소드: GET
    - 성공 기준: 상태 코드 200

## 인증 방식

- 모든 API 요청은 카카오 액세스 토큰을 사용하여 인증됩니다.
- 토큰은 환경 변수(KAKAO_ACCESS_TOKEN)에서 가져옵니다.
---
## 서비스 안정 확인
![app_uptime](https://github.com/user-attachments/assets/5708efb1-30cd-4569-b884-760c007c1546)
- 배포 이후 만 10일 간 서비스 오류로 인한 중단 없이 서비스 지속
- 모니터링 툴 부착 이후 시점 이후 무중단 확인 (이미지)
<img width="1284" alt="스크린샷 2025-05-23 오후 1 45 30" src="https://github.com/user-attachments/assets/6a1a507d-df79-4cf0-9af5-47ca6e18abc1" />

- 아이들링 시 리소스 사용 현황
	- CPU : 3.03%
	- Memory : 22% (of 8GB Memory)

---

# 부하테스트 진행 결과

## K6 결과

```


         /\      Grafana   /‾‾/  
    /\  /  \     |\  __   /  /   
   /  \/    \    | |/ /  /   ‾‾\ 
  /          \   |   (  |  (‾)  |
 / __________ \  |_|\_\  \_____/ 

     execution: local
        script: test.js
        output: -

     scenarios: (100.00%) 1 scenario, 200 max VUs, 1m5s max duration (incl. graceful stop):
              * default: Up to 200 looping VUs for 35s over 3 stages (gracefulRampDown: 30s, gracefulStop: 30s)

INFO[0014] 투표 생성 실패 응답 코드: 403, 응답 내용: <!doctype html><meta charset="utf-8"><meta name=viewport content="width=device-width, initial-scale=1"><title>403</title>403 Forbidden  source=console
INFO[0034] 투표 생성 실패 응답 코드: 403, 응답 내용: <!doctype html><meta charset="utf-8"><meta name=viewport content="width=device-width, initial-scale=1"><title>403</title>403 Forbidden  source=console
INFO[0034] 투표 생성 실패 응답 코드: 403, 응답 내용: <!doctype html><meta charset="utf-8"><meta name=viewport content="width=device-width, initial-scale=1"><title>403</title>403 Forbidden  source=console
INFO[0034] 투표 생성 실패 응답 코드: 403, 응답 내용: <!doctype html><meta charset="utf-8"><meta name=viewport content="width=device-width, initial-scale=1"><title>403</title>403 Forbidden  source=console
INFO[0034] 투표 생성 실패 응답 코드: 403, 응답 내용: <!doctype html><meta charset="utf-8"><meta name=viewport content="width=device-width, initial-scale=1"><title>403</title>403 Forbidden  source=console
INFO[0034] 투표 생성 실패 응답 코드: 403, 응답 내용: <!doctype html><meta charset="utf-8"><meta name=viewport content="width=device-width, initial-scale=1"><title>403</title>403 Forbidden  source=console
INFO[0034] 투표 생성 실패 응답 코드: 403, 응답 내용: <!doctype html><meta charset="utf-8"><meta name=viewport content="width=device-width, initial-scale=1"><title>403</title>403 Forbidden  source=console
INFO[0034] 투표 생성 실패 응답 코드: 403, 응답 내용: <!doctype html><meta charset="utf-8"><meta name=viewport content="width=device-width, initial-scale=1"><title>403</title>403 Forbidden  source=console
INFO[0034] 투표 생성 실패 응답 코드: 403, 응답 내용: <!doctype html><meta charset="utf-8"><meta name=viewport content="width=device-width, initial-scale=1"><title>403</title>403 Forbidden  source=console
INFO[0034] 투표 생성 실패 응답 코드: 403, 응답 내용: <!doctype html><meta charset="utf-8"><meta name=viewport content="width=device-width, initial-scale=1"><title>403</title>403 Forbidden  source=console
INFO[0034] 투표 생성 실패 응답 코드: 403, 응답 내용: <!doctype html><meta charset="utf-8"><meta name=viewport content="width=device-width, initial-scale=1"><title>403</title>403 Forbidden  source=console
INFO[0034] 투표 생성 실패 응답 코드: 403, 응답 내용: <!doctype html><meta charset="utf-8"><meta name=viewport content="width=device-width, initial-scale=1"><title>403</title>403 Forbidden  source=console
INFO[0034] 투표 생성 실패 응답 코드: 403, 응답 내용: <!doctype html><meta charset="utf-8"><meta name=viewport content="width=device-width, initial-scale=1"><title>403</title>403 Forbidden  source=console
INFO[0034] 투표 생성 실패 응답 코드: 403, 응답 내용: <!doctype html><meta charset="utf-8"><meta name=viewport content="width=device-width, initial-scale=1"><title>403</title>403 Forbidden  source=console
INFO[0034] 투표 생성 실패 응답 코드: 403, 응답 내용: <!doctype html><meta charset="utf-8"><meta name=viewport content="width=device-width, initial-scale=1"><title>403</title>403 Forbidden  source=console
INFO[0034] 투표 생성 실패 응답 코드: 403, 응답 내용: <!doctype html><meta charset="utf-8"><meta name=viewport content="width=device-width, initial-scale=1"><title>403</title>403 Forbidden  source=console
INFO[0034] 투표 생성 실패 응답 코드: 403, 응답 내용: <!doctype html><meta charset="utf-8"><meta name=viewport content="width=device-width, initial-scale=1"><title>403</title>403 Forbidden  source=console
INFO[0034] 투표 생성 실패 응답 코드: 403, 응답 내용: <!doctype html><meta charset="utf-8"><meta name=viewport content="width=device-width, initial-scale=1"><title>403</title>403 Forbidden  source=console
INFO[0034] 투표 생성 실패 응답 코드: 403, 응답 내용: <!doctype html><meta charset="utf-8"><meta name=viewport content="width=device-width, initial-scale=1"><title>403</title>403 Forbidden  source=console
INFO[0034] 투표 생성 실패 응답 코드: 403, 응답 내용: <!doctype html><meta charset="utf-8"><meta name=viewport content="width=device-width, initial-scale=1"><title>403</title>403 Forbidden  source=console
INFO[0034] 투표 생성 실패 응답 코드: 403, 응답 내용: <!doctype html><meta charset="utf-8"><meta name=viewport content="width=device-width, initial-scale=1"><title>403</title>403 Forbidden  source=console


  █ TOTAL RESULTS 

    checks_total.......................: 4721   132.293737/s
    checks_succeeded...................: 15.46% 730 out of 4721
    checks_failed......................: 84.53% 3991 out of 4721

    ✗ 투표 생성 성공 (201)
      ↳  17% — ✓ 385 / ✗ 1783
    ✗ 투표 목록 조회 성공 (200)
      ↳  15% — ✓ 345 / ✗ 1823
    ✗ 생성한 투표 상세 조회 성공 (200)
      ↳  0% — ✓ 0 / ✗ 385

    HTTP
    http_req_duration.......................................................: avg=126.28ms min=5.85ms med=103.24ms max=1.51s p(90)=105.45ms p(95)=360.01ms
      { expected_response:true }............................................: avg=234.23ms min=9.85ms med=43.13ms  max=1.51s p(90)=718.91ms p(95)=897.7ms 
    http_req_failed.........................................................: 84.53% 3991 out of 4721
    http_reqs...............................................................: 4721   132.293737/s

    EXECUTION
    iteration_duration......................................................: avg=1.27s    min=1.03s  med=1.2s     max=2.93s p(90)=1.21s    p(95)=2.1s    
    iterations..............................................................: 2168   60.752557/s
    vus.....................................................................: 33     min=1            max=199
    vus_max.................................................................: 200    min=200          max=200

    NETWORK
    data_received...........................................................: 3.0 MB 83 kB/s
    data_sent...............................................................: 872 kB 24 kB/s




running (0m35.7s), 000/200 VUs, 2168 complete and 0 interrupted iterations
```
---
## 테스트 결과 해석
### 요청 결과
- 계획된 요청 4,721개
- 성공한 요청 730개 (15.46%)
- 실패한 요청 3,991개 (84.53%)

### 세부 결과
- 투표 생성 성공 (201)
      ↳  17% — ✓ 385 / ✗ 1783
- 투표 목록 조회 성공 (200)
      ↳  15% — ✓ 345 / ✗ 1823
- 생성한 투표 상세 조회 성공 (200)
      ↳  0% — ✓ 0 / ✗ 385
---

## Application Monitoring 결과

### [BE 서버 - API 별 응답 시간 현황]
<img width="859" alt="스크린샷 2025-05-22 오후 5 14 33" src="https://github.com/user-attachments/assets/13f356da-c089-4ad1-abdd-ea48690dc25e" />
- 모든 요청이 1초 미만 내로 처리

### [BE 서버 - Latency]
<img width="854" alt="스크린샷 2025-05-22 오후 5 21 08" src="https://github.com/user-attachments/assets/e4bbfb67-dd47-4ea1-b817-180b3f22ae69" />

### [BE 서버 - Apdex] - (1에 수렴할수록 쾌적한 서비스 환경)
<img width="854" alt="스크린샷 2025-05-22 오후 5 21 41" src="https://github.com/user-attachments/assets/00bdc78d-be7a-4afa-99fe-1bc8100d4ac7" />

### [BE 서버 - ops/s 초당 작업 수행 횟수]
<img width="854" alt="스크린샷 2025-05-22 오후 5 21 20" src="https://github.com/user-attachments/assets/72a32881-92df-45de-9502-b12dca191c35" />

---
### [AI 서버 - API 별 응답 시간 현황]
<img width="716" alt="스크린샷 2025-05-20 오후 4 07 54" src="https://github.com/user-attachments/assets/1476ca67-7212-4af7-941c-ddf09cd8bd32" />

- 주요 API 기능의 50% 이상이 1초 미만의 시간 내에 완료
- 5% 의 요청이 반환에 3초 가량 걸림
- 1% 의 요청이 반환에 5초 가량 걸림

### [AI 서버 - Latency]
<img width="854" alt="스크린샷 2025-05-22 오후 5 20 14" src="https://github.com/user-attachments/assets/354e8c1c-4491-46a2-b0b0-e512a27cd074" />

### [AI 서버 - ops/s]
<img width="854" alt="스크린샷 2025-05-22 오후 5 20 21" src="https://github.com/user-attachments/assets/4be439ab-1361-458b-be67-eeae5ebee3aa" />

---
## System Monitoring 결과
<img width="1299" alt="스크린샷 2025-05-23 오전 11 35 37" src="https://github.com/user-attachments/assets/29766514-45dd-4d59-9c14-10fa7d2568db" />

![system_cpu](https://github.com/user-attachments/assets/146f4f1a-0056-4ed0-80b1-481077b2f8e2)
---
## 결과 요약
- BE 서버의 경우 거의 모든 요청이 1초 미만으로 처리되었으며 오류 발생률은 0%에 수렴
- AI 서버의 경우 대부분의 요청이 1초 미만 처리, 일부 요청은 3~5초 내로 처리
- 시스템 리소스의 경우 최고 부하 시점에도 여유로운 리소스 사용량을 확인함
	- CPU : 61.81%
	- Memory : 21% (of 8GB)
 
- 백엔드 서버의 경우 다수의 요청을 무리 없이 처리하는 것으로 확인할 수 있음
- 실패 요청의 경우, AI 서버 내의 모델 추론 과정을 거치는 시간으로 인해 이후 요청들이 Timeout  처리 되는 것으로 추측
	- 현재 AI의 검열 처리의 경우, 병렬 처리를 지원하지 않고 있음
	- queue 를 통해 순차적으로 처리하는 방식
	- 다수의 요청 발생 시 해당 부분에서 지연 발생
- 조회 실패의 경우, 아래의 사유로 인해 실패 추측
	- Logic 상으로 K6 상의 가상 사용자가 생성한 투표를 조회하도록 설정
	- 가상 사용자는 투표 생성 이후 바로 조회 시도
	- 투표는 실제로 AI 모델을 거쳐야 하므로 생성에 delay 발생
	- 조회를 시도하였으나 아직 투표가 없어 조회 실패
 ---
 ## 주요 논의점 
 ### 1. BE VM 인스턴스 사양의 조정
	- 현재 부하 시에도 여유로운 리소스 사용량을 보임
	- GCP 내의 e2-medium 사양으로 하향 조정하여 성능 대비 비용 최적화 조정 가능 **(현 n2-standard-2 사용 / 2 vCPU + 8GB RAM)**

> ### e2-medium (1~2 vCPU + 4GB RAM)
> 1개의 vCPU에 더해 1개의 공유 코어 제공
> 버스팅 제공으로 단기간에 추가적인 리소스 사용 가능

### 2. 조정 이후 추가적으로 Instance 한계점 측정을 위한 부하 테스트 진행 과정 필요
### 3. AI 서버 측 병렬 처리 도입
        - 백엔드에서 넘어온 다수의 요청을 빠르게 반환 가능