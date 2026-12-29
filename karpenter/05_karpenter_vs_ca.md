# 05. Karpenter vs Cluster Autoscaler

## 개요 비교

| 항목 | Karpenter | Cluster Autoscaler (CA) |
|------|-----------|------------------------|
| 개발사 | ~~AWS → CNCF~~ → AWS 개발, 코어는 Kubernetes SIG Autoscaling(`kubernetes-sigs/karpenter`), AWS 구현은 `aws/karpenter-provider-aws` (2026-12-19 확인, kubernetes-sigs/karpenter README) | Kubernetes SIG |
| 출시 | 2021 | 2016 |
| 접근 방식 | 클라우드 API 직접 호출 | Node Group(ASG) 기반 |
| 프로비저닝 속도 | 빠름 (~30-60초) | 느림 (~2-5분) |
| 인스턴스 선택 | 동적 (Pod 요구사항 기반) | 정적 (사전 정의된 그룹) |
| 비용 최적화 | 높음 (Consolidation) | 낮음 |
| 설정 복잡도 | 낮음 | 높음 (Node Group 사전 구성) |
| 멀티 클라우드 | ~~제한적~~ → 넓어짐. 코어 README 기준 AWS·Azure·GCP·Alibaba·OCI·Huawei·IBM Cloud·Cluster API·Proxmox 등 15곳 넘는 구현(일부 커뮤니티·알파). 성숙도는 프로바이더마다 다르다 (2026-12-19 확인, kubernetes-sigs/karpenter README) | 넓음 |
| 성숙도 | ~~신생~~ → v1.0(v1 API, 2024-08) 이후 v1.15 까지 왔고, 6개월마다 LTS 를 지정하는 지원 제도를 운영 중(2026-12 LTS 1.14.x·1.9.x) (2026-12-19 확인, SUPPORT.md·Releases) | 성숙 |

---

## 동작 방식 차이

### Cluster Autoscaler 방식

```
Pod Pending
    │
    ▼
CA가 어느 Node Group을 확장할지 결정
(사전 정의된 Node Group 중 선택)
    │
    ▼
Node Group의 ASG(Auto Scaling Group) DesiredCapacity 증가
    │
    ▼
ASG가 EC2 인스턴스 시작
    │
    ▼
노드 Ready (~2-5분)

단점:
- Node Group마다 인스턴스 타입 고정
- 비용 최적화 어려움
- Pending Pod에 맞지 않는 Node Group 선택 가능성
```

### Karpenter 방식

```
Pod Pending
    │
    ▼
Karpenter가 Pod 요구사항 직접 분석
(cpu/memory/nodeSelector/affinity 등)
    │
    ▼
최적 인스턴스 타입 동적 계산
(가격, 가용성, 리소스 fit 고려)
    │
    ▼
EC2 RunInstances API 직접 호출
    │
    ▼
노드 Ready (~30-60초)

장점:
- Pod에 딱 맞는 인스턴스 선택
- 빠른 프로비저닝
- Spot + On-Demand 자동 혼합
```

---

## 스케일다운 비교

### Cluster Autoscaler 스케일다운

```
노드가 10분 이상 활용도 낮음 + Pod 재배치 가능
    │
    ▼
노드 Cordon → Drain
    │
    ▼
ASG DesiredCapacity 감소 → 인스턴스 종료

한계: 빈 노드만 삭제, 비효율 노드 통합 불가
```

### Karpenter Consolidation

```
비효율 노드 감지 (활용도 낮거나 더 저렴한 인스턴스로 대체 가능)
    │
    ▼
Pod를 다른 노드로 이동 (Bin-packing 재계산)
    │
    ▼
빈 노드 즉시 삭제

장점: 적극적인 비용 최적화 (비어있지 않아도 통합)
```

---

## 선택 가이드

### Karpenter 선택 시

```
✅ AWS EKS 환경 (주력 플랫폼)
✅ 빠른 스케일아웃 필요 (게임, 이벤트 트래픽)
✅ 비용 최적화 최우선 (Spot 적극 활용)
✅ 다양한 인스턴스 타입 활용
✅ 운영 복잡도 최소화 (Node Group 관리 불필요)
```

### Cluster Autoscaler 선택 시

```
✅ 멀티 클라우드 환경 (GKE, AKS, EKS 혼합)
✅ On-Prem / vSphere 환경
✅ 엄격한 인스턴스 타입 제어 필요
✅ 기존 Node Group 기반 인프라 유지
✅ 성숙한 솔루션 필요 (안정성 우선)
```

---

## 함께 사용하기

```yaml
# Karpenter와 CA 공존 가능
# - 시스템 Node Group (kube-system): CA 관리
# - 애플리케이션 노드: Karpenter 관리

# ~~CA 관리 노드에 레이블 추가: kubectl label node <node> karpenter.sh/registered=false~~
#   → 필요 없고 효과도 없다. Karpenter 는 NodeClaim 이 있는(자기가 만든) 노드만 회수한다
# 어느 쪽이 관리하는 노드인지 확인 (NODEPOOL 칸이 차 있으면 Karpenter)
kubectl get nodes -L karpenter.sh/nodepool,eks.amazonaws.com/nodegroup
```

> 2026-12-30 정정. 근거: 코어 v1.16.0 `pkg/controllers/state/statenode.go` 는 NodeClaim 이 없는 노드를 「node isn't managed by karpenter」로 회수 대상에서 빼고, `registered` 라벨은 Karpenter 노드에서만 읽는다 [근거]. 대신 조심할 것은 늘릴 때다. 둘 다 Pending Pod 를 보고 움직이므로, 한 Pod 를 두 쪽이 같이 받을 수 있으면 노드가 겹쳐 뜰 수 있다. 워크로드마다 `nodeSelector` 나 taint 로 갈 곳을 하나로 정한다 [추론].
