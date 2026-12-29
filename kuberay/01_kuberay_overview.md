# 01. KubeRay & Ray 개요

## Ray란?

UC Berkeley RISELab에서 개발한 **분산 컴퓨팅 프레임워크**입니다.
Python 코드를 최소한의 변경으로 분산 실행할 수 있으며,
ML 학습, 하이퍼파라미터 튜닝, 모델 서빙, 데이터 처리를 통합합니다.

---

## KubeRay란?

Ray 클러스터를 Kubernetes 위에서 운영하기 위한 **오픈소스 오퍼레이터**입니다.
CNCF Sandbox 프로젝트이며, Ray 생태계의 Kubernetes 표준 배포 방식입니다.

> 2026-10-09 확인: KubeRay 리포 README 는 여전히 「CNCF sandbox project」라고 적고 있습니다. 반면 **Ray 본체**는 2025-10-22 Anyscale 이 PyTorch Foundation 에 기증해 PyTorch·vLLM·DeepSpeed 와 같은 재단 소속이 되었습니다 (출처: Linux Foundation 보도자료 「PyTorch Foundation Welcomes Ray…」, github.com/ray-project/kuberay README). [근거]

---

## Ray 아키텍처

```
┌─────────────────────────────────────────────────┐
│                  Ray Cluster                     │
│                                                  │
│  ┌─────────────────────────────────────────┐    │
│  │             Head Node                    │    │
│  │  - GCS (Global Control Store)            │    │
│  │  - Scheduler                             │    │
│  │  - Dashboard (포트 8265)                 │    │
│  │  - Ray Serve Controller (서빙 시)        │    │
│  └─────────────────────────────────────────┘    │
│          │ 작업 분배                              │
│  ┌───────┴─────────────────────┐                │
│  │         Worker Nodes         │                │
│  │  ┌──────────┐ ┌──────────┐  │                │
│  │  │ Worker 1 │ │ Worker 2 │  │                │
│  │  │ Raylet   │ │ Raylet   │  │                │
│  │  │ Object   │ │ Object   │  │                │
│  │  │ Store    │ │ Store    │  │                │
│  │  └──────────┘ └──────────┘  │                │
│  └──────────────────────────────┘                │
└─────────────────────────────────────────────────┘
```

---

## KubeRay CRD ~~3종~~ → 4종 (2026-10-09 확인)

| CRD | 용도 |
|-----|------|
| `RayCluster` | Ray 분산 클러스터 생성/관리 |
| `RayJob` | 일회성 배치 작업 (학습, 전처리) |
| `RayService` | 온라인 서빙 (Ray Serve 기반) |
| `RayCronJob` | (v1.6 추가, Alpha·기본 꺼짐) cron 식으로 RayJob 을 주기 실행. `--feature-gates=RayCronJob=true` 필요 — 2026-10-09 확인, KubeRay v1.6.0 릴리스 노트 |

---

## Ray 핵심 개념

### Task (원격 함수)

```python
import ray

ray.init()

@ray.remote
def add(a, b):
    return a + b

# 분산 실행
futures = [add.remote(i, i) for i in range(10)]
results = ray.get(futures)
```

### Actor (분산 객체)

```python
@ray.remote
class Counter:
    def __init__(self):
        self.count = 0

    def increment(self):
        self.count += 1
        return self.count

# 여러 워커에 Actor 분산
counters = [Counter.remote() for _ in range(4)]
```

---

## 설치 (Helm)

```bash
# KubeRay Operator 설치
helm repo add kuberay https://ray-project.github.io/kuberay-helm/
helm repo update

helm install kuberay-operator kuberay/kuberay-operator \
  --namespace ray-system \
  --create-namespace \
  --version 1.1.0   # ~~1.1.0~~ → 1.7.1 (2026-10-09 확인, github.com/ray-project/kuberay/releases v1.7.1, 2026-09-21)

# 설치 확인
kubectl get pods -n ray-system
kubectl get crd | grep ray
```
