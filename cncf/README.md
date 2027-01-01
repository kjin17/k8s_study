# CNCF 오픈소스 하나씩 소개

CNCF(Cloud Native Computing Foundation)에 있는 오픈소스를 한 번에 하나씩, 처음 듣는 사람도 5분이면 읽을 한 장으로 소개한다.

> 시작: 2026-12-29. 진행: **78개 중 2개**.
> 목록 기준: [CNCF landscape](https://landscape.cncf.io/)의 원본 [`landscape.yml`](https://raw.githubusercontent.com/cncf/landscape/master/landscape.yml), 2026-12-29 확인.
> Graduated 41개와 Incubating 38개, 합쳐 79개다. 이 리포 전체가 다루는 Kubernetes를 빼면 78개다. Sandbox와 Archived는 넣지 않았다.

## 읽는 법

- **단계**: Graduated는 졸업, Incubating은 그 앞 단계다. CNCF가 성숙도를 나눈 것이지 품질 순위가 아니다.
- **분량**: 「짧게」는 이 리포에 이미 자세한 문서가 있어 반 쪽 소개와 링크로 끝낼 것이다.
- **한 줄 설명**은 각 프로젝트의 공식 소개를 줄여 옮긴 것이다. 자세한 근거는 각 문서에 단다.
- 각 문서의 주장에는 **[근거]**(출처에 있는 것)와 **[추론]**(직접 내린 결론)을 붙인다. 직접 돌리지 않은 명령에는 「돌려 보지 않음」이라고 적는다.
- 표의 순서는 소개할 순서이지 추천 순위가 아니다.

## 1. AI와 GPU에 닿는 것

| # | 프로젝트 | 단계 | 한 줄 설명 | 분량 | 소개 | 이 리포의 관련 자료 |
|---|---|---|---|---|---|---|
| 1 | [KServe](https://kserve.github.io/website/) | Incubating | AI 모델을 Kubernetes에서 API로 서비스 | 보통 | [2026-12-29](kserve.md) | - |
| 2 | [HAMi](https://project-hami.io/) | Incubating | GPU 한 장을 여러 Pod가 나눠 쓰게 함 | 보통 | [2026-12-30](hami.md) | [GPU 나눠 쓰기](../gpu/04-gpu-sharing.md) |
| 3 | [KEDA](https://keda.sh/) | Graduated | 큐 길이 같은 이벤트로 Pod 수를 조절 | 보통 | 예정 | - |
| 4 | [Fluid](https://fluid-cloudnative.github.io/) | Incubating | AI·빅데이터 작업용 데이터 캐시와 가속 | 보통 | 예정 | - |
| 5 | [Kubeflow](https://kubeflow.org) | Graduated | AI 플랫폼 도구 모음 | 짧게 | 예정 | [Kubeflow Trainer](../gpu/07-kubeflow-trainer.md) |
| 6 | [Volcano](https://volcano.sh/) | Incubating | 배치·AI 작업용 스케줄러 | 짧게 | 예정 | [갱 스케줄링과 큐](../gpu/09-gang-scheduling-queues.md) |
| 7 | [Knative](https://knative.dev) | Graduated | 요청이 없으면 0까지 줄어드는 앱 실행 | 보통 | 예정 | - |
| 8 | [Dragonfly](https://d7y.io/) | Graduated | 이미지와 파일을 P2P로 빠르게 배포 | 보통 | 예정 | - |

## 2. 운영에서 자주 만나는 것

| # | 프로젝트 | 단계 | 한 줄 설명 | 분량 | 소개 | 이 리포의 관련 자료 |
|---|---|---|---|---|---|---|
| 9 | [OpenTelemetry](https://opentelemetry.io/) | Graduated | 메트릭·로그·추적 수집 표준 | 짧게 | 예정 | [Operator](../vks-addons/26-opentelemetry-operator.md), [eBPF 계측](../vks-addons/27-opentelemetry-ebpf-instrumentation.md) |
| 10 | [OpenCost](https://www.opencost.io/) | Incubating | Kubernetes 비용 측정 | 보통 | 예정 | - |
| 11 | [Prometheus](https://prometheus.io/) | Graduated | 메트릭 수집과 저장 | 짧게 | 예정 | [VKS 애드온](../vks-addons/05-prometheus.md), [모니터링](../k8s-logging-monitoring/) |
| 12 | [Thanos](https://thanos.io/) | Incubating | Prometheus 장기 보관과 고가용성 | 보통 | 예정 | [Prometheus](../vks-addons/05-prometheus.md) |
| 13 | [Cortex](https://cortexmetrics.io/) | Incubating | 여러 팀이 함께 쓰는 Prometheus 장기 저장소 | 보통 | 예정 | - |
| 14 | [Jaeger](https://www.jaegertracing.io/) | Graduated | 분산 추적 | 보통 | 예정 | [Istio 관찰](../istio/04_istio_observability.md) |
| 15 | [Fluentd](https://www.fluentd.org/) | Graduated | 로그 수집과 전달 | 보통 | 예정 | [Fluent Bit](../vks-addons/06-fluent-bit.md) |
| 16 | [Kyverno](https://kyverno.io/) | Graduated | 정책을 코드로 검사하고 강제 | 보통 | 예정 | [설치 스크립트](../k8s-addon.sh) |
| 17 | [Open Policy Agent (OPA)](https://www.openpolicyagent.org/) | Graduated | 범용 정책 엔진 | 보통 | 예정 | [Gatekeeper](../vks-addons/12-gatekeeper.md) |
| 18 | [Falco](https://falco.org/) | Graduated | 실행 중 이상 행위 탐지 | 보통 | 예정 | - |
| 19 | [Kubescape](https://kubescape.io/) | Incubating | 보안 설정 점검 | 보통 | 예정 | - |
| 20 | [Crossplane](https://crossplane.io/) | Graduated | 클라우드 자원을 Kubernetes API로 관리 | 보통 | 예정 | - |
| 21 | [Backstage](https://backstage.io/) | Incubating | 개발자 포털 틀 | 보통 | 예정 | - |
| 22 | [Rook](https://rook.io/) | Graduated | Kubernetes용 스토리지 운영(Ceph) | 보통 | 예정 | [CSI 비교](../csi-comparison/04_other_csi.md) |
| 23 | [Longhorn](https://longhorn.io/) | Incubating | Kubernetes용 분산 블록 스토리지 | 보통 | 예정 | [CSI 비교](../csi-comparison/04_other_csi.md) |
| 24 | [cert-manager](https://cert-manager.io/) | Graduated | TLS 인증서 자동 발급과 갱신 | 짧게 | 예정 | [VKS 애드온](../vks-addons/01-cert-manager.md) |
| 25 | [Harbor](https://goharbor.io/) | Graduated | 컨테이너 이미지 레지스트리 | 짧게 | 예정 | [Harbor 교육](../harbor-registry.md), [VKS 애드온](../vks-addons/10-harbor.md) |
| 26 | [Helm](https://helm.sh/) | Graduated | Kubernetes 패키지 관리자 | 짧게 | 예정 | [Helm 교육](../helm.md) |
| 27 | [Argo](https://argoproj.github.io/) | Graduated | GitOps 배포와 워크플로 | 짧게 | 예정 | [CI/CD 교육](../k8s-cicd.md) |
| 28 | [Flux](https://fluxcd.io/) | Graduated | GitOps 배포 | 짧게 | 예정 | [CI/CD 교육](../k8s-cicd.md) |
| 29 | [Tekton](https://tekton.dev) | Incubating | Kubernetes에서 도는 CI/CD 파이프라인 | 짧게 | 예정 | [Tekton Operator](../vks-addons/25-tekton-operator.md) |
| 30 | [Istio](https://istio.io/) | Graduated | 서비스 메시 | 짧게 | 예정 | [Istio 교육](../istio/) |
| 31 | [Linkerd](https://linkerd.io/) | Graduated | 가벼운 서비스 메시 | 보통 | 예정 | - |
| 32 | [Envoy](https://www.envoyproxy.io) | Graduated | L4·L7 프록시 | 보통 | 예정 | [Contour](../vks-addons/02-contour.md) |
| 33 | [Contour](https://projectcontour.io) | Incubating | Envoy 기반 Ingress 컨트롤러 | 짧게 | 예정 | [VKS 애드온](../vks-addons/02-contour.md) |
| 34 | [Cilium](https://cilium.io/) | Graduated | eBPF 기반 네트워킹·보안·관측 | 짧게 | 예정 | [CNI 비교](../cni-comparison/04_cilium.md), [VKS 애드온](../vks-addons/16-cilium.md) |
| 35 | [Container Network Interface (CNI)](https://www.cni.dev/) | Incubating | 컨테이너 네트워크 플러그인 규격 | 짧게 | 예정 | [CNI 비교](../cni-comparison/) |
| 36 | [containerd](https://containerd.io/) | Graduated | 컨테이너 런타임 | 짧게 | 예정 | [containerd 심화](../containerd/) |
| 37 | [CoreDNS](https://coredns.io/) | Graduated | 클러스터 DNS 서버 | 짧게 | 예정 | [네트워킹](../k8s-networking.md), [DNS 장애 대응](../k8s-dns-troubleshooting.md) |
| 38 | [etcd](https://etcd.io/) | Graduated | 클러스터 상태를 담는 키·값 저장소 | 짧게 | 예정 | [Control Plane](../k8s-master-components.md) |
| 39 | [Keycloak](https://www.keycloak.org/) | Incubating | 로그인과 계정 관리(SSO) | 보통 | 예정 | - |

## 3. 나머지

| # | 프로젝트 | 단계 | 한 줄 설명 | 분량 | 소개 | 이 리포의 관련 자료 |
|---|---|---|---|---|---|---|
| 40 | [CRI-O](https://cri-o.io/) | Graduated | Kubernetes용 컨테이너 런타임 | 보통 | 예정 | [런타임 비교](../containerd/05_containerd_vs_others.md) |
| 41 | [KubeVirt](https://kubevirt.io/) | Graduated | Kubernetes에서 가상 머신 실행 | 보통 | 예정 | - |
| 42 | [Confidential Containers](https://confidentialcontainers.org/) | Incubating | 암호화된 메모리에서 컨테이너 실행 | 보통 | 예정 | - |
| 43 | [Karmada](https://karmada.io/) | Graduated | 여러 클러스터에 앱을 나눠 배포 | 보통 | 예정 | - |
| 44 | [Open Cluster Management](https://open-cluster-management.io/) | Incubating | 여러 클러스터 관리 | 보통 | 예정 | - |
| 45 | [k8gb](https://www.k8gb.io) | Incubating | 여러 클러스터 사이 DNS 기반 부하 분산 | 보통 | 예정 | - |
| 46 | [metal3-io](https://metal3.io/) | Incubating | 물리 서버를 Kubernetes로 준비 | 보통 | 예정 | - |
| 47 | [Flatcar Container Linux](https://www.flatcar.org/) | Incubating | 컨테이너 전용 리눅스 배포판 | 보통 | 예정 | - |
| 48 | [Lima](https://lima-vm.io/) | Incubating | 노트북에서 리눅스 VM과 컨테이너 실행 | 보통 | 예정 | - |
| 49 | [KubeEdge](https://kubeedge.io/en/) | Graduated | 엣지 장비까지 Kubernetes 확장 | 보통 | 예정 | - |
| 50 | [OpenYurt](https://openyurt.io/) | Incubating | 기존 클러스터를 엣지로 확장 | 보통 | 예정 | - |
| 51 | [SPIFFE](https://spiffe.io/) | Graduated | 워크로드 신원 규격 | 보통 | 예정 | - |
| 52 | [SPIRE](https://spiffe.io/spire/) | Graduated | SPIFFE 구현체 | 보통 | 예정 | - |
| 53 | [OpenFGA](https://openfga.dev) | Incubating | 세밀한 권한 관리 엔진 | 보통 | 예정 | - |
| 54 | [Cloud Custodian](https://cloudcustodian.io/) | Incubating | 클라우드 자원 규칙 점검과 조치 | 보통 | 예정 | - |
| 55 | [Notary Project](https://notaryproject.dev/) | Incubating | 이미지 서명과 검증 | 보통 | 예정 | - |
| 56 | [in-toto](https://in-toto.io) | Graduated | 소프트웨어 공급망 단계별 증명 | 보통 | 예정 | - |
| 57 | [The Update Framework (TUF)](https://theupdateframework.github.io/) | Graduated | 안전한 업데이트 배포 규격 | 보통 | 예정 | - |
| 58 | [Chaos Mesh](https://chaos-mesh.org/) | Incubating | Kubernetes 장애 주입 시험 | 보통 | 예정 | - |
| 59 | [Litmus](https://litmuschaos.io/) | Incubating | 장애 주입 시험과 시나리오 허브 | 보통 | 예정 | - |
| 60 | [CloudNativePG](https://www.cloudnative-pg.io/) | Incubating | PostgreSQL 오퍼레이터 | 보통 | 예정 | - |
| 61 | [Vitess](https://vitess.io/) | Graduated | MySQL 수평 확장 | 보통 | 예정 | - |
| 62 | [TiKV](https://tikv.org) | Graduated | 분산 트랜잭션 키·값 데이터베이스 | 보통 | 예정 | - |
| 63 | [CubeFS](https://github.com/cubeFS/cubefs) | Graduated | 분산 파일·오브젝트 스토리지 | 보통 | 예정 | - |
| 64 | [Strimzi](https://strimzi.io/) | Incubating | Kubernetes에서 Apache Kafka 운영 | 보통 | 예정 | - |
| 65 | [NATS](https://nats.io/) | Graduated | 가벼운 메시징 시스템 | 보통 | 예정 | - |
| 66 | [CloudEvents](https://cloudevents.io/) | Graduated | 이벤트 데이터 형식 규격 | 보통 | 예정 | - |
| 67 | [gRPC](https://grpc.io) | Incubating | 원격 프로시저 호출 틀 | 보통 | 예정 | - |
| 68 | [Dapr](https://dapr.io) | Graduated | 마이크로서비스용 공통 API 런타임 | 보통 | 예정 | - |
| 69 | [Emissary-Ingress](https://emissary-ingress.dev/) | Incubating | Envoy 기반 API 게이트웨이 | 보통 | 예정 | - |
| 70 | [OpenFeature](https://openfeature.dev/) | Incubating | 기능 플래그 표준 API | 보통 | 예정 | - |
| 71 | [Buildpacks](https://buildpacks.io/) | Graduated | Dockerfile 없이 소스에서 이미지 빌드 | 보통 | 예정 | - |
| 72 | [Artifact Hub](https://artifacthub.io) | Incubating | Helm 차트 등 패키지 검색 | 보통 | 예정 | - |
| 73 | [Operator Framework](https://operatorframework.io/) | Incubating | 오퍼레이터 개발 도구 | 보통 | 예정 | - |
| 74 | [OpenKruise](https://openkruise.io/) | Incubating | 확장된 워크로드 컨트롤러 모음 | 보통 | 예정 | - |
| 75 | [KubeVela](https://kubevela.io) | Incubating | 앱 배포 플랫폼 | 보통 | 예정 | - |
| 76 | [Meshery](https://meshery.io) | Incubating | 클라우드 네이티브 인프라 관리 화면 | 보통 | 예정 | - |
| 77 | [Microcks](https://microcks.io) | Incubating | API 모의 응답과 시험 | 보통 | 예정 | - |
| 78 | [wasmCloud](https://wasmcloud.com) | Incubating | WebAssembly 앱 실행 플랫폼 | 보통 | 예정 | - |

## 진행 기록

- 2026-12-29: 목록을 만들고 첫 번째로 [KServe](kserve.md)를 소개했다.
- 2026-12-30: [HAMi](hami.md)를 소개했다. KServe 문서의 근거 번호 하나를 보탰다.
