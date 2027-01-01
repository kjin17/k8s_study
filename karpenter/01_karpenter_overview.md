# 01. Karpenter 개요 및 아키텍처

## Karpenter란?

Kubernetes 클러스터에서 워크로드의 요구에 따라 노드를 **실시간으로 프로비저닝/삭제**하는
오픈소스 노드 자동 확장 도구입니다.
AWS가 개발하여 2021년 출시, ~~2023년 CNCF Sandbox 프로젝트로 기증되었습니다.~~ → 코어는 CNCF Sandbox 가 아니라 **Kubernetes SIG Autoscaling** 산하 `kubernetes-sigs/karpenter` 로 옮겨졌고(2023년 하반기 [보도]), AWS 구현은 `aws/karpenter-provider-aws` 가 이 코어를 가져다 쓴다. Azure·Cluster API·IBM Cloud 등 다른 프로바이더도 같은 코어 위에 있다 [근거] (2026-10-27 확인, https://github.com/kubernetes-sigs/karpenter README)

---

## 아키텍처

```
┌──────────────────────────────────────────────┐
│               Karpenter Controller            │
│                                               │
│  ┌──────────────┐   ┌───────────────────┐    │
│  │  Provisioner  │   │   Disruption      │    │
│  │  (노드 생성)  │   │   Controller      │    │
│  └──────────────┘   │   (노드 회수/최적화)│    │
│                     └───────────────────┘    │
│  ┌────────────────────────────────────────┐  │
│  │    Scheduling Simulation               │  │
│  │    (Pod → 최적 인스턴스 타입 계산)     │  │
│  └────────────────────────────────────────┘  │
└──────────────────────────────────────────────┘
         │                        │
         ▼                        ▼
  Cloud Provider API         Kubernetes API
  (EC2/Azure/GCP)           (Pod/Node 감시)
```

---

## 핵심 CRD

| CRD | 역할 |
|-----|------|
| `NodePool` | 노드 생성 정책 정의 (제약조건, 제한, Disruption) |
| `NodeClaim` | Karpenter가 생성 요청한 노드 (내부 사용) |
| `EC2NodeClass` | AWS 전용 — AMI, 서브넷, 보안 그룹 등 인프라 설정 |

---

## 설치 (AWS EKS)

> ⚠️ 아래는 1.0 시절의 IRSA 방식 예시라 그대로 따라 하지 않는다. 실제로 설치할 때는 [06 실습 1](06_hands_on.md#실습-1-eks-클러스터--karpenter-설치)의 1.16.0 절차를 쓴다. 아래 예시가 붙이는 `KarpenterControllerPolicy-…` 정책은 1.16.0 [공식 CloudFormation 템플릿](https://github.com/aws/karpenter-provider-aws/blob/v1.16.0/website/content/en/docs/getting-started/getting-started-with-karpenter/cloudformation.yaml)에 없고, 여러 정책으로 나뉘어 있다 [근거] (2027-01-01 덧붙임)

```bash
# 환경 변수 설정
export CLUSTER_NAME="my-cluster"
export AWS_REGION="ap-northeast-2"
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export KARPENTER_VERSION="1.0.0"   # ~~1.0.0~~ → 2026-10-27 기준 최신 1.15.1, LTS 는 1.14.3(2027-07까지)·1.9.3(2027-02까지).
                                   #   1.0 은 지원 종료(SUPPORT.md 예시표상 2025-08 EOL). 판 고르는 법은 updates/2026-10.md
                                   #   → 2026-12-24 확인: 최신 1.15.5, LTS 는 1.14.5(2027-07까지)·1.9.5(2027-02까지). 상세는 updates/2026-12.md
                                   #   → 2026-12-30 확인: 최신 1.16.0(쿠버네티스 1.32 이상), LTS 는 1.14.5·1.9.6

# IAM 역할 생성 (IRSA)
eksctl create iamserviceaccount \
  --name karpenter \
  --namespace karpenter \
  --cluster ${CLUSTER_NAME} \
  --role-name "KarpenterControllerRole-${CLUSTER_NAME}" \
  --attach-policy-arn "arn:aws:iam::${AWS_ACCOUNT_ID}:policy/KarpenterControllerPolicy-${CLUSTER_NAME}" \
  --approve

# Helm으로 설치
helm registry logout public.ecr.aws
helm upgrade --install karpenter oci://public.ecr.aws/karpenter/karpenter \
  --version "${KARPENTER_VERSION}" \
  --namespace karpenter --create-namespace \
  --set "settings.clusterName=${CLUSTER_NAME}" \
  --set "settings.interruptionQueue=${CLUSTER_NAME}" \
  --set controller.resources.requests.cpu=1 \
  --set controller.resources.requests.memory=1Gi \
  --wait

# 설치 확인
kubectl get pods -n karpenter
kubectl get crd | grep karpenter
```

---

## 동작 흐름

```
1. Pod가 Pending 상태 (스케줄 불가)
        │
        ▼
2. Karpenter가 Pod의 요구사항 분석
   - resources (cpu/memory)
   - nodeSelector / affinity
   - tolerations
   - topologySpreadConstraints
        │
        ▼
3. 최적 인스턴스 타입 계산
   - 가격, 가용성, 리소스 적합성
   - Spot vs On-Demand
        │
        ▼
4. NodeClaim 생성 → 클라우드 API 호출
   (EC2 RunInstances / Azure VM / GCP Instance)
        │
        ▼
5. 노드 Ready → Pod 스케줄링 완료 (~30-60초)
```
