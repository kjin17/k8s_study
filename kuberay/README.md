# KubeRay 교육 자료

> [k8s_study 목차로](../README.md) · GPU 분산 학습·추론에 쓰는 법은 [`gpu/08-kuberay.md`](../gpu/08-kuberay.md)에 있습니다.

> Kubernetes에서 **Ray** 분산 컴퓨팅 프레임워크를 운영하기 위한
> **KubeRay** 오퍼레이터를 학습합니다.

---

## 📚 목차

| 파일 | 내용 |
|------|------|
| [`01_kuberay_overview.md`](01_kuberay_overview.md) | KubeRay & Ray 개요 및 아키텍처 |
| [`02_raycluster.md`](02_raycluster.md) | RayCluster — 클러스터 생성 및 관리 |
| [`03_rayjob.md`](03_rayjob.md) | RayJob — 배치 작업 실행 |
| [`04_rayservice.md`](04_rayservice.md) | RayService — 온라인 서빙 |
| [`05_autoscaling.md`](05_autoscaling.md) | 오토스케일링 및 자원 관리 |
| [`06_hands_on.md`](06_hands_on.md) | 실습 예제 |
| [`updates/2026-10.md`](updates/2026-10.md) | 2026년 10월에 바뀐 점 |
| [`updates/2026-12.md`](updates/2026-12.md) | 2026년 12월에 바뀐 점 |

---

## 🎯 학습 목표

1. Ray 분산 컴퓨팅 프레임워크의 핵심 개념을 이해한다
2. KubeRay Operator로 Kubernetes 위에서 Ray 클러스터를 운영한다
3. RayJob으로 ML 배치 학습 작업을 실행한다
4. RayService로 LLM/ML 모델을 온라인 서빙한다
5. GPU 자원 및 오토스케일링을 효율적으로 활용한다

---

## KubeRay + Ray 구조

```
Kubernetes
  └── KubeRay Operator
        ├── RayCluster  → Ray 분산 클러스터
        ├── RayJob      → 일회성 배치 작업
        └── RayService  → 온라인 서빙 (LLM/ML)
              └── Ray Serve
```
