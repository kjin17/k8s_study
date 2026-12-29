# 04. Disruption — 노드 회수 및 최적화

## Disruption이란?

불필요하거나 비효율적인 노드를 제거하여 클러스터를 최적화하는 메커니즘입니다.
비용 절감과 리소스 효율화의 핵심입니다.

---

## Disruption 종류

| 종류 | 설명 | 트리거 |
|------|------|--------|
| **Expiration** | 노드 수명 만료 | `expireAfter` 설정 시간 초과 |
| **Consolidation** | 노드 통합 | 비어있거나 활용도가 낮을 때 |
| **Drift** | 노드 드리프트 | NodePool/NodeClass 변경 감지 |
| **Interruption** | Spot 중단 | AWS Spot 인터럽션 알림 수신 |

---

## Consolidation (통합)

여러 노드에 분산된 Pod를 적은 수의 노드로 재배치하여 빈 노드를 삭제합니다.

```yaml
spec:
  disruption:
    # WhenEmpty: 빈 노드만 삭제
    # WhenEmptyOrUnderutilized: 활용도 낮은 노드도 통합
    # Balanced: 절감액 대비 Pod 교란이 클 때는 건너뜀 (v1.14+ 추가, 아래 절)
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 1m    # 1분 후 통합 시도

    # 동시 교체 예산 (안전 장치)
    budgets:
      - nodes: "10%"                    # 전체의 10%만 동시 교체
      - nodes: "0"                      # 특정 시간대 중지
        schedule: "0 0 * * mon-fri"     # UTC 0시 = 한국 시간 평일 오전 9시
        duration: 8h                    # 8시간 동안
```

> ⚠️ **`schedule` 은 항상 UTC 다.** 시간대를 지정하는 방법이 없으니 한국 시간에서 9시간을 빼서 적는다. `0 9 * * mon-fri` 로 적으면 한국 시간 18시부터 막히고 낮에는 교체가 열린다. (2026-12-29 정정, 출처: [Karpenter 문서 Disruption](https://karpenter.sh/docs/concepts/disruption/)) [근거]

---

## Expiration (수명 만료)

노드를 주기적으로 교체하여 항상 최신 AMI/설정으로 유지합니다.

```yaml
spec:
  template:
    spec:
      expireAfter: 720h   # 30일 후 자동 교체 (AMI 업데이트 강제)
      # expireAfter: Never  # 만료 없음
```

---

## Drift (드리프트)

NodePool 또는 NodeClass 설정이 변경되면 기존 노드를 새 설정으로 교체합니다.

```bash
# 예: AMI를 새 버전으로 업데이트
kubectl edit ec2nodeclass default
# amiSelectorTerms: al2023@v20240101 → al2023@latest

# Karpenter가 Drift 감지 → 기존 노드 순차 교체
kubectl get nodeclaims
# STATUS: Drifted → 교체 대기
```

---

## Disruption Budget 상세 설정

```yaml
disruption:
  budgets:
    # 기본: 전체의 10% 동시 교체
    - nodes: "10%"

    # 최소 절대값 유지
    - nodes: "5"       # 동시에 최대 5개 교체

    # 업무 시간에는 교체 중지 (운영 안정성)
    - nodes: "0"
      schedule: "0 0 * * mon-fri"   # UTC 0시 = 한국 시간 평일 9시
      duration: 9h                  # 9시간 동안 금지

    # 주말에는 더 조심스럽게 (한 번에 1개만)
    - nodes: "1"
      schedule: "0 15 * * fri"      # UTC 금요일 15시 = 한국 시간 토요일 0시
      duration: 48h                 # 한국 시간 월요일 0시까지
```

> 여러 줄이 동시에 걸리면 **가장 작은 값**이 적용된다. 그래서 늘 켜진 `10%`·`5` 위에 주말용 `20%` 를 더해도 주말에 더 빨라지지 않는다. 주말에 풀고 싶으면 평일 쪽을 `schedule` 로 조인다. (2026-12-29 정정) [근거]

> ⚠️ **예산은 `expireAfter` 만료를 막지 않는다.** 예산이 막는 것은 드리프트·빈 노드 정리·통합·노드 복구뿐이고, 수명이 다한 노드는 업무 시간이어도 바로 드레인을 시작한다. `expireAfter` 를 적지 않아도 기본값이 720h 다. 업무 시간을 꼭 지켜야 하면 `expireAfter: Never` 로 두고 AMI 교체는 예산이 적용되는 드리프트에 맡기는 방법이 있다 [추론]. (2026-12-30 확인, 출처: [Karpenter 문서 Disruption](https://karpenter.sh/docs/concepts/disruption/)) [근거]

---

## Pod 수준 Disruption 제어

```yaml
# 1. PodDisruptionBudget — 최소 가용 Pod 보장
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: critical-app-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: critical-app

---
# 2. do-not-disrupt 어노테이션 — 특정 Pod 보호
apiVersion: v1
kind: Pod
metadata:
  annotations:
    karpenter.sh/do-not-disrupt: "true"   # 이 Pod가 있는 노드는 삭제 안 함
spec:
  containers:
    - name: critical-job
      image: myapp

---
# 3. terminationGracePeriodSeconds — 충분한 종료 시간
spec:
  terminationGracePeriodSeconds: 120   # 2분 대기

---
# 4. preStop Hook — 종료 전 정리 작업
lifecycle:
  preStop:
    exec:
      command: ["/bin/sh", "-c", "sleep 10 && /app/graceful-shutdown.sh"]
```

---

## Spot 인터럽션 처리

AWS는 Spot 인터럽션 2분 전에 알림을 보냅니다.
Karpenter는 이를 자동으로 처리합니다.

```bash
# Karpenter 설치 시 인터럽션 큐 설정 필요
helm upgrade --install karpenter ... \
  --set "settings.interruptionQueue=${CLUSTER_NAME}"
```

```
Spot 인터럽션 알림 수신 (2분 전)
    │
    ▼
Karpenter가 해당 노드 Cordon (새 Pod 배치 차단)
    │
    ▼
Pod Drain (기존 Pod 이동)
    │
    ▼
대체 노드 프로비저닝 (On-Demand 또는 다른 Spot)
    │
    ▼
Pod 재배치 완료
```

---

## 비용 최적화 전략

```yaml
# 1. 혼합 구성: On-Demand (기본) + Spot (확장)
# NodePool 1: On-Demand (weight 높음, 핵심 워크로드)
# NodePool 2: Spot (weight 낮음, 배치/비중요 워크로드)

# 2. 빠른 통합 설정
disruption:
  consolidationPolicy: WhenEmptyOrUnderutilized
  consolidateAfter: 30s   # 빠른 통합

# 3. 적절한 expireAfter
template:
  spec:
    expireAfter: 168h     # 1주일 (보안 패치 주기)
```

---

## 2026-10 보강: v1.14~v1.15 에서 달라진 Disruption

> 2026-10-27 확인. 출처는 karpenter.sh 문서 원본(`aws/karpenter-provider-aws` 리포 `website/content/en/docs/concepts/disruption.md`, `reference/settings.md`)과 v1.15.0 릴리스 노트.

### Balanced 통합 정책 (v1.14 문서부터)

`consolidationPolicy` 가 두 개에서 세 개가 됐다 [근거]. `Balanced` 는 통합 동작마다 「NodePool 비용 중 몇 %를 아끼나」와 「NodePool 전체 Pod 교란 중 몇 %를 일으키나」를 비교해, 절감이 충분히 클 때만 실행한다. 기본은 Pod 하나당 같은 무게이고, 우선순위가 높은 Pod 는 더 무겁게 센다 [근거].

```yaml
spec:
  disruption:
    consolidationPolicy: Balanced
```

판단 근거는 `ConsolidationApproved` 이벤트와 `karpenter_consolidation_score` 지표로 남는다 [근거]. v1.13 판 문서에는 이 정책이 없고 v1.14 판 문서부터 있다(구현 PR kubernetes-sigs/karpenter#2962, 2026-07-01 머지) [근거].

### 예산(budgets)의 reasons

예산 한 줄을 특정 사유에만 걸 수 있다. 사유는 `Drifted`, `Underutilized`, `Empty`, `Unhealthy`(노드 자동 복구) 네 가지이고, ~~reasons 를 비우면 전부에 적용된다~~ → reasons 를 비우면 **1.15 에서는 네 가지 전부**, **1.16 부터는 `Unhealthy` 를 뺀 세 가지**에 적용된다. 1.16 에서 노드 자동 복구까지 막거나 늦추려면 `Unhealthy` 를 직접 적는다 (2026-12-30 확인, [업그레이드 가이드](https://karpenter.sh/docs/upgrading/upgrade-guide/) 1.16.0 절). 여러 줄이 걸리면 그 사유에 해당하는 줄들 중 최솟값을 쓴다 [근거].

```yaml
disruption:
  budgets:
    - nodes: "0"
      reasons: ["Underutilized"]      # 업무 시간엔 통합만 멈추고
      schedule: "0 0 * * mon-fri"     # UTC, 한국 시간 9시
      duration: 9h
    - nodes: "10%"                    # 드리프트(AMI 교체)는 계속 허용
```

### terminationGracePeriod (NodePool 템플릿)

`spec.template.spec.terminationGracePeriod` 는 노드 드레인이 시작된 뒤 최대 대기 시간이다. 지나면 남은 Pod 를 강제로 지우고 인스턴스를 끝낸다 [근거]. 위 「Pod 수준 Disruption 제어」의 `do-not-disrupt` 와 PDB 는 이 값이 있으면 드리프트를 무한정 막지 못한다. 공식 문서는 `do-not-disrupt` Pod 가 있는 클러스터에서 `expireAfter` 만 두고 `terminationGracePeriod` 를 비워 두지 말라고 권한다. 최대 노드 수명은 `expireAfter + terminationGracePeriod` 다 [근거].

### 노드 자동 복구 (NodeRepair, 알파)

- `--feature-gates NodeRepair=true` 로 켠다(v1.1 알파, 2026-10 현재도 기본 꺼짐) [근거].
- 순서: 자동 방식은 한 번에 하나씩, 복구 → 드리프트 → 통합 순으로 돈다 [근거].
- kubelet 의 `Ready` 와 EKS Node Monitoring Agent 가 올리는 상태 조건을 보고, 허용 시간을 넘기면 교체한다. NodePool 노드의 20% 넘게 아프면 상관 장애로 보고 복구를 멈춘다(`NodeRepairBlocked` 이벤트) [근거].
- v1.15 에서 복구가 일반 disruption 방식으로 편입돼 예산(`Unhealthy`)·드레인 규칙을 따른다. 옛 방식은 `--legacy-node-repair` 로 남겼고 폐기 예정이다 [근거].
- AWS 쪽 `RebootForRepair` 게이트(알파)를 켜면 재부팅으로 풀리는 GPU 오류는 교체 대신 재부팅한다. 24시간에 두 번 재부팅한 노드는 교체로 넘어간다 [근거]. GPU 노드가 비싸고 늦게 뜨는 환경에서 의미가 크다 [추론].
- 노드 하나만 빼려면 `karpenter.sh/do-not-repair: "true"` 를 붙인다 [근거].

### Terminate-first (용량 제약 NodePool)

예약 용량이 꽉 찼거나 정적 NodePool 이 상한에 걸려 대체 노드를 먼저 띄울 수 없으면, 드리프트·복구가 막혀 `DisruptionBlocked` 이벤트만 쌓인다. `TerminateFirstDrift`·`TerminateFirstRepair` 게이트(알파)를 켜면 먼저 지우고 나중에 띄운다. 예산·PDB·terminationGracePeriod 는 여전히 지킨다 [근거]. GPU 예약 용량을 꽉 채워 쓰는 클러스터에서 AMI 교체가 영영 안 되는 상황을 푸는 장치로 읽힌다 [추론].
