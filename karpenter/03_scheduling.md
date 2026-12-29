# 03. 스케줄링 — Provisioning 전략

## Pod가 노드를 선택하는 방법

Karpenter는 Pending Pod의 스케줄링 요구사항을 분석하여 최적 노드를 프로비저닝합니다.

---

## nodeSelector

```yaml
apiVersion: v1
kind: Pod
spec:
  nodeSelector:
    karpenter.sh/capacity-type: spot          # Spot 인스턴스 요청
    kubernetes.io/arch: amd64
    karpenter.k8s.aws/instance-family: m5     # 특정 인스턴스 패밀리

  containers:
    - name: app
      image: nginx
      resources:
        requests:
          cpu: "2"
          memory: "4Gi"
```

---

## Node Affinity

```yaml
spec:
  affinity:
    nodeAffinity:
      # 필수 조건 (Required)
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: karpenter.sh/capacity-type
                operator: In
                values: ["on-demand"]
              - key: karpenter.k8s.aws/instance-category
                operator: In
                values: ["m", "c"]

      # 선호 조건 (Preferred)
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 80
          preference:
            matchExpressions:
              - key: karpenter.k8s.aws/instance-generation
                operator: Gt
                values: ["5"]
        - weight: 20
          preference:
            matchExpressions:
              - key: topology.kubernetes.io/zone
                operator: In
                values: ["ap-northeast-2a"]
```

---

## Topology Spread Constraints

여러 노드/AZ에 Pod를 고르게 분산합니다. Karpenter는 이 조건을 만족하는 노드를 프로비저닝합니다.

```yaml
spec:
  topologySpreadConstraints:
    # AZ 간 균등 분산
    - maxSkew: 1
      topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: DoNotSchedule
      labelSelector:
        matchLabels:
          app: my-app

    # 노드 간 균등 분산
    - maxSkew: 2
      topologyKey: kubernetes.io/hostname
      whenUnsatisfiable: ScheduleAnyway
      labelSelector:
        matchLabels:
          app: my-app
```

---

## Tolerations (Taint 허용)

```yaml
spec:
  tolerations:
    - key: "nvidia.com/gpu"
      operator: "Exists"
      effect: "NoSchedule"
    - key: "spot"
      operator: "Equal"
      value: "true"
      effect: "NoSchedule"
```

---

## 리소스 요청 최적화

Karpenter는 Pod의 `resources.requests`를 기반으로 bin-packing 알고리즘을 사용하여
여러 Pod를 가장 효율적으로 수용하는 인스턴스 타입을 선택합니다.

```yaml
# 권장: 정확한 requests 설정
resources:
  requests:
    cpu: "1"          # 1 vCPU 필요
    memory: "2Gi"     # 2GiB RAM 필요
  limits:
    cpu: "2"
    memory: "4Gi"

# LimitRange로 기본값 설정
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: default
spec:
  limits:
    - default:
        cpu: "500m"
        memory: "512Mi"
      defaultRequest:
        cpu: "200m"
        memory: "256Mi"
      type: Container
```

---

## 여러 NodePool 우선순위

```yaml
# weight으로 NodePool 우선순위 설정
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: on-demand
spec:
  weight: 100   # 높을수록 우선 선택
  template:
    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["on-demand"]
---
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: spot
spec:
  weight: 10    # On-demand보다 낮은 우선순위
  template:
    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot"]
```

---

## Spot 인스턴스 전략

```yaml
# Spot 인터럽션 대응: 여러 인스턴스 패밀리 허용
spec:
  requirements:
    - key: karpenter.sh/capacity-type
      operator: In
      values: ["spot"]
    - key: karpenter.k8s.aws/instance-category
      operator: In
      values: ["c", "m", "r"]    # 여러 패밀리 허용 = 대체 가능성 증가
    - key: karpenter.k8s.aws/instance-size
      operator: In
      values: ["large", "xlarge", "2xlarge"]
```

```yaml
# Spot 인터럽션에 안전한 Pod 설계
spec:
  # Disruption Budget 설정
  terminationGracePeriodSeconds: 60

  # PodDisruptionBudget
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: my-app-pdb
spec:
  minAvailable: 2          # 최소 2개 Pod 유지
  selector:
    matchLabels:
      app: my-app
```
