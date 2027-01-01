# 02. NodePool & NodeClass

## NodePool

노드 생성 정책을 정의하는 핵심 CRD입니다.
어떤 Pod를 수용할지, 어떤 인스턴스를 생성할지, 언제 삭제할지를 설정합니다.

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: default
spec:
  # 템플릿: 생성될 노드 정의
  template:
    metadata:
      labels:
        nodepool: default
        env: production
    spec:
      # 연결할 NodeClass 참조
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default

      # 허용할 요구사항 (Pod nodeSelector와 매칭)
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["on-demand", "spot"]
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64"]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["c", "m", "r"]         # 컴퓨팅/범용/메모리 최적화
        - key: karpenter.k8s.aws/instance-generation
          operator: Gt
          values: ["3"]                   # 4세대 이상만
        - key: kubernetes.io/os
          operator: In
          values: ["linux"]

      # 노드에 자동 적용할 Taint
      taints: []

      # ~~노드 시작 후 준비 타임아웃~~ → 노드 생성 때 잠깐 붙이는 테인트. 다른 시스템(CNI 에이전트 등)이 준비를 마치고 지운다고 가정하며, Pod 가 이걸 견딜 필요는 없다. 실제로 붙는 시작 테인트를 여기 빠뜨리면 Karpenter 가 노드를 계속 새로 띄울 수 있다 (2026-12-19 확인, karpenter.sh concepts/nodepools.md)
      startupTaints:
        - key: node.cloudprovider.kubernetes.io/uninitialized
          effect: NoSchedule

      # 개별 노드 종료 시한
      expireAfter: 720h   # 30일 후 자동 교체

  # 클러스터 전체 한도
  limits:
    cpu: 1000
    memory: 2000Gi

  # Disruption 정책
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 1m
    budgets:
      - nodes: "10%"       # 동시에 최대 10%만 교체
```

---

## NodePool — 다중 설정 예시

```yaml
# GPU 전용 NodePool
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: gpu
spec:
  template:
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: gpu-class
      requirements:
        - key: karpenter.k8s.aws/instance-family
          operator: In
          values: ["p3", "p4", "g4dn", "g5"]
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["on-demand"]   # GPU는 On-Demand만
      taints:
        - key: nvidia.com/gpu
          effect: NoSchedule    # GPU Pod만 배치
  limits:
    cpu: 200
    memory: 800Gi
    nvidia.com/gpu: "20"

---
# Spot 전용 NodePool (비용 최적화)
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: spot-workers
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
          values: ["nano", "micro", "small"]   # 소형 제외
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 30s    # Spot은 빠른 통합
```

---

## EC2NodeClass (AWS 전용)

AWS 인프라 설정을 담당합니다.

```yaml
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata:
  name: default
spec:
  # AMI 설정
  amiSelectorTerms:
    - alias: al2023@latest           # Amazon Linux 2023 최신
    # - alias: bottlerocket@latest   # Bottlerocket OS
    # - id: ami-0123456789abcdef0    # 특정 AMI ID
    # - tags:
    #     Name: "custom-k8s-ami-*"

  # 서브넷 (태그 기반 자동 선택)
  subnetSelectorTerms:
    - tags:
        karpenter.sh/discovery: ${CLUSTER_NAME}
        Tier: private

  # 보안 그룹
  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: ${CLUSTER_NAME}

  # IAM 인스턴스 프로파일
  role: "KarpenterNodeRole-${CLUSTER_NAME}"

  # EBS 루트 볼륨
  blockDeviceMappings:
    - deviceName: /dev/xvda
      ebs:
        volumeSize: 50Gi
        volumeType: gp3
        iops: 3000
        throughput: 125
        encrypted: true
        kmsKeyID: "arn:aws:kms:..."  # 선택

  # User Data (노드 초기화 스크립트)
  # ~~max_map_count~~ → vm.max_map_count (2026-12-30 정정: 커널 파라미터 이름에 vm. 이 붙어야 적용된다)
  userData: |
    #!/bin/bash
    echo "vm.max_map_count=262144" >> /etc/sysctl.d/99-custom.conf
    sysctl -p /etc/sysctl.d/99-custom.conf

  # 태그 (생성되는 EC2 인스턴스에 적용)
  tags:
    Name: "karpenter-node-${CLUSTER_NAME}"
    Environment: production
    ManagedBy: karpenter

  # IMDS 설정
  metadataOptions:
    httpEndpoint: enabled
    httpProtocolIPv6: disabled
    httpPutResponseHopLimit: 1   # 보안 강화
    httpTokens: required         # IMDSv2 필수
```
