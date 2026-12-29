# Istio 교육 자료

> [k8s_study 목차로](../README.md) · Helm 설치와 Gateway API 는 [`istio-gateway-api.md`](../istio-gateway-api.md), VKS 애드온으로 쓰는 법은 [`vks-addons/`](../vks-addons/CURRICULUM.md)에 있습니다.

> Kubernetes 환경에서 마이크로서비스의 트래픽 관리, 보안, 관찰 가능성을 제공하는 **서비스 메시(Service Mesh)** 플랫폼, Istio를 학습합니다.

---

## 📚 목차

| 파일 | 내용 |
|------|------|
| [`01_istio_overview.md`](01_istio_overview.md) | Istio 개요, 아키텍처, 핵심 구성요소 |
| [`02_istio_traffic.md`](02_istio_traffic.md) | 트래픽 관리 (VirtualService, DestinationRule, Gateway) |
| [`03_istio_security.md`](03_istio_security.md) | 보안 (mTLS, AuthorizationPolicy, PeerAuthentication) |
| [`04_istio_observability.md`](04_istio_observability.md) | 관찰 가능성 (Kiali, Jaeger, Prometheus, Grafana) |
| [`05_istio_install.md`](05_istio_install.md) | 설치 가이드 (istioctl, Kind 클러스터) |
| [`06_istio_hands_on.md`](06_istio_hands_on.md) | 실습 예제 (Bookinfo 앱, 카나리 배포, mTLS) |
| [`updates/2026-10.md`](updates/2026-10.md) | 2026년 10월에 바뀐 점 |
| [`updates/2026-11.md`](updates/2026-11.md) | 2026년 11월에 바뀐 점 |

---

## 🎯 학습 목표

1. 서비스 메시의 개념과 Istio가 해결하는 문제를 이해한다
2. Istio의 데이터 플레인(Envoy Proxy)과 컨트롤 플레인 구조를 파악한다
3. VirtualService/DestinationRule로 트래픽을 세밀하게 제어한다
4. mTLS로 서비스 간 통신을 자동 암호화한다
5. Kiali/Jaeger로 서비스 간 의존성과 분산 추적을 시각화한다

---

## 📋 사전 지식

- Kubernetes 기본 개념 (Pod, Service, Deployment)
- kubectl 기본 사용법
- 컨테이너/마이크로서비스 기본 이해

---

## 🔗 참고 링크

- 공식 문서: https://istio.io/latest/docs/
- GitHub: https://github.com/istio/istio
- 릴리즈: https://github.com/istio/istio/releases
