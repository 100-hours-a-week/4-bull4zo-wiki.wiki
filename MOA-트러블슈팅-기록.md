# MOA 트러블슈팅 기록 - [이슈 요약]

## ☁️ 개요

- 발생 일시: YYYY-MM-DD HH:MM
- 발생 환경: (dev / staging / prod / local 등)
- 관련 시스템: (예: backend, ai-filtering, database, eks cluster 등)
- 이슈 요약:  
  → 한 줄로 간단히 (예: EKS 클러스터 배포 중 CrashLoopBackOff 발생)

<br>

## ☁️ 문제 상황 상세

- 발생 현상:
  - (무슨 증상이었는지? 에러 메시지? 로그 내용?)
- 영향 범위:
  - (어떤 서비스/사용자에게 영향 갔는지)
- 추가 증상:
  - (있으면, CPU 100%, Pod 죽음 등)

<br>

## ☁️ 원인 분석

- 1차 가설:
  - (처음에 뭐가 문제라고 생각했는지)
- 최종 원인:
  - (확인 결과 진짜 문제였던 것)

<br>

## ☁️ 해결 방법

- 적용한 조치:
  - (무엇을 수정했는지, 롤백했는지, 리소스를 재배포했는지)
- 커맨드 기록 (필요시):
  ```bash
  # 사용한 명령어 예시
  kubectl describe pod xxx
  kubectl rollout undo deployment xxx
  ```

<br>

## ☁️ 결과 및 재발 방지

- 해결 여부:
  - (완전히 해결 / 임시 조치 / 추가 조치 예정)
- 재발 방지 조치:
  - (config 수정, 모니터링 알림 추가, 프로세스 변경 등)

<br>

## ☁️ 추가 메모

- (느낀 점, 다음에 대비할 팁, 참고 링크 등)

---

> 작성자: yuna.lee  ||  jett.park
> 작성일: YYYY-MM-DD