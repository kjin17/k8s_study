# 04. RayService

## RayService란?

Ray Serve 기반의 **온라인 모델 서빙**을 Kubernetes에서 운영합니다.
LLM, ML 모델의 HTTP API 엔드포인트를 자동으로 관리하며,
무중단 업데이트(Zero-downtime rollout)를 지원합니다.

---

## 기본 RayService

```yaml
apiVersion: ray.io/v1
kind: RayService
metadata:
  name: my-model-service
spec:
  # 서빙 설정 (Ray Serve config)
  serveConfigV2: |
    applications:
      - name: my_app
        import_path: serve_app:deployment
        route_prefix: /
        runtime_env:
          pip:
            - transformers==4.38.0
            - torch==2.1.0
        deployments:
          - name: MyModel
            num_replicas: 2
            ray_actor_options:
              num_cpus: 2
              num_gpus: 0
            max_concurrent_queries: 100   # ~~max_concurrent_queries~~ → max_ongoing_requests (2026-10-30 확인, ray-2.59.0 serve/schema.py 에 옛 이름 없음, 아래 절)

  # Ray 클러스터 설정
  rayClusterConfig:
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
      - groupName: serve-workers
        replicas: 2
        minReplicas: 1
        maxReplicas: 8
        template:
          spec:
            containers:
              - name: ray-worker
                image: rayproject/ray-ml:2.9.0   # ~~ray-ml~~ → rayproject/ray:2.59.0 + runtime_env pip (ray-ml 이미지 중단, updates/2026-10.md)
                resources:
                  requests:
                    cpu: "4"
                    memory: "16Gi"
```

---

## LLM 서빙 (vLLM 기반)

```yaml
apiVersion: ray.io/v1
kind: RayService
metadata:
  name: llm-service
spec:
  serveConfigV2: |
    applications:
      - name: llm
        import_path: llm_serve:deployment
        route_prefix: /v1
        runtime_env:
          pip:
            - vllm==0.3.0
        deployments:
          - name: LLMDeployment
            num_replicas: 1
            ray_actor_options:
              num_cpus: 4
              num_gpus: 1
            user_config:
              model: "meta-llama/Llama-2-7b-chat-hf"
              max_model_len: 4096
              tensor_parallel_size: 1

  rayClusterConfig:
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
      - groupName: gpu-serve-workers
        replicas: 1
        minReplicas: 1
        maxReplicas: 4
        rayStartParams:
          num-gpus: "1"
        template:
          spec:
            containers:
              - name: ray-worker
                image: rayproject/ray-ml:2.9.0-gpu   # ~~ray-ml~~ → rayproject/ray:2.59.0-gpu (ray-ml 이미지 중단, updates/2026-10.md)
                env:
                  - name: HUGGING_FACE_HUB_TOKEN
                    valueFrom:
                      secretKeyRef:
                        name: hf-token
                        key: token
                resources:
                  requests:
                    cpu: "8"
                    memory: "32Gi"
                    nvidia.com/gpu: "1"
                  limits:
                    nvidia.com/gpu: "1"
                volumeMounts:
                  - name: model-cache
                    mountPath: /root/.cache/huggingface
            volumes:
              - name: model-cache
                persistentVolumeClaim:
                  claimName: hf-model-cache-pvc
            tolerations:
              - key: nvidia.com/gpu
                operator: Exists
                effect: NoSchedule
```

---

## serve_app.py 예시

```python
from ray import serve
from fastapi import FastAPI
from pydantic import BaseModel
from transformers import pipeline

app = FastAPI()

class PredictRequest(BaseModel):
    text: str

@serve.deployment(
    # ~~num_replicas=2~~ → 지움. 숫자로 적은 num_replicas 와 autoscaling_config 를 데코레이터에 같이 쓰면
    #   ValueError 로 멈춘다 (2027-01-01 정정, Ray 2.61.0 에서 실측, serve/api.py)
    ray_actor_options={"num_cpus": 2},
    # target_ongoing_requests 보다 크게 적는다. 안 적으면 기본값 5 라서, target 이 10 이면
    #   「Autoscaling will never happen」 경고가 나온다 (2027-01-01 덧붙임, Ray 2.61.0 에서 실측)
    max_ongoing_requests=13,
    autoscaling_config={
        "min_replicas": 1,
        "max_replicas": 8,
        # ~~target_num_ongoing_requests_per_replica~~ → 옛 이름은 오류 없이 무시되고 기본값 2 로 돈다
        #   (2027-01-01 정정, Ray 2.61.0 에서 실측, serve/config.py)
        "target_ongoing_requests": 10,
    }
)
@serve.ingress(app)
class MyModel:
    def __init__(self):
        self.model = pipeline("text-classification", model="distilbert-base-uncased")

    @app.post("/predict")
    # ~~def predict(self, text: str)~~ → FastAPI 는 str 인자를 쿼리로 읽어서, 아래 curl 처럼
    #   JSON 본문을 보내면 422 가 난다 (2026-12-30 정정, FastAPI 0.170.3 에서 실측)
    def predict(self, req: PredictRequest):
        return self.model(req.text)

    @app.get("/health")
    def health(self):
        return {"status": "healthy"}

deployment = MyModel.bind()
```

출처: Ray 2.61.0 소스 [`serve/api.py`](https://github.com/ray-project/ray/blob/ray-2.61.0/python/ray/serve/api.py), [`serve/config.py`](https://github.com/ray-project/ray/blob/ray-2.61.0/python/ray/serve/config.py) [근거] (2027-01-01 확인. 데코레이터 설정만 실행해 봤고, 모델을 올려 서빙해 보지는 않았다)

---

## 무중단 업데이트 (Zero-downtime Rollout)

```bash
# 새 버전으로 업데이트 (serveConfigV2 변경)
kubectl patch rayservice my-model-service --type='merge' -p '
{
  "spec": {
    "serveConfigV2": "applications:\n  - name: my_app\n    import_path: serve_app_v2:deployment\n    deployments:\n      - name: MyModel\n        num_replicas: 3\n"
  }
}'

# 업데이트 상태 확인
kubectl get rayservice my-model-service
# SERVE STATUS가 Running → Updating → Running으로 전환

kubectl describe rayservice my-model-service
```

---

## 서비스 접속

```bash
# RayService 상태 확인
kubectl get rayservice
kubectl get svc | grep my-model-service

# 서비스 포트포워딩
kubectl port-forward svc/my-model-service-serve-svc 8000:8000

# API 호출 테스트
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"text": "This is a great product!"}'

# Dashboard
kubectl port-forward svc/my-model-service-head-svc 8265:8265
```

---

## Ingress 연동

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: llm-ingress
  annotations:
    nginx.ingress.kubernetes.io/proxy-read-timeout: "300"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "300"
spec:
  rules:
    - host: llm.example.com
      http:
        paths:
          - path: /v1
            pathType: Prefix
            backend:
              service:
                name: llm-service-serve-svc
                port:
                  number: 8000
```

---

## 2026-10-30 확인: 옛 Serve 설정 이름은 조용히 무시된다 (2026-10-31 실측)

- Ray 2.59.0 소스의 `serve/schema.py` `DeploymentSchema` 에는 `max_ongoing_requests` 만 있고 `max_concurrent_queries` 는 없습니다. 오토스케일 설정(`serve/config.py`)도 `target_ongoing_requests` 만 있습니다. 출처: github.com/ray-project/ray 태그 ray-2.59.0 [근거]
- `DeploymentSchema` 는 `extra="forbid"` 가 아니라서(같은 파일의 LoggingConfig 등과 달리) 모르는 키를 오류 없이 넘길 수 있습니다. 그러면 위 예시의 `max_concurrent_queries: 100` 은 적용되지 않고 기본값(`max_ongoing_requests` 5, updates/2026-10.md)으로 돕니다. [실측 2026-10-31, Ray 2.59.0]
- 실측(Ray 2.59.0 설치본, `ServeApplicationSchema` 검증 → 컨트롤러의 `override_deployment_info()` 로 최종 `deployment_config` 확인, 오류·경고 출력 0건):

| 코드 데코레이터 | 설정 YAML | 실제 `max_ongoing_requests` | 실제 `target_ongoing_requests` |
|---|---|---|---|
| `max_ongoing_requests=7` | 옛 `max_concurrent_queries: 100` | **7** | - |
| 미지정 | 옛 `max_concurrent_queries: 100` | **5** (기본값) | - |
| 미지정·7 | 옛 `target_num_ongoing_requests_per_replica: 10` | 5·7 | **2** (기본값) |
| 미지정·7 | 새 키(`max_ongoing_requests: 100`·`target_ongoing_requests: 10`) | 100 | 10.0 |

- 코드에서 `@serve.deployment(max_concurrent_queries=…)` 처럼 kwargs 로 쓰면 `TypeError` 로 바로 막히고, `serveConfigV2`·`serve deploy` YAML 에서만 조용히 무시됩니다. RayService 를 실클러스터에 올려 본 것은 아닙니다(대시보드 REST 도 같은 `ServeDeploySchema` 로 검증하므로 결론은 같을 것으로 봄 [추론]).
- 결과로 보이는 증상: 레플리카당 동시 요청이 5에서 막혀 큐가 쌓이고, 오토스케일러가 예상보다 일찍 레플리카를 늘립니다. LLM 서빙처럼 배치로 GPU 를 채우는 앱(vLLM 등)은 `max_ongoing_requests` 를 배치 크기에 맞춰 명시해야 합니다. [추론]
- 고쳐 쓰는 형태:

```yaml
        deployments:
          - name: MyModel
            # ~~num_replicas: 2~~ → 숫자로 적은 num_replicas 는 설정 YAML 에서도 autoscaling_config 와 같이 못 쓴다 (2027-01-01 정정, Ray 2.61.0 에서 실측)
            max_ongoing_requests: 100
            autoscaling_config:
              min_replicas: 1
              max_replicas: 8
              target_ongoing_requests: 10
```

- 점진 업그레이드(KubeRay v1.7, Gateway API 필요)와 토큰 인증 대비는 updates/2026-10.md 를 봅니다.
