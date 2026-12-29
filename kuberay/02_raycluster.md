# 02. RayCluster

## RayCluster 기본 구성

```yaml
apiVersion: ray.io/v1
kind: RayCluster
metadata:
  name: my-ray-cluster
spec:
  rayVersion: "2.9.0"   # ~~2.9.0~~ → 2.59.0 (2026-10-30 확인, github.com/ray-project/ray/releases ray-2.59.0)

  # Head 노드 그룹
  headGroupSpec:
    rayStartParams:
      dashboard-host: "0.0.0.0"
      num-cpus: "0"           # Head는 작업 실행 제외
    template:
      spec:
        containers:
          - name: ray-head
            image: rayproject/ray:2.9.0   # ~~2.9.0~~ → rayproject/ray:2.59.0 (2026-10-30 확인, github.com/ray-project/ray/releases ray-2.59.0)
            resources:
              requests:
                cpu: "2"
                memory: "4Gi"
              limits:
                cpu: "2"
                memory: "4Gi"
            ports:
              - containerPort: 6379   # GCS
              - containerPort: 8265   # Dashboard
              - containerPort: 10001  # Client

  # Worker 노드 그룹 (여러 그룹 설정 가능)
  workerGroupSpecs:
    - groupName: worker-group
      replicas: 3
      minReplicas: 1
      maxReplicas: 10
      rayStartParams: {}
      template:
        spec:
          containers:
            - name: ray-worker
              image: rayproject/ray:2.9.0   # ~~2.9.0~~ → rayproject/ray:2.59.0 (2026-10-30 확인, github.com/ray-project/ray/releases ray-2.59.0)
              resources:
                requests:
                  cpu: "4"
                  memory: "8Gi"
                limits:
                  cpu: "4"
                  memory: "8Gi"
```

---

## GPU 클러스터 구성

```yaml
apiVersion: ray.io/v1
kind: RayCluster
metadata:
  name: gpu-ray-cluster
spec:
  rayVersion: "2.9.0"   # ~~2.9.0~~ → 2.59.0 (2026-10-30 확인, github.com/ray-project/ray/releases ray-2.59.0)

  headGroupSpec:
    rayStartParams:
      dashboard-host: "0.0.0.0"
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
    # CPU Worker 그룹
    - groupName: cpu-workers
      replicas: 2
      minReplicas: 0
      maxReplicas: 10
      template:
        spec:
          containers:
            - name: ray-worker
              image: rayproject/ray-ml:2.9.0   # ~~ray-ml~~ → rayproject/ray:2.59.0 + runtime_env pip (ray-ml 이미지 중단, updates/2026-10.md)
              resources:
                requests:
                  cpu: "8"
                  memory: "16Gi"

    # GPU Worker 그룹
    - groupName: gpu-workers
      replicas: 2
      minReplicas: 0
      maxReplicas: 4
      rayStartParams:
        num-gpus: "1"
      template:
        spec:
          containers:
            - name: ray-worker
              image: rayproject/ray-ml:2.9.0-gpu   # ~~ray-ml~~ → rayproject/ray:2.59.0-gpu (ray-ml 이미지 중단, updates/2026-10.md)
              resources:
                requests:
                  cpu: "8"
                  memory: "32Gi"
                  nvidia.com/gpu: "1"
                limits:
                  nvidia.com/gpu: "1"
          tolerations:
            - key: nvidia.com/gpu
              operator: Exists
              effect: NoSchedule
```

---

## 클러스터 접속

```bash
# 클러스터 상태 확인
kubectl get raycluster
kubectl get pods -l ray.io/cluster=my-ray-cluster

# Dashboard 포트포워딩
kubectl port-forward svc/my-ray-cluster-head-svc 8265:8265
# http://localhost:8265

# Ray Client 접속 (Python)
# import ray
# ray.init("ray://localhost:10001")

# 헤드 노드에 직접 접속
kubectl exec -it $(kubectl get pod -l ray.io/node-type=head -o name) -- /bin/bash

# 클러스터 상태 확인
ray status
```

---

## 환경변수 및 시크릿 주입

```yaml
workerGroupSpecs:
  - groupName: workers
    template:
      spec:
        containers:
          - name: ray-worker
            image: rayproject/ray-ml:2.9.0   # ~~ray-ml~~ → rayproject/ray:2.59.0 + runtime_env pip (ray-ml 이미지 중단, updates/2026-10.md)
            env:
              - name: PYTHONPATH
                value: "/app"
              - name: AWS_ACCESS_KEY_ID
                valueFrom:
                  secretKeyRef:
                    name: aws-credentials
                    key: access_key
              - name: AWS_SECRET_ACCESS_KEY
                valueFrom:
                  secretKeyRef:
                    name: aws-credentials
                    key: secret_key
            volumeMounts:
              - name: model-storage
                mountPath: /models
        volumes:
          - name: model-storage
            persistentVolumeClaim:
              claimName: model-pvc
```

---

## 2026-10-30 확인: 이 문서 예시를 지금 쓸 때

- 판번호: 위 YAML 의 `2.9.0` 은 2026-04 작성 당시 값입니다. 2026-10-30 기준 Ray 최신은 **2.59.0**(2026-10-02), 그 뒤 2.58.1·2.57.1 패치(2026-10-21, Ray Data 콜백 버그·base-extra 이미지에 google-cloud-cli 추가)만 나왔습니다. 출처: github.com/ray-project/ray/releases [근거]
- GPU 이미지: Docker Hub 에 `rayproject/ray:2.59.0-gpu` 태그가 2026-10-02 에 올라와 있고, CUDA 판을 고정하려면 `2.59.0-py<파이썬>-cu<판>` 형식(cu118~cu130)을 씁니다. 출처: hub.docker.com/v2/repositories/rayproject/ray/tags [근거]
- `rayproject/ray-ml` 은 2025-10-01 이후 태그 갱신이 없고 KubeRay v1.7.1 도 샘플에서 걷어냈습니다(updates/2026-10.md). 라이브러리는 이미지에 굽거나 `runtime_env` 의 `pip` 로 넣습니다. [근거]+[추론]
- `rayVersion` 과 컨테이너 이미지의 Ray 판은 같아야 합니다. 둘이 다르면 오퍼레이터가 판단하는 기능 분기(예: 토큰 인증, Ray 2.55 이상)가 실제 런타임과 어긋납니다. [추론]
- ~~Ray 2.61 부터 원격 클러스터도 토큰 인증이 기본 켜짐 예정이라, 2.61 이상으로 올릴 땐 `spec.authOptions` 를 먼저 넣어야 대시보드·Job 제출이 막히지 않습니다(updates/2026-10.md).~~ → Ray 2.61.0(2026-12-05)에서 실제로 기본 켜짐이 됐고, 결과는 KubeRay 판에 따라 다릅니다. 아래 절 참고 (2026-12-24 확인, ray-2.61.0 릴리스 노트) [근거]

---

## 2026-12-24 확인: Ray 2.61 토큰 인증과 KubeRay 판 조합

| KubeRay | `authOptions` | Ray 2.61 클러스터의 결과 |
|---|---|---|
| 1.7.x 이하 | 없음 | 헤드가 「no authentication token was found」로 시작 실패 |
| 1.7.x 이하 | 없음 + 모든 포드에 `RAY_AUTH_MODE=disabled` | 인증 꺼진 채 동작 |
| 1.7.0 이상 | `mode: token` | 인증 켜짐. 오퍼레이터가 토큰 Secret 을 만들고 포드에 주입 |
| 1.8.0 이상 | 없음 | 오퍼레이터가 `RAY_AUTH_MODE=disabled` 를 자동으로 넣어 **인증 꺼진 채** 동작 |

출처: ray-2.61.0 릴리스 노트 「KubeRay」 절, KubeRay v1.8.0 `controllers/ray/common/pod.go` [근거]

- 올리는 순서: 오퍼레이터를 1.8.0 으로 먼저 올리고 Ray 이미지를 나중에 올리면, 매니페스트를 고치지 않아도 첫 줄의 시작 실패를 피합니다. [추론]
- 1.8.0 으로 올렸다고 보안이 켜지는 것은 아닙니다. 「Ray 2.61 은 기본 인증」이라는 말이 KubeRay 에서는 성립하지 않으니, 인증이 필요하면 `authOptions.mode: token` 을 직접 적습니다. [근거]+[추론]
- `RAY_AUTH_MODE` 를 `envFrom` 으로만 넣으면 1.8.0 이 못 보고 기본값으로 덮습니다. `env` 에 적거나 `authOptions` 를 씁니다. 출처: pod.go 주석 [근거]
- 인증을 켜면 Prometheus 메트릭도 토큰 없이는 401 입니다. 수집 설정에 토큰을 넣거나, 헤드·워커·오토스케일러 컨테이너 모두에 `RAY_AUTH_SKIP_METRICS=1` 을 넣습니다. 출처: KubeRay v1.8.0 `config/prometheus/podMonitor.yaml` [근거]
- `authOptions.enableK8sTokenAuth`(쿠버네티스 RBAC 위임)는 Ray 2.55 이상, 단독 RayCluster 에서만 됩니다. RayJob·RayService 는 미지원이고 `secretName` 과 같이 못 씁니다. 출처: v1.8.0 `validation.go`·`raycluster_types.go` [근거]
