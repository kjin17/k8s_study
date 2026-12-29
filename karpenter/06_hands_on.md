# 06. 실습 예제

## 실습 환경 (AWS EKS)

```bash
# 사전 요구사항
# - AWS CLI 설치 및 자격증명 설정
# - eksctl 설치
# - kubectl 설치
# - helm 설치

export CLUSTER_NAME="karpenter-lab"
export AWS_REGION="ap-northeast-2"
export KARPENTER_VERSION="1.0.0"   # 원문 보존(1.0 은 지원 종료). 2026-12-24 확인: 최신 1.15.5, LTS 는 1.14.5(2027-07까지)·1.9.5(2027-02까지)
                                   #   새로 할 땐 이 중에서 고른다. 상세는 updates/2026-12.md
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

---

## 실습 1: EKS 클러스터 + Karpenter 설치

> ⚠️ 아래 명령은 흐름을 보기 위한 예시이고 그대로는 끝까지 돌지 않는다(2026-12-29 확인, 실행해 보지는 않음). 노드 역할(`KarpenterNodeRole-…`)은 IRSA 가 아니라 **EC2 가 맡는 IAM 역할**이어야 하고, `karpenter-controller-policy.json` 과 인터럽션 큐를 만드는 단계도 빠져 있다. 실제 설치는 공식 [Getting Started](https://karpenter.sh/docs/getting-started/getting-started-with-karpenter/) 의 CloudFormation 절차를 따른다.

```bash
# EKS 클러스터 생성 (Karpenter 전용 노드 없이)
eksctl create cluster \
  --name ${CLUSTER_NAME} \
  --region ${AWS_REGION} \
  --version 1.30 \
  --nodegroup-name system \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 2 \
  --nodes-max 2 \
  --managed

# Karpenter IAM 정책 생성
aws iam create-policy \
  --policy-name "KarpenterControllerPolicy-${CLUSTER_NAME}" \
  --policy-document file://karpenter-controller-policy.json

# IRSA 생성
eksctl create iamserviceaccount \
  --name karpenter \
  --namespace karpenter \
  --cluster ${CLUSTER_NAME} \
  --role-name "KarpenterControllerRole-${CLUSTER_NAME}" \
  --attach-policy-arn "arn:aws:iam::${AWS_ACCOUNT_ID}:policy/KarpenterControllerPolicy-${CLUSTER_NAME}" \
  --approve

# Karpenter 노드용 인스턴스 프로파일
eksctl create iamserviceaccount \
  --name karpenter-node \
  --namespace karpenter \
  --cluster ${CLUSTER_NAME} \
  --role-name "KarpenterNodeRole-${CLUSTER_NAME}" \
  --attach-policy-arn arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy \
  --attach-policy-arn arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy \
  --attach-policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly \
  --attach-policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore \
  --approve

# Karpenter 설치
helm registry logout public.ecr.aws

helm upgrade --install karpenter \
  oci://public.ecr.aws/karpenter/karpenter \
  --version "${KARPENTER_VERSION}" \
  --namespace karpenter --create-namespace \
  --set "settings.clusterName=${CLUSTER_NAME}" \
  --set "settings.interruptionQueue=${CLUSTER_NAME}" \
  --set "serviceAccount.annotations.eks\.amazonaws\.com/role-arn=arn:aws:iam::${AWS_ACCOUNT_ID}:role/KarpenterControllerRole-${CLUSTER_NAME}" \
  --set controller.resources.requests.cpu=1 \
  --set controller.resources.requests.memory=1Gi \
  --wait

# 설치 확인
kubectl get pods -n karpenter
```

---

## 실습 2: NodePool + NodeClass 생성

```bash
# EC2NodeClass 생성
kubectl apply -f - <<EOF
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata:
  name: default
spec:
  amiSelectorTerms:
    - alias: al2023@latest
  subnetSelectorTerms:
    - tags:
        kubernetes.io/cluster/${CLUSTER_NAME}: owned
  securityGroupSelectorTerms:
    - tags:
        kubernetes.io/cluster/${CLUSTER_NAME}: owned
  role: "KarpenterNodeRole-${CLUSTER_NAME}"
  tags:
    Name: "karpenter-node"
    ManagedBy: karpenter
EOF

# NodePool 생성
kubectl apply -f - <<EOF
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: default
spec:
  template:
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["on-demand", "spot"]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["c", "m", "r"]
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64"]
  limits:
    cpu: 100
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 1m
EOF

# 확인
kubectl get nodepool
kubectl get ec2nodeclass
```

---

## 실습 3: 스케일아웃 테스트

```bash
# Deployment 배포 (리소스 요청 있음)
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: inflate
spec:
  replicas: 1
  selector:
    matchLabels:
      app: inflate
  template:
    metadata:
      labels:
        app: inflate
    spec:
      containers:
        - name: inflate
          image: public.ecr.aws/eks-distro/kubernetes/pause:3.7
          resources:
            requests:
              cpu: "1"
              memory: "1.5Gi"
EOF

# 스케일아웃 (새 노드 프로비저닝 유도)
kubectl scale deployment inflate --replicas=5

# 노드 프로비저닝 관찰 (약 30-60초)
kubectl get nodes -w

# NodeClaim 확인 (Karpenter가 생성한 노드 요청)
kubectl get nodeclaims

# Karpenter 로그 확인
kubectl logs -n karpenter -l app.kubernetes.io/name=karpenter -c controller -f
```

---

## 실습 4: Consolidation (통합) 테스트

```bash
# 노드가 여러 개 있는 상태에서
kubectl get nodes

# 리소스 요청 줄이기 (기존 노드가 과잉 상태)
kubectl scale deployment inflate --replicas=1

# Consolidation 관찰 (1분 후 불필요 노드 삭제)
watch kubectl get nodes

# Karpenter 이벤트 확인
kubectl get events --field-selector reason=Consolidated -A
```

---

## 실습 5: Spot 전용 NodePool

```bash
kubectl apply -f - <<EOF
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: spot-pool
spec:
  template:
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot"]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["c", "m"]
        - key: karpenter.k8s.aws/instance-size
          operator: NotIn
          values: ["nano", "micro", "small"]
      taints:
        - key: spot
          value: "true"
          effect: NoSchedule
  limits:
    cpu: 200
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 30s
EOF

# Spot 전용 Pod 배포
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: spot-workload
spec:
  replicas: 3
  selector:
    matchLabels:
      app: spot-workload
  template:
    metadata:
      labels:
        app: spot-workload
    spec:
      tolerations:
        - key: spot
          value: "true"
          effect: NoSchedule
      nodeSelector:
        karpenter.sh/capacity-type: spot
      containers:
        - name: app
          image: public.ecr.aws/eks-distro/kubernetes/pause:3.7
          resources:
            requests:
              cpu: "500m"
              memory: "512Mi"
EOF
```

---

## 유용한 명령어

```bash
# NodePool 상태
kubectl get nodepool -o wide

# NodeClaim 목록 (Karpenter 관리 노드)
kubectl get nodeclaims

# 특정 노드의 NodeClaim
kubectl get nodeclaim -o jsonpath='{.items[*].metadata.name}'

# 노드별 리소스 사용량
kubectl describe nodepool default | grep -A5 "Resources"

# Karpenter 이벤트 확인
kubectl get events -n karpenter --sort-by='.lastTimestamp'

# 노드 강제 교체 (Drift 트리거)
kubectl annotate nodepool default \
  karpenter.sh/do-not-disrupt=false --overwrite

# 실습 정리
kubectl delete deployment inflate spot-workload
kubectl delete nodepool default spot-pool
kubectl delete ec2nodeclass default
eksctl delete cluster --name ${CLUSTER_NAME}
```
