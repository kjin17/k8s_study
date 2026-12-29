# 05. 오토스케일링 및 자원 관리

## Ray Autoscaler

Ray 클러스터는 Pending 작업에 따라 Worker 노드를 자동으로 추가/제거합니다.

```yaml
workerGroupSpecs:
  - groupName: auto-workers
    replicas: 2           # 초기 Worker 수
    minReplicas: 0        # 0까지 스케일다운 가능
    maxReplicas: 20       # 최대 20개까지 확장
    rayStartParams: {}
    template:
      spec:
        containers:
          - name: ray-worker
            image: rayproject/ray-ml:2.9.0   # ~~ray-ml~~ → rayproject/ray:<버전>-gpu + runtime_env 로 의존성 설치 (2026-10-09 확인: Docker Hub ray-ml 마지막 태그 2025-10-01, KubeRay v1.7.1 은 ray-ml 태그 삭제로 샘플을 base 이미지로 교체)
            resources:
              requests:
                cpu: "4"
                memory: "8Gi"
```

---

## Karpenter + KubeRay 연동 (최적 조합)

Ray Autoscaler가 Worker Pod을 늘리면 → Karpenter가 자동으로 노드 프로비저닝합니다.

```yaml
# NodePool — Ray GPU Worker 전용
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: ray-gpu-pool
spec:
  template:
    metadata:
      labels:
        ray-node-type: gpu-worker
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: gpu-class
      requirements:
        - key: karpenter.k8s.aws/instance-family
          operator: In
          values: ["p3", "p4d", "g5"]
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["on-demand"]
      taints:
        - key: ray-gpu
          effect: NoSchedule

---
# RayCluster — Karpenter 노드에 스케줄
workerGroupSpecs:
  - groupName: gpu-workers
    minReplicas: 0
    maxReplicas: 8
    template:
      spec:
        tolerations:
          - key: ray-gpu
            operator: Exists
            effect: NoSchedule
        nodeSelector:
          ray-node-type: gpu-worker
        containers:
          - name: ray-worker
            resources:
              requests:
                nvidia.com/gpu: "1"
              limits:
                nvidia.com/gpu: "1"
```

---

## Ray Serve 오토스케일링

```python
@serve.deployment(
    # max_ongoing_requests 는 target 보다 20~50% 높게 (기본값 Ray 2.32 부터 100 → 5)
    # 2026-12-30 정정: autoscaling_config 안이 아니라 여기에 적는다.
    #   안에 넣으면 오류 없이 무시되고 기본값 5 로 돈다 (Ray 2.61.0 에서 실측)
    max_ongoing_requests=13,
    autoscaling_config={
        "min_replicas": 1,
        "initial_replicas": 2,
        "max_replicas": 20,
        # 레플리카당 동시 요청이 10을 초과하면 스케일아웃
        # ~~"target_num_ongoing_requests_per_replica": 10~~ → "target_ongoing_requests": 10
        # (2026-10-09 확인, docs.ray.io Advanced Ray Serve Autoscaling — 최신 문서엔 새 이름만, 기본값은 Ray 2.32 부터 2)
        "target_ongoing_requests": 10,
        # 스케일 업/다운 지연 (초)
        "upscale_delay_s": 30,
        "downscale_delay_s": 300,
    },
)
class MyService:
    pass
```

---

## 리소스 쿼터 설정

```yaml
# Ray 네임스페이스 리소스 제한
apiVersion: v1
kind: ResourceQuota
metadata:
  name: ray-quota
  namespace: ray-workloads
spec:
  hard:
    requests.cpu: "100"
    requests.memory: "200Gi"
    requests.nvidia.com/gpu: "8"
    limits.nvidia.com/gpu: "8"
    count/rayclusters.ray.io: "5"
    count/rayjobs.ray.io: "20"
```

---

## 멀티 GPU 전략

```python
# 데이터 병렬 학습 (각 GPU에 동일 모델)
from ray.train.torch import TorchTrainer
from ray.train import ScalingConfig

trainer = TorchTrainer(
    train_loop_per_worker=train_func,
    scaling_config=ScalingConfig(
        num_workers=8,          # 8 GPU 사용
        use_gpu=True,
        resources_per_worker={"GPU": 1},
    ),
)

# 텐서 병렬 (단일 모델을 여러 GPU에 분산)
# vLLM tensor_parallel_size=4 → 1 Actor에 4 GPU 할당
@serve.deployment(
    ray_actor_options={
        "num_gpus": 4,    # Actor당 4 GPU
    }
)
class LargeModel:
    def __init__(self):
        # 70B 모델 → 4 GPU에 분산
        self.model = load_model(tensor_parallel_size=4)
```

---

## 모니터링

```bash
# Ray Dashboard 접속
kubectl port-forward svc/my-cluster-head-svc 8265:8265
# http://localhost:8265
# - 클러스터 자원 현황
# - 작업 실행 상태
# - 노드별 GPU/CPU 사용률
# - 오토스케일링 이벤트

# Prometheus 메트릭 (Ray 내장)
kubectl port-forward svc/my-cluster-head-svc 8080:8080
# /metrics 엔드포인트에서 수집

# 주요 메트릭
# ray_cluster_active_nodes      — 활성 노드 수
# ray_cluster_resources_total   — 전체 자원
# ray_serve_num_replicas        — 서빙 레플리카 수
# ray_serve_num_ongoing_requests — 처리 중 요청 수
```
