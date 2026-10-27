# [  V3 아키텍처 ]

### 1. 고려사항 

     ⇒ EKS 기반

- 핵심 구성 요소의 기반 운영을 AWS에 위임
- 기존 인프라를 유지하면서 Kubernetes를 도입
- 인프라 이전 작업 최소화

```

- 우선적으로 설계
1. EKS 운영 모드
2. 클러스터 구성
3. Node 구성
4. Namespace
5. 네트워크
6. 워크로드 배치
7. 오토스케일링

---

- 추가적인 설계
1. 장애복구, 가용성 설계
2. 보안 및 모니터링 설계
3. 장애 주입, 부하테스트
```

## 2. EKS 운영모드
### 2.1. AutoMode vs Standard

- 비교

| 항목 | Auto Mode | Standard |
| --- | --- | --- |
| Control Plane | AWS 관리 | AWS 관리 |
| Worker Node | AWS 자동 관리 | 직접 또는 Managed Node Group |
| Node 확장 | Karpenter 기반 내장 | Karpenter 등 별도 구성 |
| CNI | AWS 관리 | 직접 설정 가능 |
| Load Balancer | AWS 관리 기능 내장 | Controller 구성 필요 |
| SSH / SSM | Node 직접 접근 불가 | 설정 시 접근 가능 |
| 로그 확인 | kubectl, CloudWatch 등 | kubectl, CloudWatch, Node 직접 접근 |
| 운영 정책 | 일반 Kubernetes 정책 설정 가능 | 내부 구성요소까지 세밀한 제어 가능 |
| 비용 | EC2 + 추가 관리 요금 (약 10~12%) | EC2 |

- Standard Mode
    - AWS가 컨트롤 플레인 관리, 사용자가 worker node 및 주요 구성요소 선택하여 구성하는 방식
- AutoMode
  - Auto Mode를 사용하면 워커 노드의 생성과 관리에 필요한 작업을 상당 부분 자동화할 수 있다.

  1. Pod의 CPU·메모리 요청량에 따른 노드 프로비저닝
  2. NodePool 정책에 따른 인스턴스 선택
  3. 워크로드 증가에 따른 노드 용량 확장
  4. 관리자의 노드 운영 부담을 줄이고 Kubernetes 운영 정책에 집중

Pod 리소스 요청량, NodePool 제약, 워크로드 배치, 비용 및 장애 대응 정책은 여전히 설계해야 한다.

#### 2.1.1 트레이드오프

- 노드 생성 및 관리 자동화
- 인스턴스 선택에 필요한 수동 작업 감소
- Kubernetes 운영 기능에 집중 가능

**감수하는 비용과 제약**

- Auto Mode 관리 기능에 따른 추가 비용 가능
- 자동 선택된 인스턴스의 실제 비용 및 성능 검증 필요
- 노드 배치와 프로비저닝 과정에 대한 세부 제어 범위가 Standard와 다름

### 2.2. 서비스 V3를 고려

1. 인프라 운영 부담 줄이고 서비스 안정성 개선에 집중
    - 기존의 aws인프라 유지
    - 장애 주입 및 부하를 통한 복구 성능, 가용성 검증
2. 적용할 작업 고려
    - pod 종료시 자동 복구
    - HPA통한 부하기반 확장
    - 최소한의 안전장치
        - Readiness/Liveness Probe 구성
            - 컨테이너 상태 확인
        - PDB구성
            - 최소한으로 유지되어야하는 pod의 개수, 비율 지정
    - SQS 구조와의 호환성
        - V3는 가이드북 생성에 SQS를 활용
        - AI worker 파드 확장 및 자원 부족시 확장이 가능해야함

⇒ 여기까지는 automode, standard 모두 동일하게 처리 가능

- 장애 주입 및 부하테스트 적합성
    - cpu,메모리 부하테스트 → 둘 다 가능
    - 노드 자동 확장 및 관측 → 둘 다 가능
    - ai 워커 장애 처리 → 둘 다 가능
    - pod 및 node 장애 검증
        - pod종료 장애 검증은 둘 다 가능
        - Auto mode는 FIS 통한 Ec2 node 강제 종료, 재부팅 제약
            - EKS가 노드 런타임, 생성, 삭제 등 책임지는 구조로 사용자의 직접적인 제어 제한
            
#### 2.3. 결론

**Auto Mode 선택**

- V3의 목적은 Kubernetes 내부 구성요소를 직접 관리하는 것이 아니라 서비스의 안정성 및 운영 고도화
    - AWS에 CNI, Karpenter, Node 관리 등을 위임하여 운영 부담 감소
    - 부하테스트, 장애 주입등 고도화 및 검증에 좀 더 집중이 가능
    - 기존 RDS, Redis, SQS, S3 등 AWS 인프라 유지 가능
- 필요 요구사항 충족
    - Backend의 자동 복구, HPA 확장, 무중단 배포 등 주요 요구사항 충족
    - SQS 기반 AI Worker의 KEDA 확장 및 Node 자원 부족 시 자동 확장 가능
    - 서비스 수준의 장애 주입 및 부하테스트에 필요한 기능 확보
- Node 및 Kubernetes 내부 구성요소에 대한 직접 제어가 필요한 요구사항이 발생하면 Standard 전환 또는 별도 테스트 클러스터 도입 검토
    - 일부 kubelet 및 Linux 커널 설정을 변경가능(26.10)
```
        - kubelet?
            - 각 Worker Node에서 실행되며, Pod와 컨테이너가 정상적으로 실행되도록 관리하는 에이전트
            - 즉, control plane의 지시를 실제 node에서 수행
        - ⇒ Node 설정을 전혀 바꿀 수 없는 것은 아님
```

### 3. 클러스터 구성

#### 3.1. V3 서비스 고려

| 구분 | EKS 1개 | EKS 2개 |
| --- | --- | --- |
| 환경 구성 | Prod/Staging Namespace 분리 | Prod/Staging Cluster 분리 |
| Control Plane | 공유 | 독립 |
| Node | 공유 또는 분리 가능 | 독립 |
| CNI/CoreDNS | 공유 | 독립 |
| 장애 주입 테스트 | 영향 범위 제한 필요 | Staging에서 독립적으로 진행 가능 |
| 부하테스트 | Prod와 자원 경쟁 가능 | Prod와 독립적으로 진행 가능 |
| Kubernetes 업그레이드 | 두 환경 동시 영향 | Staging 선검증 가능 |
| 비용 | 상대적으로 낮음 | 클러스터 관리 요금 추가 |
| 운영 복잡도 | 낮음 | 상대적으로 높음 |

- V3에서는 Prod/Staging 두 개의 환경 유지
- 초기에는 클러스터 1개에 각 환경을 Namespace로 구분 짓는 것만 고려
    - 클러스터 분리: Control Plane과 Node 등 Kubernetes 기반 환경 자체를 분리
    - Namespace 분리: 하나의 클러스터 안에서 Pod, Deployment 등을 논리적으로 구분
- 장애 주입, 부하테스트를 Prod가 있는 클러스터에서 진행하게 되면 서로 영향을 미칠 수 있어 제대로 된 결과가 나오지 않을 것이라 우선적으로 판단

#### 3.2. 클러스터 2개 선택시

- 장점
    - 장애 격리: Staging에서 Pod, Node 및 클러스터 구성요소 장애 실험 시 Prod에 대한 영향 최소화
    - 부하테스트: Staging의 자원 사용량 증가가 Prod Node와 직접 경쟁하지 않음
    - 배포 검증: Staging에서 Kubernetes 버전, NodePool 및 네트워크 설정을 먼저 검증 가능
    - 환경 독립성: 각 클러스터의 Control Plane과 공통 Kubernetes 구성요소가 분리됨
- 단점
    - 비용 (EKS 클러스터 요금 2배 발생)
    - Auto Mode를 사용하기로 했으므로 여기서도 추가금 발생

#### 3.3. 결론

- 클러스터 2개를 우선 고려

Staging에서는 다음과 같은 작업을 수행할 수 있어야 한다.

- Kubernetes 버전 및 클러스터 설정 변경 검증
- 배포 및 롤백 테스트
- 인프라 구성 변경 테스트
- 부하 테스트
- 장애 및 복구 시나리오 실습

두 환경이 동일한 클러스터를 공유하면 Staging에서 수행하는 클러스터 수준의 변경이나 실험이 Production에 영향을 줄 수 있다 → 동일한 Control Plane 사용으로 인한 문제

따라서 클러스터 자체를 분리해 운영 위험을 줄이는 방향을 선택

### 4. Node 및 NodePool구성
### 4.1 Node와 NodePool의 역할

- **Node:** 실제 Pod가 실행되는 Worker Node
- **NodePool:** 어떤 조건의 EC2 인스턴스를 생성하고 사용할지 정의하는 정책

EKS Auto Mode에서는 Pod의 CPU·메모리 Requests와 NodePool 정책을 바탕으로 필요한 Worker Node를 생성한다.

따라서 초기부터 Worker Node 수를 고정하기보다 워크로드의 리소스 요구량과 배치 정책을 먼저 설계한다.

### 4.2 워크로드별 특성

| 워크로드 | 실행 특성 | 주요 요구사항 |
| --- | --- | --- |
| Backend | 상시 실행 | API 가용성 및 트래픽 대응 |
| AI Worker | 작업량에 따라 변동 | SQS 적체량에 따른 확장 |
| Platform | 운영 도구 실행 | 모니터링 및 배포 기능 유지 |
| Staging 워크로드 | 테스트 시 부하 증가 | 필요한 시점에 Node 확장 |

### 4.3 NodePool 구성 대안

현재 두 가지 구성을 검토한다.

**대안 A. Application / Platform 분리**
```

EKS Cluster
│
├── Application NodePool
│   ├── Backend
│   └── AI Worker
│
└── Platform NodePool
    ├── 모니터링
    └── 배포 운영 도구
```

Application과 Platform의 운영 목적이 다르다는 점을 기준으로 분리하는 방식이다.

**기대 효과**

- 애플리케이션과 운영 도구의 자원 경쟁 감소
- 운영 목적별 독립적인 배치 정책
- Platform 워크로드의 용량 관리 분리

**단점**

- 추가 EC2 Node 생성 가능성
- 유휴 자원 증가
- NodePool 정책 관리 복잡성 증가

**대안 B. Backend / AI Worker 분리**

```
EKS Cluster
│
├── General NodePool
│   └── Backend
│
└── AI Worker NodePool
    └── AI Worker
```

Backend와 AI Worker의 실행 특성이 다르다는 점을 기준으로 분리하는 방식이다.

| 구분 | Backend | AI Worker |
| --- | --- | --- |
| 실행 특성 | 상시 실행 | SQS 작업량에 따라 변동 |
| 확장 기준 | HPA | KEDA |
| 인스턴스 구매 방식 | On-Demand | On-Demand / Spot 검토 |
| Node 확장 | Auto Mode | Auto Mode |

이 방식은 AI Worker의 작업량 변화와 구매 방식 차이를 반영하기 쉽다.

다만 Platform 워크로드의 배치 정책은 별도로 정의해야 한다.

### 4.4 NodePool 설계 시 고려사항

두 대안 모두 다음 사항을 검토해야 한다.

- Pod별 CPU·메모리 Requests
- NodePool별 허용 워크로드
- Node Label과 Pod의 `nodeSelector` 또는 affinity
- 필요 시 taint / toleration 적용
- On-Demand / Spot 사용 범위
- 실제 생성된 Node 수 및 유휴 자원
- NodePool 분리에 따른 비용 증가

NodePool 자체에 별도 요금이 발생하는 것은 아니지만, 배치 제약으로 실제 EC2 인스턴스가 추가 생성되면 비용이 증가할 수 있다.

### 4.5 NodePool 구성 상태

**현재 상태: 구성 대안 비교 필요**

- Application / Platform 분리는 운영 목적과 자원 격리를 우선한다.
- Backend / AI Worker 분리는 실행 특성과 확장 방식의 차이를 우선한다.

최종 NodePool 구성은 워크로드별 자원 요구량과 비용을 확인한 뒤 결정한다.


### 5. AZ 및 워크로드 배치

### 5.1 Production

Production은 최소 2개 AZ를 사용한다.

Backend는 초기 최소 2개 Replica를 검토하고, 서로 다른 AZ에 분산 배치한다.

AI Worker는 SQS 기반 비동기 처리 구조를 가정하며, 작업량에 따라 Replica를 확장한다.

```text
Production EKS

AZ-a                         AZ-c
│                            │
├── Backend Pod 1             ├── Backend Pod 2
│                            │
└── AI Worker Pod             └── AI Worker Pod
    (작업량에 따라 배치)          (작업량에 따라 배치)
```

위 그림은 배치 예시이며, AI Worker의 실제 Replica 수는 KEDA 정책에 따라 달라질 수 있다.

AZ 분산은 `topologySpreadConstraints` 등의 Kubernetes 스케줄링 정책으로 구성한다.

### 5.3 장애 발생 시 동작

특정 AZ 또는 Node에 장애가 발생하면 Kubernetes가 영향을 받은 Pod를 다른 가용 Node에 다시 배치하도록 구성한다.

필요한 Node 용량이 부족한 경우 Auto Mode가 새 Worker Node를 프로비저닝할 수 있다.

다만 다음 사항을 구분해야 한다.

- **자동 복구:** 장애 이후 Pod를 다시 실행하는 것
- **무중단 운영:** 장애 중에도 서비스 요청을 계속 처리하는 것

자동 복구가 가능하더라도 복구 시간 동안 일부 요청이 실패할 수 있다.

또한 AI Worker가 처리 중이던 작업은 SQS 메시지 재전달과 재처리 정책에 따라 복구해야 한다.

### 6. Namespace 구성

#### 6.1 분리 기준

Production과 Staging은 별도 EKS 클러스터로 분리하므로, Namespace는 환경 구분이 아니라 **워크로드 및 운영 책임 분리**를 목적으로 사용한다.

Namespace가 달라도 동일한 클러스터 내 Pod 간 통신은 기본적으로 가능하다.

실제 접근 권한이나 네트워크 통신을 제한하려면 RBAC, NetworkPolicy 등을 별도로 구성해야 한다.

#### 6.2 Namespace 설계안 - 1

| Namespace | 주요 워크로드 | 목적 |
| --- | --- | --- |
| `kgb-backend` | Backend API | 사용자 요청 및 비즈니스 기능 처리 |
| `kgb-worker` | AI Worker | SQS 기반 비동기 작업 처리 |
| `kgb-ops` | 관광 데이터 수집 CronJob | 배치 및 운영성 작업 분리 |
| `monitoring` | 모니터링 시스템 | 메트릭 및 로그 수집 |

```text
Production EKS
│
├── kgb-backend
│   └── KGB Backend
│
├── kgb-worker
│   └── AI Worker
│
├── kgb-ops
│   └── 관광 데이터 수집 CronJob
│
└── monitoring
    └── 모니터링 시스템
```

Staging에도 동일한 Namespace 구성을 적용

#### 6.2. Namespace 설계안 - 2
```
Production EKS
│
├── auth
│   └── 사용자·인증 서비스
│
├── guidebook
│   └── 가이드북 서비스
│       ├── 지도·장소 처리
│       └── 알림 발송 기능
│
├── ai
│   └── AI 서비스
│
└── platform
└── 플랫폼 운영 워크로드
```
