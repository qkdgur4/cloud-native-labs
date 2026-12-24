![Cloud Native Labs · Infrastructure, Observability, AI](./labs-banner.png)

# Cloud Native Labs

클라우드 인프라를 직접 구축하고 장애를 재현하면서 배운 내용을 기록합니다.
실습마다 **무엇을 관찰했고, 어떤 가설을 세웠으며, 어떻게 복구를 확인했는지** 남깁니다.

[방혁의 프로필](https://github.com/qkdgur4) · [실습 노트 양식](./LAB-TEMPLATE.md) · [첫 실습 계획](#linux-01)

## 실습 로드맵

아래 항목은 학습 계획입니다. 직접 검증한 실습은 결과 문서와 함께 연결합니다.

| 분야 | 실습에서 확인할 질문 | 도구 |
| --- | --- | --- |
| Linux · Network | 서비스가 시작되지 않을 때 어떤 기록을 먼저 볼까? | Ubuntu, systemd, journalctl |
| AWS · IaC | 네트워크와 접근 권한을 같은 조건으로 다시 만들 수 있을까? | VPC, IAM, Terraform |
| Containers | 컨테이너가 실행 중인데 요청이 실패하는 이유는 무엇일까? | Docker, Kubernetes, kind |
| CI/CD · GitOps | 새 버전의 오류율이 높아졌을 때 배포를 어떻게 멈출까? | GitHub Actions, Argo CD, Argo Rollouts |
| Observability | 요청 한 건의 지연을 어느 서비스까지 추적할 수 있을까? | OpenTelemetry, Prometheus, Grafana |
| AI Infrastructure | 동시 요청 수가 늘면 첫 토큰 응답 시간과 처리량이 어떻게 달라질까? | Python, vLLM |

## Linux-01

**실습 예정 · 재부팅 후 시작되지 않는 웹 서비스 진단**

개인 Ubuntu 실습 환경에서 서비스 시작 실패를 재현하고, 실행 권한과 서비스 설정 중 어느 부분이 원인인지 확인합니다.

- [ ] 정상 상태에서 프로세스, 수신 포트, HTTP 응답을 기록한다.
- [ ] 실습용 서비스에 한 가지 변경만 적용하고 증상을 재현한다.
- [ ] 서비스 상태와 로그에서 가설을 뒷받침하거나 반박하는 근거를 찾는다.
- [ ] 원인을 수정한 뒤 재부팅하고 정상 상태의 세 가지 지표를 다시 비교한다.

예정 경로 · `01-linux/01-service-startup/README.md`

## 오픈소스 읽기

| 프로젝트 | 첫 분석 목표 |
| --- | --- |
| [OpenTelemetry Demo](https://github.com/open-telemetry/opentelemetry-demo) | 결제 실패가 다른 서비스에 어떻게 전달되는지 트레이스로 확인 |
| [Argo Rollouts](https://github.com/argoproj/argo-rollouts) | 카나리 배포의 성공, 보류, 중단 조건 비교 |
| [KEDA](https://github.com/kedacore/keda) | 메시지 적체량이 워크로드 확장으로 이어지는 과정 추적 |
| [kagent](https://github.com/kagent-dev/kagent) | 읽기 전용 에이전트의 진단과 직접 조사한 근거 비교 |
| [vLLM Production Stack](https://github.com/vllm-project/production-stack) | 추론 요청이 라우터를 거쳐 모델에 도달하는 경로 분석 |
| [Stable WorldModel](https://github.com/galilai-group/stable-worldmodel) | 데이터 수집과 학습, 평가 단계의 입력과 출력 비교 |

실험은 개인 환경에서만 진행합니다. 공개 전 로그와 설정에서 인증 정보 및 개인 식별 정보를 제거하고, 유료 리소스는 실험 후 잔여 항목을 확인합니다.
