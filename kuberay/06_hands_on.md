# 06. 실습 예제

## 실습 환경 준비

```bash
# KubeRay Operator 설치
helm repo add kuberay https://ray-project.github.io/kuberay-helm/
helm repo update

helm install kuberay-operator kuberay/kuberay-operator \
  --namespace ray-system \
  --create-namespace \
  --version 1.8.0   # ~~1.1.0~~ → 1.8.0 (2026-12-24 확인, github.com/kuberay-project/kuberay/releases v1.8.0, 2026-11-26)

kubectl get pods -n ray-system
kubectl get crd | grep ray
```

---

## 실습 1: 기본 RayCluster 생성 및 작업 제출

```bash
# RayCluster 생성
kubectl apply -f - <<'EOF'
apiVersion: ray.io/v1
kind: RayCluster
metadata:
  name: lab-cluster
spec:
  rayVersion: "2.61.0"   # ~~2.9.0~~ → 2.61.0 (2026-12-24 확인, ray-2.61.0, 2026-12-05)
  headGroupSpec:
    rayStartParams:
      dashboard-host: "0.0.0.0"
      num-cpus: "0"
    template:
      spec:
        containers:
          - name: ray-head
            image: rayproject/ray:2.61.0   # ~~2.9.0~~ → 2.61.0 (2026-12-24 확인)
            resources:
              requests:
                cpu: "1"
                memory: "2Gi"
            ports:
              - containerPort: 6379
              - containerPort: 8265
              - containerPort: 10001
  workerGroupSpecs:
    - groupName: workers
      replicas: 2
      minReplicas: 1
      maxReplicas: 5
      template:
        spec:
          containers:
            - name: ray-worker
              image: rayproject/ray:2.61.0   # ~~2.9.0~~ → 2.61.0 (2026-12-24 확인)
              resources:
                requests:
                  cpu: "1"
                  memory: "2Gi"
EOF

# 클러스터 상태 확인
kubectl get raycluster
kubectl get pods -l ray.io/cluster=lab-cluster

# Dashboard 접속
kubectl port-forward svc/lab-cluster-head-svc 8265:8265 &
# http://localhost:8265

# 헤드 노드에서 Ray 작업 실행
kubectl exec -it $(kubectl get pod -l ray.io/node-type=head -o name) -- python3 -c "
import ray
ray.init(address='auto')
print('클러스터 자원:', ray.cluster_resources())

@ray.remote
def square(x):
    return x * x

futures = [square.remote(i) for i in range(10)]
print('결과:', ray.get(futures))
"
```

---

## 실습 2: RayJob 배치 작업

```bash
# 작업 스크립트를 ConfigMap으로 생성
kubectl create configmap train-script --from-literal=train.py='
import ray
import time

ray.init(address="auto")

@ray.remote
def simulate_training(worker_id: int, epochs: int):
    results = []
    for epoch in range(epochs):
        time.sleep(0.1)  # 학습 시뮬레이션
        loss = 1.0 / (epoch + 1 + worker_id * 0.1)
        results.append(loss)
    return {"worker_id": worker_id, "final_loss": results[-1]}

print("분산 학습 시작...")
futures = [simulate_training.remote(i, 10) for i in range(4)]
results = ray.get(futures)
for r in results:
    # ~~f-string 안에서 r[\"worker_id\"]~~ → 변수로 먼저 꺼냄 (2026-12-24: 작은따옴표 안의 \" 는 그대로 전달돼 SyntaxError)
    wid, loss = r["worker_id"], r["final_loss"]
    print(f"Worker {wid}: 최종 손실 = {loss:.4f}")
print("학습 완료!")
'

# RayJob 생성
kubectl apply -f - <<'EOF'
apiVersion: ray.io/v1
kind: RayJob
metadata:
  name: training-job
spec:
  entrypoint: python /scripts/train.py
  shutdownAfterJobFinishes: true
  ttlSecondsAfterFinished: 60
  rayClusterSpec:
    rayVersion: "2.61.0"   # ~~2.9.0~~ → 2.61.0 (2026-12-24 확인, ray-2.61.0, 2026-12-05)
    headGroupSpec:
      rayStartParams:
        dashboard-host: "0.0.0.0"
        num-cpus: "0"
      template:
        spec:
          containers:
            - name: ray-head
              image: rayproject/ray:2.61.0   # ~~2.9.0~~ → 2.61.0 (2026-12-24 확인)
              resources:
                requests:
                  cpu: "1"
                  memory: "2Gi"
              volumeMounts:
                - name: scripts
                  mountPath: /scripts
          volumes:
            - name: scripts
              configMap:
                name: train-script
    workerGroupSpecs:
      - groupName: workers
        replicas: 4
        template:
          spec:
            containers:
              - name: ray-worker
                image: rayproject/ray:2.61.0   # ~~2.9.0~~ → 2.61.0 (2026-12-24 확인)
                resources:
                  requests:
                    cpu: "1"
                    memory: "2Gi"
                volumeMounts:
                  - name: scripts
                    mountPath: /scripts
            volumes:
              - name: scripts
                configMap:
                  name: train-script
EOF

# Job 상태 확인
kubectl get rayjob training-job --watch
# ~~kubectl logs -l ray.io/job-name=training-job~~ → 아래 (2026-12-24 확인: KubeRay 소스에 그 라벨이 없음)
kubectl logs -l job-name=training-job --tail=-1
```

---

## 실습 3: RayService 온라인 서빙

```bash
# 서빙 코드 ConfigMap 생성
kubectl create configmap serve-app --from-literal=serve_app.py='
from ray import serve
from fastapi import FastAPI

app = FastAPI()

@serve.deployment(num_replicas=2)
@serve.ingress(app)
class EchoService:
    @app.get("/echo")
    def echo(self, message: str = "Hello"):
        return {"message": message, "status": "ok"}

    @app.get("/health")
    def health(self):
        return {"status": "healthy"}

deployment = EchoService.bind()
'

# RayService 생성
kubectl apply -f - <<'EOF'
apiVersion: ray.io/v1
kind: RayService
metadata:
  name: echo-service
spec:
  serveConfigV2: |
    applications:
      - name: echo_app
        import_path: serve_app:deployment
        route_prefix: /
        deployments:
          - name: EchoService
            num_replicas: 2
            ray_actor_options:
              num_cpus: 0.5
  rayClusterConfig:
    rayVersion: "2.61.0"   # ~~2.9.0~~ → 2.61.0 (2026-12-24 확인, ray-2.61.0, 2026-12-05)
    headGroupSpec:
      rayStartParams:
        dashboard-host: "0.0.0.0"
        num-cpus: "0"
      template:
        spec:
          containers:
            - name: ray-head
              image: rayproject/ray:2.61.0   # ~~2.9.0~~ → 2.61.0 (2026-12-24 확인)
              resources:
                requests:
                  cpu: "1"
                  memory: "2Gi"
              volumeMounts:
                - name: app-code
                  mountPath: /home/ray/serve_app.py
                  subPath: serve_app.py
          volumes:
            - name: app-code
              configMap:
                name: serve-app
    workerGroupSpecs:
      - groupName: serve-workers
        replicas: 2
        minReplicas: 1
        maxReplicas: 4
        template:
          spec:
            containers:
              - name: ray-worker
                image: rayproject/ray:2.61.0   # ~~2.9.0~~ → 2.61.0 (2026-12-24 확인)
                resources:
                  requests:
                    cpu: "1"
                    memory: "2Gi"
                volumeMounts:
                  - name: app-code
                    mountPath: /home/ray/serve_app.py
                    subPath: serve_app.py
            volumes:
              - name: app-code
                configMap:
                  name: serve-app
EOF

# 서비스 상태 확인
kubectl get rayservice echo-service --watch

# 서비스 테스트
kubectl port-forward svc/echo-service-serve-svc 8000:8000 &
curl "http://localhost:8000/echo?message=KubeRay"
curl "http://localhost:8000/health"
```

---

## 실습 4: 토큰 인증 + 유휴 종료 (2026-12-24 추가)

KubeRay 1.8.0 이상, Ray 2.61.0 기준입니다. 실클러스터에서 돌려 본 것은 아니고, YAML 은 v1.8.0 CRD 스키마로 검증했습니다.

```bash
kubectl apply -f - <<'EOF'
apiVersion: ray.io/v1
kind: RayCluster
metadata:
  name: secure-lab
spec:
  rayVersion: "2.61.0"
  authOptions:
    mode: token                 # 안 적으면 KubeRay 1.8 이 RAY_AUTH_MODE=disabled 를 넣어 인증이 꺼집니다
  enableInTreeAutoscaling: true
  autoscalerOptions:
    version: v2                 # 유휴 종료는 autoscaler v2 필수
    idleTimeoutSeconds: 60      # 워커를 줄이는 기준
  idleTerminationOptions:
    timeoutSeconds: 600         # 드라이버가 10분간 없으면 클러스터 전체에 policy 적용
    policy: Suspend             # Suspend(기본, 헤드·워커 포드만 제거) / Delete(CR 삭제)
  headGroupSpec:
    rayStartParams:
      num-cpus: "0"
    template:
      spec:
        containers:
          - name: ray-head
            image: rayproject/ray:2.61.0
            resources:
              requests:
                cpu: "1"
                memory: "2Gi"
  workerGroupSpecs:
    - groupName: workers
      replicas: 0
      minReplicas: 0
      maxReplicas: 3
      rayStartParams: {}
      template:
        spec:
          containers:
            - name: ray-worker
              image: rayproject/ray:2.61.0
              resources:
                requests:
                  cpu: "1"
                  memory: "2Gi"
EOF

kubectl port-forward svc/secure-lab-head-svc 8265:8265 &

# 1) 토큰 없이 제출 → 인증 오류가 나야 정상
#    (~/.ray/auth_token 이 이미 있으면 CLI 가 그 토큰을 보내므로 오류 문구가 달라질 수 있음)
ray job submit --address http://localhost:8265 -- python -c "import ray; ray.init()"

# 2) 오퍼레이터가 만든 Secret(클러스터와 같은 이름)의 토큰으로 제출 → 성공
export RAY_AUTH_MODE=token
export RAY_AUTH_TOKEN=$(kubectl get secret secure-lab --template='{{.data.auth_token}}' | base64 -d)
ray job submit --address http://localhost:8265 -- python -c "import ray; ray.init(); print(ray.cluster_resources())"

# 3) 10분 뒤: 헤드까지 내려가고 spec.idleSuspend 가 true 로 바뀌는지 확인
kubectl get raycluster secure-lab -o jsonpath='{.spec.idleSuspend}{"\n"}'
kubectl get pods -l ray.io/cluster=secure-lab

# 정리
kubectl delete raycluster secure-lab
unset RAY_AUTH_MODE RAY_AUTH_TOKEN
```

- 출처: KubeRay v1.8.0 릴리스 노트·`raycluster_types.go`·`validation.go`, docs.ray.io/en/releases-2.61.0/kuberay/user-guides/auth.html [근거]
- 유휴 종료는 단독 RayCluster 전용입니다. RayJob·RayService 에 넣으면 검증에서 거절됩니다. [근거]

### 확인 문제
1. `idleTimeoutSeconds` 와 `idleTerminationOptions.timeoutSeconds` 의 차이는? → 앞은 유휴 워커 축소, 뒤는 드라이버가 없을 때 헤드를 포함한 클러스터 전체 종료.
2. 같은 YAML 에서 `authOptions` 를 빼면 Ray 2.61 의 기본값대로 인증이 켜질까? → 아니요. KubeRay 1.8 이 `RAY_AUTH_MODE=disabled` 를 넣습니다.

---

## 정리

```bash
kubectl delete rayservice echo-service
kubectl delete rayjob training-job
kubectl delete raycluster lab-cluster
kubectl delete configmap train-script serve-app
helm uninstall kuberay-operator -n ray-system
```
