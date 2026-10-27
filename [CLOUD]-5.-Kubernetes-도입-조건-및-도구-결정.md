# [ 1. V3 Kubernetes 도입 ]

### 1.1. V2 → V3 방향

#### 1.1.1. V2에서 구축한 구조

- V2에서는 일반 API를 처리하는 Backend와 AI 가이드북 생성을 담당하는 AI Worker 분리
- SQS를 이용하여 생성 요청과 실제 생성 작업을 비동기로 연결
- Backend와 AI Worker를 독립적으로 배포·확장할 수 있는 기반 마련
- ECS 기반 Container 운영 및 관리형 인프라 활용

#### 1.1.2. V3의 MSA 전환 가정

- V3에서는 MSA 아키텍처로 전환되어 서비스별 역할과 책임이 분리되었다고 가정
- 각 서비스는 독립적인 실행·배포 단위로 구성
- V2의 Backend / AI Worker 분리 및 SQS 기반 비동기 처리 구조 유지
- 서비스별 독립적인 배포와 확장이 가능해지면서 관리해야 하는 Workload와 서버 구성 증가

※ MSA 전환은 V3 운영 환경의 가정이며, Kubernetes는 해당 환경의 운영 복잡도를 개선하기 위한 수단으로 검토

#### 1.1.3. 서버 구조 확장에 따른 운영 복잡도 증가

- 서비스마다 배포 시점, 자원 요구량, 확장 기준, 장애 복구 방식이 달라짐
- 여러 서버에 분산된 서비스의 실행 상태와 자원 사용량 관리 필요
- 서비스 간 통신 경로, 접근 권한, 설정 및 의존성 관리 대상 증가
- 서비스 확장 시 실행 위치와 가용 자원 확보 필요
- 서버 장애 시 영향을 받는 서비스 확인 및 Workload 재배치 필요

→ 서비스별 독립성은 확보되지만, 분산된 실행 환경과 운영 정책을 관리하는 복잡도 증가

#### 1.1.4. Kubernetes 기반 운영 고도화

- Kubernetes를 이용하여 분산된 Workload의 배포, 복구, 확장, 자원 관리 체계 통합
- 서비스별 자원 요구사항과 실행 조건을 정의하여 Workload 배치
- 일반 API를 처리하는 서비스와 AI Worker의 특성에 맞춰 Scaling 정책 분리
- 서비스별 독립적인 배포를 유지하면서 공통 운영 방식과 정책 관리 표준화

→ V3에서는 MSA 전환과 서버 구조 확장으로 증가한 운영 복잡도를 줄이고, 분리된 Workload의 운영 자동화 수준을 높이는 것을 목표로 설정

### 1.2. V2 구조와 V3 운영 환경

#### 1.2.1. V2 구조
```
사용자
  ↓
Backend
  ├─ 관광 정보 / 지도 / 가이드북 조회
  ├─ 생성 요청 접수 / 생성 상태 조회
  └─ SQS
       ↓
    AI Worker
       ↓
    External LLM API

```

Backend

- 사용자 요청 및 업무 상태 관리
- 관광 정보, 지도, 가이드북 조회 처리
- 가이드북 생성 요청 접수 및 작업 상태 관리
- 생성 완료까지 초기 HTTP 연결을 유지하지 않고 작업 ID 반환

AI Worker

- SQS에서 생성 작업 수신
- 외부 LLM API를 호출하여 가이드북 생성 및 재생성 수행
- 생성 결과를 Backend의 결과 반영 절차와 연결

※ V2 구조는 인프라 계획 기준이며, 실제 구현 완료 여부와 구분하여 관리

#### 1.2.2. V3 MSA 구조 가정
```
사용자
  ↓
외부 요청 진입점
  ↓
역할별 Backend 서비스
  ├─ 회원 / 인증
  ├─ 관광 정보 / 지도
  └─ 가이드북 / 생성 상태 관리
                ↓
               SQS
                ↓
            AI Worker
                ↓
         External LLM API

```

- 서비스별 독립적인 실행 및 배포
- 서비스별 요청량과 자원 요구사항에 따라 확장
- 내부 API 및 메시지를 통한 서비스 간 연동
- AI 생성 작업은 기존 SQS 기반 비동기 처리 유지

※ 서비스 구분은 설명을 위한 예시이며, 실제 분리 범위와 데이터 소유권은 별도 설계

#### 1.2.3. V2 운영 체계와의 비교

- V2의 ECS 환경에서도 실행 상태 유지, 배포, Auto Scaling 구성 가능
- V3에서는 기존 자동화를 바탕으로 서비스별 운영 정책의 관리 방식 개선 검토
- Kubernetes 리소스로 배포, 자원, 확장, 접근 정책을 선언하여 관리
- 설정 변경 이력과 서비스별 운영 기준을 공통 방식으로 관리

→ Kubernetes 도입 효과는 기존 ECS 운영 대비 배포·복구·확장 관리가 얼마나 개선되는지를 기준으로 판단

### 1.3. MSA 전환에 따른 운영 요구사항

#### 1.3.1. 서비스별 배포 정책 관리

- 서비스마다 변경 주기와 배포 시점이 달라짐
- 서비스별 이미지, 설정, 실행 수, 상태 확인 기준 관리 필요
- 배포 중 구 버전과 새 버전이 함께 실행될 수 있음
- 서비스 간 API 및 데이터 변경의 호환성 확인 필요
- 배포 실패 시 해당 서비스의 중단 및 롤백 절차 필요

V3 적용 방향

- 서비스별 Deployment 구성
- 공통 배포 기준과 서비스별 설정 분리
- Readiness Probe를 통해 요청 수신 가능 여부 확인
- Rolling Update 및 배포 검증 절차 적용

→ 서비스별 독립 배포를 유지하면서 배포 방식과 검증 기준 표준화

#### 1.3.2. 서비스 간 통신 관리

- 서비스 분리에 따라 내부 호출과 의존성 증가
- Pod 재생성 및 재배치 시 실행 주소 변경 가능
- 서비스별 접근 대상과 허용 범위 관리 필요
- 내부 호출 실패가 다른 서비스의 응답 지연으로 전파될 수 있음

V3 적용 방향

- Kubernetes Service 및 DNS를 이용하여 내부 접근 주소 제공
- NetworkPolicy를 지원하는 네트워크 구성에서 서비스 간 접근 제한
- 내부 호출 Timeout, 재시도 횟수, 동시 호출 수 설정
- 서비스 간 요청 흐름을 확인할 수 있도록 로그와 추적 정보 연결

→ 실행 위치 변경에 따른 통신 설정 부담을 줄이고 장애 전파 범위 관리

#### 1.3.3. 서비스별 자원 배치

- 서비스마다 CPU / Memory 요구량과 부하 발생 시점이 다름
- 특정 서비스의 자원 사용 증가가 다른 서비스에 영향을 줄 수 있음
- 서비스 확장 시 실행 가능한 Node와 가용 자원 확보 필요

V3 적용 방향

- 서비스별 CPU / Memory Requests 및 Limits 정의
- Scheduler가 자원 요청량과 배치 조건을 기준으로 Pod 배치
- 주요 서비스의 복제본을 서로 다른 Node에 분산
- 필요 시 Backend와 AI Worker의 Node Pool 분리

→ 서비스별 실행 조건을 정의하여 자원 배치와 사용 범위 관리

### 1.4. 우리 서비스의 Workload 특성

#### 1.4.1. 일반 API와 AI 생성 작업의 차이

Backend 서비스

- 관광 정보, 지도, 가이드북 조회 등 짧고 반복적인 요청 처리
- 사용자 화면 이용 중 지속적으로 요청 발생
- 응답 시간과 오류율 관리 필요
- DB 조회 성능, Connection Pool, Cache 효율 등에 영향받음

AI Worker

- 가이드북 생성 및 재생성 등 장시간 작업 처리
- 외부 LLM 응답 시간과 호출 한도에 영향받음
- CPU 사용률만으로 실제 처리 부하를 판단하기 어려움
- Queue 적체, 작업 대기 시간, 처리 시간 등을 함께 확인할 필요

| 구분         | Backend 서비스                   | AI Worker                   |
| ---------- | ----------------------------- | --------------------------- |
| 주요 역할      | 일반 API 및 업무 상태 관리             | 가이드북 생성 및 재생성               |
| 주요 지표      | 응답 시간, 오류율, 요청량, CPU / Memory | Queue 적체, 대기 시간, 처리 시간, 실패율 |
| 확장 시 고려사항  | DB 연결 수, 조회 병목, Cache 효율      | LLM 호출 한도, 동시 처리 수, 호출 비용   |
| 축소 시 보호 대상 | 처리 중인 요청 및 연결                 | 처리 중인 생성 작업                 |

→ Workload별 자원 요구사항과 Scaling 정책을 분리하여 적용

# [ 2. Kubernetes 도구 선택 ]

# Kubernetes 도구 검토

**비교 대상:** kubeadm / Amazon EKS / Google Kubernetes Engine(GKE)

## 1. 도구 선정 기준

1. Control Plane 구축 및 운영 부담
2. 기존 AWS 인프라와의 통합 및 마이그레이션
3. 장애 발생 시 책임 범위와 복구 방식
4. Worker Node 및 네트워크 운영 책임
5. 지속적인 비용과 운영 인력
6. 배포 및 운영 자동화 구성 가능성

## 2. Kubernetes 구성 요소와 운영 책임

### 2.1 Control Plane과 Worker Node

Kubernetes는 **Control Plane**과 **Worker Node**로 구분된다.

| 구성 요소 | 역할 |
| --- | --- |
| kube-apiserver | Kubernetes API 요청 처리 |
| etcd | 클러스터 상태 정보 저장 |
| kube-scheduler | 새 Pod를 배치할 Node 결정 |
| kube-controller-manager | 실제 상태를 원하는 상태에 맞추도록 조정 |
| kubelet | 각 Node에서 Pod 실행 상태 관리 |
| containerd 등 Container Runtime | 실제 컨테이너 실행 |

- **Control Plane:** 클러스터 전체의 상태 관리
- **Worker Node:** 애플리케이션 Pod 실행

Control Plane에 장애가 발생해도 기존 Pod가 즉시 종료되는 것은 아니다. 다만 새로운 Pod 생성이나 클러스터 차원의 상태 조정은 영향을 받을 수 있다.

### 2.2 Control Plane 관리

Control Plane 운영에는 다음 작업이 포함된다.

- API Server, Scheduler, Controller Manager의 가용성 유지
- etcd 고가용성, 데이터 보존 및 장애 복구
- Control Plane 서버와 인증서 관리
- Kubernetes 버전 업그레이드
- 보안 패치 및 구성 요소 유지보수
- 장애 탐지, 원인 분석 및 복구

**도구별 책임**

- **kubeadm:** Control Plane 직접 관리
- **EKS:** AWS가 Control Plane 관리
- **GKE:** Google Cloud가 Control Plane 관리

### 2.3 Pod 네트워크

- **kubeadm:** CNI를 별도로 설치하고 구성해야 함
- **EKS Standard:** AWS VPC CNI 활용
- **GKE Standard:** GKE가 제공하는 기본 Pod 네트워킹 활용

## 3. 도구별 비교

### 3.1 kubeadm

kubeadm은 Kubernetes 클러스터를 초기화하고 구성하는 도구로, Kubernetes 클러스터를 직접 구축하고 운영하는 방식이다.

**장점**

- Control Plane 및 클러스터 구성에 대한 높은 제어권
- 클라우드 사업자에 대한 종속성을 상대적으로 줄일 수 있음
- 온프레미스와 클라우드 VM 등 다양한 인프라에서 구축 가능

**운영 책임**

- Control Plane 고가용성 구성
- etcd 백업·복원 및 장애 대응
- Control Plane 업그레이드와 인증서 관리
- CNI 및 필수 구성 요소 설치·운영
- Worker Node OS·런타임·네트워크 관리
- 클러스터 장애 진단과 복구 절차 수립

**검토 결과**

인프라 담당자가 2명이고, 플랫폼 운영 외에도 CI/CD, 모니터링, 장애 대응을 담당한다는 가정에서는 Control Plane까지 직접 운영하는 부담이 크다.

### 3.2 Amazon EKS — AWS 관리형 Kubernetes

AWS가 Kubernetes Control Plane을 관리하는 서비스이다.

**장점**

- API Server, etcd 등 Control Plane 기반 운영을 AWS에 위임
- 기존 AWS VPC, IAM, ECR, ALB 등과 통합 가능
- 기존 RDS, SQS, S3 등을 유지하면서 Kubernetes로 이전 가능
- Kubernetes 표준 API와 Helm·GitOps 활용 가능

**운영 책임 (EKS Standard 기준)**

- Worker Node 용량 및 수명 주기 관리
- VPC CNI Add-on 등 클러스터 구성 요소의 설정·버전 관리
- 애플리케이션 배포 및 장애 대응
- IAM·RBAC·네트워크 보안 구성
- 로그, 메트릭, 알림 및 운영 절차 수립
- Kubernetes 업그레이드 계획과 애플리케이션 호환성 검증

**검토 결과**

기존 AWS 서비스를 유지하면서 Kubernetes 실행 환경을 도입할 수 있으므로, 클라우드 간 데이터 및 서비스 이전 범위를 줄일 수 있다.

반면 EKS 클러스터 비용과 Worker Node, 네트워크, 로깅 등의 비용이 발생한다.

### 3.3 Google GKE — Google Cloud 관리형 Kubernetes

Google Cloud가 Kubernetes Control Plane을 관리하는 서비스이다.

**장점**

- 관리형 Control Plane 제공
- Kubernetes 표준 API와 Helm·GitOps 활용 가능
- GKE 기본 네트워킹 및 Google Cloud 서비스와 통합 가능

**현재 환경의 제약**

현재 인프라는 AWS를 사용하고 있으므로 GKE 도입 시 다음 두 가지 방식을 검토해야 한다.

**① GKE와 기존 AWS 서비스를 함께 사용**

- GKE 애플리케이션에서 AWS RDS, SQS, S3 등에 접근
- 클라우드 간 네트워크 및 인증 구성 필요
- 클라우드 간 통신 지연과 데이터 전송 비용 검토 필요
- 장애 대응 시 두 클라우드의 상태를 함께 확인해야 함

**② 주요 인프라를 Google Cloud로 이전**

- RDS MySQL 이전 및 데이터 정합성 검증
- S3·ECR 등 저장소 및 이미지 배포 경로 변경
- IAM, 네트워크, Terraform 구성 변경
- 서비스 전환과 롤백 절차 수립

**검토 결과**

GKE 도입 시 기존 AWS 인프라와의 추가 통합 작업 또는 주요 서비스의 마이그레이션 작업이 발생한다.

## 4. 비교 결과 및 잠정 선정

### 4.1 핵심 비교

| 비교 항목 | kubeadm | EKS Standard | GKE Standard |
| --- | --- | --- | --- |
| Control Plane 운영 | 자체 운영 | AWS 관리 | Google 관리 |
| Pod 자동 복구 | 지원 | 지원 | 지원 |
| kubectl 사용 | 지원 | 지원 | 지원 |
| Helm·GitOps | 지원 | 지원 | 지원 |
| 기본 Pod 네트워킹 | 별도 CNI 구성 필요 | AWS VPC CNI 활용 | GKE 기본 네트워킹 활용 |
| Worker Node 운영 | 자체 운영 | 사용자 책임 | 사용자 책임 |
| 기존 AWS 인프라 연계 | 직접 구성 | AWS 내 통합 | 클라우드 간 통합 또는 이전 |
| 주요 부담 | Control Plane까지 직접 운영 | 관리형 서비스 비용 및 남은 운영 업무 | AWS와의 통합 또는 마이그레이션 |

### 4.2 결론

**현재 전제를 기준으로 Amazon EKS를 잠정 선정**

**선정 근거**

1. Control Plane 운영 책임 감소: API Server, etcd 등 핵심 구성 요소의 기반 운영을 AWS에 위임할 수 있다.
2. 기존 AWS 인프라 유지: RDS, SQS, S3, VPC 등 기존 인프라를 유지하면서 Kubernetes를 도입할 수 있다.
3. 추가 마이그레이션 범위 최소화: GKE 도입 시 필요한 클라우드 간 통합 또는 주요 인프라 이전 작업을 피할 수 있다.

**추가 검토 사항**

- EKS Standard와 EKS Auto Mode 중 운영 방식 선정
- 실제 트래픽과 리소스 요구량에 따른 비용 산정
- Worker Node 운영, 장애 복구 및 모니터링 방안 검증