# 04. Istio 관찰 가능성 (Observability)

## 3대 관찰 가능성 기둥

| 기둥 | 도구 | 설명 |
|------|------|------|
| 메트릭(Metrics) | Prometheus + Grafana | 서비스 성능 수치 |
| 분산 추적(Tracing) | Jaeger / Zipkin | 요청 흐름 추적 |
| 서비스 토폴로지 | Kiali | 서비스 간 의존성 시각화 |

---

## 1. Kiali — 서비스 메시 시각화

서비스 간 트래픽 흐름과 의존성을 실시간으로 시각화합니다.

```bash
# Kiali 설치
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.20/samples/addons/kiali.yaml

# 대시보드 접속
istioctl dashboard kiali
# → http://localhost:20001 자동 오픈
```

**주요 기능:**
- 서비스 토폴로지 그래프 (실시간 트래픽 흐름)
- VirtualService / DestinationRule 시각적 편집
- 헬스 체크 (오류율, 응답시간)
- mTLS 상태 표시

---

## 2. Prometheus + Grafana — 메트릭

Istio는 Envoy 프록시를 통해 자동으로 메트릭을 수집합니다.

```bash
# Prometheus 설치
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.20/samples/addons/prometheus.yaml

# Grafana 설치
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.20/samples/addons/grafana.yaml

# 대시보드 접속
istioctl dashboard grafana     # http://localhost:3000
istioctl dashboard prometheus  # http://localhost:9090
```

### 주요 Istio 메트릭

```promql
# 서비스별 초당 요청 수
sum(rate(istio_requests_total[5m])) by (destination_service_name)

# 오류율 (5xx)
sum(rate(istio_requests_total{response_code=~"5.*"}[5m])) by (destination_service_name)
/ sum(rate(istio_requests_total[5m])) by (destination_service_name)

# P99 응답 시간
histogram_quantile(0.99,
  sum(rate(istio_request_duration_milliseconds_bucket[5m]))
  by (destination_service_name, le)
)
```

### Istio 기본 제공 Grafana 대시보드

| 대시보드 | 설명 |
|---------|------|
| Istio Mesh Dashboard | 전체 메시 개요 |
| Istio Service Dashboard | 서비스별 메트릭 |
| Istio Workload Dashboard | 워크로드별 메트릭 |
| Istio Control Plane Dashboard | istiod 성능 |

---

## 3. Jaeger — 분산 추적(Distributed Tracing)

요청이 여러 서비스를 거치는 경로를 추적합니다.

```bash
# Jaeger 설치
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.20/samples/addons/jaeger.yaml

# 대시보드 접속
istioctl dashboard jaeger      # http://localhost:16686
```

**Trace 샘플링 설정:**

> ⚠️ 아래 YAML 과 4절의 액세스 로그 YAML 은 **그대로 `kubectl apply` 하지 않는다.** `mesh` 는 여러 줄짜리 문자열 하나라서, 적용하면 안에 있던 다른 설정이 모두 사라진다. 두 예시를 차례로 적용해도 앞의 것이 지워진다. 합치는 방법은 4절 끝에 있다. (2026-12-30 덧붙임)

```yaml
# 100% 샘플링 (개발용)
apiVersion: v1
kind: ConfigMap
metadata:
  name: istio
  namespace: istio-system
data:
  mesh: |
    defaultConfig:
      tracing:
        sampling: 100.0    # 0.0 ~ 100.0
```

**애플리케이션 헤더 전파 (필수):**
분산 추적이 동작하려면 앱에서 다음 헤더를 다음 서비스로 전달해야 합니다.
```
x-request-id
x-b3-traceid
x-b3-spanid
x-b3-parentspanid
x-b3-sampled
x-b3-flags
b3
```

---

## 4. 액세스 로그 활성화

```yaml
# 전체 메시 액세스 로그 활성화
apiVersion: v1
kind: ConfigMap
metadata:
  name: istio
  namespace: istio-system
data:
  mesh: |
    accessLogFile: /dev/stdout
    accessLogEncoding: JSON
```

**두 설정을 안전하게 켜는 방법** (2026-12-30 덧붙임)

```bash
# 방법 1: 설치할 때 쓴 옵션에 덧붙여 다시 설치 (나머지 mesh 설정이 유지된다)
# 설치 때 준 옵션을 빠뜨리면 그 설정은 기본값으로 돌아간다
istioctl install <설치할 때 쓴 옵션> \
  --set meshConfig.accessLogFile=/dev/stdout \
  --set meshConfig.accessLogEncoding=JSON \
  --set meshConfig.enableTracing=true \
  --set meshConfig.defaultConfig.tracing.sampling=100

# 샘플링(defaultConfig)은 프록시를 다시 띄워야 반영된다
kubectl rollout restart deployment -n <namespace>

# 방법 2: 액세스 로그만 켤 때 공식 문서가 권하는 Telemetry API
kubectl apply -f - <<EOF
apiVersion: telemetry.istio.io/v1
kind: Telemetry
metadata:
  name: mesh-default
  namespace: istio-system
spec:
  accessLogging:
    - providers:
        - name: envoy
EOF
```

출처: istio.io [Envoy Access Logs](https://istio.io/latest/docs/tasks/observability/logs/access-log/), [Configure tracing using MeshConfig and Pod annotations](https://istio.io/latest/docs/tasks/observability/distributed-tracing/mesh-and-proxy-config/) [근거]

```bash
# Envoy 액세스 로그 확인
kubectl logs <pod-name> -c istio-proxy | head -20
```

---

## 관찰 가능성 명령어

```bash
# 전체 애드온 상태 확인
kubectl get pods -n istio-system

# 프록시 설정 덤프
istioctl proxy-config all <pod-name>.<namespace>

# 라우팅 설정 확인
istioctl proxy-config routes <pod-name>

# 클러스터 설정 확인
istioctl proxy-config clusters <pod-name>

# 엔드포인트 확인
istioctl proxy-config endpoints <pod-name>

# 전체 메시 분석 (설정 오류 감지)
istioctl analyze
```
