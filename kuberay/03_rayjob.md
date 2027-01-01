# 03. RayJob

## RayJob이란?

일회성 Ray 작업(배치 학습, 데이터 처리 등)을 Kubernetes Job처럼 실행합니다.
작업 완료 후 Ray 클러스터를 자동으로 삭제하여 자원을 반환합니다.

---

## 기본 RayJob

```yaml
apiVersion: ray.io/v1
kind: RayJob
metadata:
  name: ml-training-job
spec:
  # 제출할 Python 엔트리포인트
  entrypoint: python /app/train.py --epochs 100 --lr 0.001

  # 작업 완료 후 클러스터 삭제 정책
  # Never / OnSuccess / OnJobFinished   # ~~열거형~~ → shutdownAfterJobFinishes 는 true/false 불리언. 세분 정책은 deletionStrategy.deletionRules (2026-10-30 확인, kuberay v1.7.1 rayjob_types.go)
  shutdownAfterJobFinishes: true
  ttlSecondsAfterFinished: 60

  # 작업 타임아웃
  activeDeadlineSeconds: 7200   # 2시간

  # Ray 클러스터 설정 (인라인)
  rayClusterSpec:
    rayVersion: "2.9.0"   # ~~2.9.0~~ → 2.59.0 (2026-10-30 확인, github.com/ray-project/ray/releases ray-2.59.0)
    headGroupSpec:
      rayStartParams:
        dashboard-host: "0.0.0.0"
        num-cpus: "0"
      template:
        spec:
          containers:
            - name: ray-head
              image: rayproject/ray-ml:2.9.0   # ~~ray-ml~~ → rayproject/ray:2.59.0 + runtime_env pip (ray-ml 이미지 중단, updates/2026-10.md)
              resources:
                requests:
                  cpu: "2"
                  memory: "8Gi"

    workerGroupSpecs:
      - groupName: workers
        replicas: 4
        rayStartParams: {}
        template:
          spec:
            containers:
              - name: ray-worker
                image: rayproject/ray-ml:2.9.0   # ~~ray-ml~~ → rayproject/ray:2.59.0 + runtime_env pip (ray-ml 이미지 중단, updates/2026-10.md)
                resources:
                  requests:
                    cpu: "8"
                    memory: "16Gi"
```

---

## GPU 학습 RayJob

```yaml
apiVersion: ray.io/v1
kind: RayJob
metadata:
  name: llm-finetuning
spec:
  entrypoint: python /app/finetune_llm.py --model llama2-7b --dataset /data/train.jsonl

  runtimeEnvYAML: |
    working_dir: /app
    pip:
      - transformers==4.38.0
      - datasets==2.17.0
      - accelerate==0.27.0
      - deepspeed==0.13.1

  shutdownAfterJobFinishes: true
  ttlSecondsAfterFinished: 300

  rayClusterSpec:
    rayVersion: "2.9.0"   # ~~2.9.0~~ → 2.59.0 (2026-10-30 확인, github.com/ray-project/ray/releases ray-2.59.0)
    headGroupSpec:
      rayStartParams:
        num-cpus: "0"
        num-gpus: "0"
      template:
        spec:
          containers:
            - name: ray-head
              image: rayproject/ray-ml:2.9.0-gpu   # ~~ray-ml~~ → rayproject/ray:2.59.0-gpu (ray-ml 이미지 중단, updates/2026-10.md)
              resources:
                requests:
                  cpu: "4"
                  memory: "16Gi"

    workerGroupSpecs:
      - groupName: gpu-workers
        replicas: 4           # 4 GPU 워커 (A100 × 4 = 분산 학습)
        rayStartParams:
          num-gpus: "1"
        template:
          spec:
            containers:
              - name: ray-worker
                image: rayproject/ray-ml:2.9.0-gpu   # ~~ray-ml~~ → rayproject/ray:2.59.0-gpu (ray-ml 이미지 중단, updates/2026-10.md)
                resources:
                  requests:
                    cpu: "12"
                    memory: "64Gi"
                    nvidia.com/gpu: "1"
                  limits:
                    nvidia.com/gpu: "1"
                volumeMounts:
                  - name: model-cache
                    mountPath: /models
                  - name: dataset
                    mountPath: /data
            volumes:
              - name: model-cache
                persistentVolumeClaim:
                  claimName: model-cache-pvc
              - name: dataset
                persistentVolumeClaim:
                  claimName: dataset-pvc
            tolerations:
              - key: nvidia.com/gpu
                operator: Exists
                effect: NoSchedule
```

---

## 기존 클러스터에 작업 제출

```yaml
# 별도 클러스터를 새로 만들지 않고 기존 클러스터 활용
apiVersion: ray.io/v1
kind: RayJob
metadata:
  name: quick-job
spec:
  entrypoint: python -c "import ray; ray.init(); print(ray.cluster_resources())"

  # 기존 RayCluster 참조
  # ~~ray.io/cluster-name~~ → ray.io/cluster. KubeRay 는 이 키에서만 클러스터 이름을 읽는다.
  #   다른 키를 적으면 기존 클러스터를 찾지 못한다 (2027-01-01 정정, v1.8.0 소스와 공식 샘플)
  clusterSelector:
    ray.io/cluster: my-ray-cluster

  shutdownAfterJobFinishes: false   # 기존 클러스터 유지
```

출처: KubeRay v1.8.0 [`constant.go`](https://github.com/ray-project/kuberay/blob/v1.8.0/ray-operator/controllers/ray/utils/constant.go) `RayJobClusterSelectorKey`, [`rayjob_controller.go`](https://github.com/ray-project/kuberay/blob/v1.8.0/ray-operator/controllers/ray/rayjob_controller.go), 공식 샘플 [`ray-job.use-existing-raycluster.yaml`](https://github.com/ray-project/kuberay/blob/v1.8.0/ray-operator/config/samples/ray-job.use-existing-raycluster.yaml) [근거] (2027-01-01 확인)

---

## RayJob 상태 확인

```bash
# Job 상태 확인
kubectl get rayjob
kubectl describe rayjob ml-training-job

# 로그 확인
kubectl logs -l job-name=ml-training-job --tail=-1
# ~~kubectl logs $(kubectl get pod -l ray.io/job-name=ml-training-job -o name)~~
#   → KubeRay 에 없는 라벨이다. 위의 job-name(제출용 쿠버네티스 Job 이름 = RayJob 이름)을 쓴다 (2026-12-30 정정, v1.8.0 constant.go)

# Ray Dashboard에서 확인
kubectl port-forward svc/ml-training-job-raycluster-head-svc 8265:8265
```

---

## Python 엔트리포인트 예시 (train.py)

```python
import ray
from ray import train
from ray.train.torch import TorchTrainer
from ray.train import ScalingConfig

@ray.remote
def preprocess(data_path: str):
    """전처리 원격 함수"""
    import pandas as pd
    df = pd.read_csv(data_path)
    return df.to_dict()

def train_func(config):
    """각 워커에서 실행되는 학습 함수"""
    import torch
    from ray.train.torch import get_device

    model = MyModel(config["hidden_size"])
    model = train.torch.prepare_model(model)

    for epoch in range(config["num_epochs"]):
        loss = train_epoch(model, config)
        train.report({"loss": loss, "epoch": epoch})

# 분산 학습 실행
trainer = TorchTrainer(
    train_loop_per_worker=train_func,
    train_loop_config={"hidden_size": 256, "num_epochs": 10},
    scaling_config=ScalingConfig(
        num_workers=4,
        use_gpu=True,
        resources_per_worker={"GPU": 1, "CPU": 4},
    ),
)
result = trainer.fit()
print(f"Best checkpoint: {result.best_checkpoints}")
```

---

## 2026-10-30 확인: 작업 끝난 뒤 정리 정책 (deletionStrategy)

`shutdownAfterJobFinishes` 는 「끝나면 클러스터를 지운다/안 지운다」 두 값뿐입니다. KubeRay v1.6 부터 `RayJobDeletionPolicy` 피처 게이트가 Beta·기본 켜짐이 되면서 `spec.deletionStrategy` 로 성공/실패별·시간차 정리를 적을 수 있습니다. 출처: github.com/ray-project/kuberay v1.7.1 `ray-operator/apis/ray/v1/rayjob_types.go` [근거]

```yaml
spec:
  # deletionRules 를 쓰면 shutdownAfterJobFinishes·전역 ttlSecondsAfterFinished 와 함께 못 씁니다
  deletionStrategy:
    deletionRules:
      - policy: DeleteWorkers          # 성공하면 워커만 먼저 내림 (GPU 반환)
        condition:
          jobStatus: SUCCEEDED
          ttlSeconds: 0
      - policy: DeleteCluster          # 10분 뒤 헤드까지 정리 (로그 볼 시간)
        condition:
          jobStatus: SUCCEEDED
          ttlSeconds: 600
      - policy: DeleteNone             # 실패하면 남겨 두고 디버깅
        condition:
          jobStatus: FAILED
```

- `policy` 값: `DeleteCluster`·`DeleteWorkers`·`DeleteSelf`·`DeleteNone`. `condition.jobStatus` 는 `SUCCEEDED`·`FAILED`, 또는 `jobDeploymentStatus: Failed`. [근거]
- 규칙 모드(`deletionRules`)는 `shutdownAfterJobFinishes`·옛 `onSuccess`/`onFailure`·전역 `ttlSecondsAfterFinished` 와 섞을 수 없습니다. 시간차는 규칙마다 `condition.ttlSeconds` 로. [근거]
- 옛 `onSuccess`/`onFailure` 는 소스 주석에 「1.6.0 에서 제거 예정」이라 적혀 있지만 v1.7.1 에도 남아 있습니다. 새로 쓰는 매니페스트는 `deletionRules` 로 시작하는 편이 안전합니다. [근거]+[추론]
- 컨트롤러가 꺼져 있던 동안 여러 규칙이 동시에 기한을 넘기면, 가장 영향이 큰 규칙(예: `DeleteSelf`)부터 실행됩니다. 「워커 먼저, 헤드 나중」 순서를 믿고 로그를 수집하는 설계라면 이 점을 감안합니다. [근거]
- GPU 관점: 학습이 끝나도 헤드 포드는 CPU 만 쓰니 `DeleteWorkers` → 지연 `DeleteCluster` 2단계가 「GPU 는 바로 반환, 로그는 잠시 보존」의 기본형이 됩니다. [추론]

### 확인 문제
1. `shutdownAfterJobFinishes: true` 와 `deletionRules` 를 같이 적으면? → 컨트롤러가 거부(규칙 모드와 배타).
2. 실패한 작업만 클러스터를 남기려면? → `jobStatus: FAILED` 에 `DeleteNone`.
3. `ttlSecondsAfterFinished: 60` 만 적고 `shutdownAfterJobFinishes: false` 면? → 전역 TTL>0 은 `shutdownAfterJobFinishes=true` 를 요구하므로 유효하지 않음.
