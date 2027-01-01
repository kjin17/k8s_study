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
export KARPENTER_VERSION="1.16.0"  # ~~1.0.0~~(지원 종료) → 2026-12-30 확인: 최신 1.16.0, LTS 는 1.14.5(2027-07까지)·1.9.6(2027-02까지)
                                   #   아래 IAM 정책 이름은 1.16.0 템플릿 기준이다. 다른 판을 쓰면 그 판의 Getting Started 를 본다
export K8S_VERSION="1.36"          # ~~1.30~~ → Karpenter 1.16 은 쿠버네티스 1.32 이상만 지원
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

---

## 실습 1: EKS 클러스터 + Karpenter 설치

> 2026-12-30 정정: IAM·큐·클러스터 생성 단계를 공식 [Getting Started](https://karpenter.sh/docs/getting-started/getting-started-with-karpenter/)(v1.16.0) 절차로 바꿨다. ~~노드 역할을 `eksctl create iamserviceaccount`(IRSA)로 만들고 `karpenter-controller-policy.json` 을 직접 넣던 옛 단계~~ 는 그대로는 끝까지 돌지 않는다. 노드 역할(`KarpenterNodeRole-…`)은 **EC2 가 맡는 역할**이어야 하고, 컨트롤러 정책과 인터럽션 큐도 먼저 있어야 한다. 셋 다 공식 CloudFormation 템플릿이 만든다 [근거]. 공식 절차에서 Zonal Shift 와 kube-scheduler 설정은 뺐고, 네임스페이스와 노드 크기는 이 실습 값을 그대로 뒀다. 실제 계정에서 실행해 보지는 않았다.

```bash
# 1) 노드 역할, 컨트롤러 정책, 인터럽션 SQS 큐(이름 = 클러스터 이름) 생성
export TEMPOUT="$(mktemp)"
curl -fsSL "https://raw.githubusercontent.com/aws/karpenter-provider-aws/v${KARPENTER_VERSION}/website/content/en/preview/getting-started/getting-started-with-karpenter/cloudformation.yaml" > "${TEMPOUT}" \
&& aws cloudformation deploy \
  --stack-name "Karpenter-${CLUSTER_NAME}" \
  --template-file "${TEMPOUT}" \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides "ClusterName=${CLUSTER_NAME}"

# 2) EKS 클러스터 생성 (컨트롤러 권한은 EKS Pod Identity 로 연결)
#    metadata.tags 의 karpenter.sh/discovery 는 실습 2 의 서브넷·보안 그룹 선택에 쓰인다
eksctl create cluster -f - <<EOF
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig
metadata:
  name: ${CLUSTER_NAME}
  region: ${AWS_REGION}
  version: "${K8S_VERSION}"
  tags:
    karpenter.sh/discovery: ${CLUSTER_NAME}
iam:
  withOIDC: true
  podIdentityAssociations:
    - namespace: karpenter
      serviceAccountName: karpenter
      roleName: ${CLUSTER_NAME}-karpenter
      permissionPolicyARNs:
        - arn:aws:iam::${AWS_ACCOUNT_ID}:policy/KarpenterControllerNodeLifecyclePolicy-${CLUSTER_NAME}
        - arn:aws:iam::${AWS_ACCOUNT_ID}:policy/KarpenterControllerIAMIntegrationPolicy-${CLUSTER_NAME}
        - arn:aws:iam::${AWS_ACCOUNT_ID}:policy/KarpenterControllerEKSIntegrationPolicy-${CLUSTER_NAME}
        - arn:aws:iam::${AWS_ACCOUNT_ID}:policy/KarpenterControllerInterruptionPolicy-${CLUSTER_NAME}
        - arn:aws:iam::${AWS_ACCOUNT_ID}:policy/KarpenterControllerResourceDiscoveryPolicy-${CLUSTER_NAME}
iamIdentityMappings:
  - arn: "arn:aws:iam::${AWS_ACCOUNT_ID}:role/KarpenterNodeRole-${CLUSTER_NAME}"
    username: system:node:{{EC2PrivateDNSName}}
    groups:
      - system:bootstrappers
      - system:nodes
managedNodeGroups:
  - name: system
    amiFamily: AmazonLinux2023
    instanceType: t3.medium
    desiredCapacity: 2
    minSize: 2
    maxSize: 2
addons:
  - name: eks-pod-identity-agent
EOF

# 3) 이 계정에서 Spot 을 처음 쓴다면 서비스 연결 역할 생성 (이미 있으면 오류가 나도 괜찮다)
aws iam create-service-linked-role --aws-service-name spot.amazonaws.com || true

# 4) Karpenter 설치
helm registry logout public.ecr.aws

helm upgrade --install karpenter \
  oci://public.ecr.aws/karpenter/karpenter \
  --version "${KARPENTER_VERSION}" \
  --namespace karpenter --create-namespace \
  --set "settings.clusterName=${CLUSTER_NAME}" \
  --set "settings.interruptionQueue=${CLUSTER_NAME}" \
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
        karpenter.sh/discovery: ${CLUSTER_NAME}   # 실습 1 의 클러스터 태그와 같은 값
  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: ${CLUSTER_NAME}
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

# 노드 강제 교체
# ~~kubectl annotate nodepool default karpenter.sh/do-not-disrupt=false --overwrite~~
#   → NodePool 자체의 어노테이션은 드리프트 비교 대상이 아니라서 노드가 바뀌지 않는다 (2026-12-30 정정)
# 하나만: 드레인한 뒤 인스턴스까지 종료한다. 수동 삭제라 disruption 예산은 적용되지 않는다
kubectl delete nodeclaim <nodeclaim-name>
# 전체를 드리프트로: spec.template 을 바꾸면 기존 노드가 Drifted 가 되고 예산 안에서 차례로 교체된다
kubectl patch nodepool default --type merge \
  -p '{"spec":{"template":{"metadata":{"annotations":{"example.com/rotate":"1"}}}}}'

# 실습 정리
kubectl delete deployment inflate spot-workload
kubectl delete nodepool default spot-pool
kubectl delete ec2nodeclass default
helm uninstall karpenter --namespace karpenter
aws cloudformation delete-stack --stack-name "Karpenter-${CLUSTER_NAME}"   # 실습 1 에서 만든 역할·정책·큐
# 이 클러스터 태그가 붙은, Karpenter 가 만든 launch template 을 지운다. jq 필요 (2027-01-01 덧붙임, 공식 정리 스크립트)
aws ec2 describe-launch-templates --filters "Name=tag:karpenter.k8s.aws/cluster,Values=${CLUSTER_NAME}" |
    jq -r ".LaunchTemplates[].LaunchTemplateName" |
    xargs -I{} aws ec2 delete-launch-template --launch-template-name {}
eksctl delete cluster --name ${CLUSTER_NAME}
```

> 수동 삭제와 드리프트의 근거: [Karpenter 문서 Disruption](https://karpenter.sh/docs/concepts/disruption/) 의 Manual Methods·Drift 절, 코어 v1.16.0 `pkg/apis/v1/nodepool.go` 의 `Hash()`(`spec.template` 으로 해시를 만든다) [근거] (2026-12-30 확인)
> launch template 삭제의 근거: Karpenter v1.16.0 Getting Started 의 [`step17-cleanup.sh`](https://github.com/aws/karpenter-provider-aws/blob/v1.16.0/website/content/en/docs/getting-started/getting-started-with-karpenter/scripts/step17-cleanup.sh) [근거] (2027-01-01 확인, 실제 계정에서 실행해 보지는 않았다)
