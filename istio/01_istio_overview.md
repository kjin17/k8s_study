# 01. Istio 개요 및 아키텍처

## 서비스 메시(Service Mesh)란?

마이크로서비스 아키텍처에서 서비스 간 통신을 담당하는 **인프라 레이어**입니다.
애플리케이션 코드 수정 없이 트래픽 제어, 보안, 모니터링을 처리합니다.

### 서비스 메시가 해결하는 문제
| 문제 | Istio 해결책 |
|------|------|
| 서비스 간 통신 암호화 | 자동 mTLS |
| 트래픽 제어 (카나리, A/B 테스트) | VirtualService |
| 서비스 간 의존성 파악 | Kiali 토폴로지 맵 |
| 분산 추적 | Jaeger/Zipkin |
| 장애 격리 (Circuit Breaker) | DestinationRule |
| 접근 제어 | AuthorizationPolicy |

---

## Istio 아키텍처

```
┌─────────────────────────────────────────────┐
│              Control Plane                   │
│  ┌─────────────────────────────────────┐    │
│  │            istiod                   │    │
│  │  - Pilot (트래픽 관리)              │    │
│  │  - Citadel (인증서 관리)            │    │
│  │  - Galley (설정 검증)               │    │
│  └─────────────────────────────────────┘    │
└─────────────────────────────────────────────┘
              │ xDS API (설정 배포)
              ▼
┌─────────────────────────────────────────────┐
│               Data Plane                     │
│  ┌────────────────┐  ┌────────────────┐     │
│  │  Pod A         │  │  Pod B         │     │
│  │ ┌────────────┐ │  │ ┌────────────┐ │     │
│  │ │ App        │ │  │ │ App        │ │     │
│  │ ├────────────┤ │  │ ├────────────┤ │     │
│  │ │Envoy Proxy │ │  │ │Envoy Proxy │ │     │
│  │ └────────────┘ │  │ └────────────┘ │     │
│  └────────────────┘  └────────────────┘     │
└─────────────────────────────────────────────┘
```

---

## 핵심 구성요소

### 1. istiod (Control Plane)
Istio 1.5부터 단일 바이너리로 통합됩니다.

> 2026-10-16 보충: Pilot·Citadel·Galley 는 지금은 별도 컴포넌트가 아니라 istiod 안의 기능 이름으로만 남아 있습니다. [추론]

- **Pilot**: Envoy 프록시에 트래픽 라우팅 규칙 배포 (xDS API)
- **Citadel**: 서비스 간 인증서(mTLS) 발급 및 관리
- **Galley**: Istio 설정 파일 검증 및 배포

### 2. Envoy Proxy (Data Plane)
각 Pod에 사이드카(Sidecar)로 자동 주입되는 고성능 프록시입니다.

**주요 기능:**
- 모든 인바운드/아웃바운드 트래픽 가로채기
- 로드 밸런싱, 재시도, 타임아웃
- TLS 터미네이션 및 mTLS
- 메트릭/로그/트레이스 수집

### 3. Istio CRD (Custom Resource Definitions)

| 리소스 | 역할 |
|--------|------|
| `VirtualService` | 트래픽 라우팅 규칙 |
| `DestinationRule` | 목적지 정책 (Circuit Breaker, mTLS) |
| `Gateway` | 외부 트래픽 진입점 |
| `ServiceEntry` | 외부 서비스 등록 |
| `PeerAuthentication` | mTLS 모드 설정 |
| `AuthorizationPolicy` | 접근 제어 정책 |

---

## Sidecar 주입 방식

```bash
# 네임스페이스 단위 자동 주입
kubectl label namespace default istio-injection=enabled

# 특정 Pod에 수동 주입
kubectl apply -f <(istioctl kube-inject -f deployment.yaml)

# 주입 여부 확인
kubectl get pod -l app=productpage -o jsonpath='{.items[0].spec.containers[*].name}'
# 출력: productpage istio-proxy
```

---

## Istio vs 기타 서비스 메시 비교

| 항목 | Istio | Linkerd | Consul Connect |
|------|-------|---------|----------------|
| 프록시 | Envoy | Linkerd2-proxy | Envoy |
| 복잡도 | 높음 | 낮음 | 중간 |
| 기능 | 풍부 | 경량 | 중간 |
| 성능 오버헤드 | 중간 | 낮음 | 중간 |
| 학습 곡선 | 가파름 | 완만 | 중간 |

---

## 데이터 플레인 두 가지: 사이드카 vs Ambient (2026-10-16 추가)

위 그림은 사이드카 모드입니다. Istio 1.24(2024-11)부터 **ambient 모드가 GA** 입니다 [근거: istio.io Announcing 1.24].

| 항목 | 사이드카 모드 | Ambient 모드 |
|------|------|------|
| L4 (mTLS·텔레메트리) | Pod 마다 Envoy | 노드마다 **ztunnel** (Rust) |
| L7 (라우팅·L7 정책) | 같은 Envoy | 필요한 곳에만 **waypoint** 프록시 (Envoy, Gateway API 로 배포) |
| 메시 편입 | `istio-injection=enabled` + Pod 재시작 | `istio.io/dataplane-mode=ambient` 라벨, 재시작 불필요 |
| 설치 프로필 | `default`/`demo` | `ambient` |

```bash
istioctl install --set profile=ambient -y
kubectl label namespace default istio.io/dataplane-mode=ambient
istioctl waypoint apply -n default --enroll-namespace   # L7 이 필요할 때만
```

1.31 에서는 waypoint 가중치 카나리(`istio.io/use-waypoint-canary` + `istio.io/use-waypoint-canary-weight`)와 agentgateway 를 waypoint 로 쓰는 `istio-agentgateway-waypoint` GatewayClass 가 추가됐습니다 [근거: Announcing Istio 1.31].

