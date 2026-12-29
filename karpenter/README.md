# Karpenter 교육 자료

> [k8s_study 목차로](../README.md)

> Kubernetes 클러스터의 노드를 자동으로 프로비저닝하는 오픈소스 **Karpenter**를 학습합니다.

---

## 📚 목차

| 파일 | 내용 |
|------|------|
| [`01_karpenter_overview.md`](01_karpenter_overview.md) | Karpenter 개요 및 아키텍처 |
| [`02_nodepool_nodeclass.md`](02_nodepool_nodeclass.md) | NodePool & NodeClass 설정 |
| [`03_scheduling.md`](03_scheduling.md) | 스케줄링 — Provisioning 전략 |
| [`04_disruption.md`](04_disruption.md) | Disruption — 노드 회수 및 최적화 |
| [`05_karpenter_vs_ca.md`](05_karpenter_vs_ca.md) | Karpenter vs Cluster Autoscaler 비교 |
| [`06_hands_on.md`](06_hands_on.md) | 실습 예제 (EKS + AWS) |
| [`updates/2026-10.md`](updates/2026-10.md) | 2026년 10월에 바뀐 점 |
| [`updates/2026-12.md`](updates/2026-12.md) | 2026년 12월에 바뀐 점 |

---

## 🎯 학습 목표

1. Karpenter가 Cluster Autoscaler와 어떻게 다른지 이해한다
2. NodePool과 NodeClass로 노드 프로비저닝 정책을 설정한다
3. Pod의 요구사항에 따라 최적 노드를 자동 선택하는 원리를 파악한다
4. Disruption 정책으로 비용 최적화를 구현한다

---

## Karpenter란?

AWS가 개발하고 CNCF에 기증한 **Kubernetes 노드 자동 프로비저너**입니다.
Pod가 스케줄될 수 없을 때 클라우드 프로바이더 API를 직접 호출하여
필요한 인스턴스를 즉시 생성합니다.

```
Pod (Pending)
    │ 스케줄 불가 감지
    ▼
Karpenter
    │ 클라우드 API 직접 호출
    ▼
새 노드 프로비저닝 (수십 초 내)
    │
    ▼
Pod 스케줄링 완료
```
