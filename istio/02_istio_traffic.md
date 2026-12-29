# 02. Istio 트래픽 관리

## 핵심 리소스

### 1. VirtualService
서비스로 들어오는 트래픽의 라우팅 규칙을 정의합니다.

```yaml
# 기본 라우팅 예시
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts:
    - reviews
  http:
    - match:
        - headers:
            end-user:
              exact: jason       # jason 사용자는 v2로
      route:
        - destination:
            host: reviews
            subset: v2
    - route:                     # 나머지는 v1으로
        - destination:
            host: reviews
            subset: v1
```

```yaml
# 가중치 기반 트래픽 분할 (카나리 배포)
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts:
    - reviews
  http:
    - route:
        - destination:
            host: reviews
            subset: v1
          weight: 90
        - destination:
            host: reviews
            subset: v2
          weight: 10
```

```yaml
# 재시도 및 타임아웃 설정
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: ratings
spec:
  hosts:
    - ratings
  http:
    - route:
        - destination:
            host: ratings
            subset: v1
      timeout: 10s
      retries:
        attempts: 3
        perTryTimeout: 3s
        retryOn: 5xx,reset,connect-failure
```

---

### 2. DestinationRule
트래픽이 목적지에 도달한 후 적용할 정책을 정의합니다.

```yaml
# subset 정의 + 로드밸런싱
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: reviews
spec:
  host: reviews
  trafficPolicy:
    loadBalancer:
      simple: LEAST_REQUEST    # ROUND_ROBIN, RANDOM, LEAST_REQUEST, PASSTHROUGH
                               # ~~LEAST_CONN~~ → 폐기 예정 이름 (2026-12-30 확인, istio.io DestinationRule 문서)
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2
      trafficPolicy:
        loadBalancer:
          simple: ROUND_ROBIN
```

```yaml
# Circuit Breaker 설정
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: reviews-cb
spec:
  host: reviews
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 100
        http2MaxRequests: 1000
    outlierDetection:             # Circuit Breaker
      consecutiveGatewayErrors: 5
      interval: 10s
      baseEjectionTime: 30s
      maxEjectionPercent: 100
```

---

### 3. Gateway
클러스터 외부에서 들어오는 트래픽의 진입점(Ingress)을 관리합니다.

```yaml
# Ingress Gateway
apiVersion: networking.istio.io/v1alpha3
kind: Gateway
metadata:
  name: bookinfo-gateway
spec:
  selector:
    istio: ingressgateway
  servers:
    - port:
        number: 80
        name: http
        protocol: HTTP
      hosts:
        - "bookinfo.example.com"
    - port:
        number: 443
        name: https
        protocol: HTTPS
      tls:
        mode: SIMPLE
        credentialName: bookinfo-tls
      hosts:
        - "bookinfo.example.com"
---
# Gateway에 VirtualService 연결
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: bookinfo
spec:
  hosts:
    - "bookinfo.example.com"
  gateways:
    - bookinfo-gateway
  http:
    - match:
        - uri:
            prefix: /productpage
      route:
        - destination:
            host: productpage
            port:
              number: 9080
```

---

### 4. Fault Injection (장애 주입)

테스트 목적으로 의도적으로 지연 또는 오류를 주입합니다.

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: ratings
spec:
  hosts:
    - ratings
  http:
    - fault:
        delay:
          percentage:
            value: 50.0          # 50% 요청에 7초 지연
          fixedDelay: 7s
      route:
        - destination:
            host: ratings
            subset: v1
```

```yaml
# HTTP 에러 주입
    - fault:
        abort:
          percentage:
            value: 10.0          # 10% 요청에 500 에러 반환
          httpStatus: 500
```

---

## 트래픽 관리 패턴 요약

| 패턴 | 사용 리소스 | 설명 |
|------|------------|------|
| 카나리 배포 | VirtualService (weight) | 신버전에 소량 트래픽 먼저 |
| A/B 테스트 | VirtualService (header match) | 특정 사용자에게만 신버전 |
| 블루/그린 | VirtualService (100% 전환) | 순간 전환 |
| Circuit Breaker | DestinationRule (outlierDetection) | 장애 서비스 격리 |
| 재시도/타임아웃 | VirtualService | 일시적 장애 대응 |
| 장애 주입 | VirtualService (fault) | 카오스 엔지니어링 |
