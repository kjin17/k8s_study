# 28. GPU Operator

> 커리큘럼: [CURRICULUM.md](CURRICULUM.md) · 앞 절: [27. OpenTelemetry eBPF Instrumentation](27-opentelemetry-ebpf-instrumentation.md) · 다음 절: [29. Agentgateway](29-agentgateway.md) · 작성 2026-12-01
> 등급: **[근거]** 출처에 그대로 있는 것, **[추론]** 여러 출처를 엮어 직접 내린 결론.
> 기준 판: VKS Add-ons `3.8.0+20261118` (9.1 VKS Add-ons Release Notes, 2026-12-01 다시 확인, 페이지 표기 Last Updated November 25, 2026, 이 날 기준 가장 높은 판). 판 호환은 이 문서에서 정리하지 않는다. [공식 호환 매트릭스](https://interopmatrix.broadcom.com/)와 릴리스 노트를 직접 볼 것.

GPU Operator 는 GPU 노드에 드라이버·Container Toolkit·device plugin·DCGM Exporter 같은 NVIDIA 구성 요소를 깔고 관리하는 오퍼레이터다. 업스트림 오퍼레이터 자체(구성 요소, 대기 사슬, ClusterPolicy, 업그레이드)는 GPU 과정 [`../gpu/02-gpu-operator.md`](../gpu/02-gpu-operator.md)가 다룬다. 이 절은 **VKS 애드온으로 들어갈 때 달라지는 것만** 본다. 설치 틀은 24~26절과 같은 Helm add-on(Supervisor `AddonInstall` → 클러스터의 helm-controller `HelmRelease`)이다.

이 절에서 먼저 잡을 것은 일곱 가지다.

1. **판이 업스트림의 「deprecated」 메이저다.** 애드온은 `26.3.3` 이고, NVIDIA 는 2026-12-01 기준 26.7.x 를 Supported, 26.3.x 를 Deprecated 로 적는다(1절).
2. **드라이버는 노드에서 컴파일된다.** 그래서 Ubuntu 22.04·24.04 워커만 되고, 설치에 최대 20분, 노드가 `nvcr.io` 와 Ubuntu 패키지 저장소에 닿아야 한다(2.1).
3. **이미지가 두 갈래다.** 오퍼레이터·NFD·DRA 드라이버는 VKS 레지스트리에서, 드라이버·toolkit·device plugin·DCGM 등은 `nvcr.io/nvidia` 에서 온다. 에어갭은 뒤쪽만 `third-party-registry-config` ConfigMap 으로 돌린다(2.3).
4. **스케줄링 모드는 둘 중 하나만.** device plugin(`nvidia.com/gpu`)과 DRA(`ResourceClaim`)를 둘 다 켜도 스키마도 helm 도 막지 않는다(2.4).
5. **네임스페이스는 privileged PSA 로 만들어진다.** 애드온이 직접 라벨을 붙이고, 그 네임스페이스에 다른 워크로드를 두지 말라고 문서가 적는다(2.5).
6. **values 오타는 AddonConfig 단계에서 막힌다.** 차트 자체엔 스키마가 없어 helm 은 통과하지만, AddonConfigDefinition 스키마는 모르는 키를 거부한다(2.6).
7. **애드온을 지워도 CRD 는 남는다.** `operator.cleanupCRD` 기본이 `false` 다(2.7).

[근거] 이 절의 렌더링 결과는 공개 레지스트리 `…/3.8.0-20261118/vks-addons-helm/gpu-operator` 의 차트 `26.3.3+vmware.1-vks.1` 과 그 `Chart.yaml` 어노테이션(AddonConfigDefinition), NVIDIA 공개 차트 저장소의 `gpu-operator` `v26.3.3` 을 익명으로 받아 helm v4.3.2 로 렌더링·비교한 것이다(3절). 클러스터 실측은 하지 않았다.

---

## 1. 무엇을 하는가

```mermaid
flowchart TB
  subgraph SUP["Supervisor (vSphere Namespace)"]
    AI["AddonInstall gpu-operator-<클러스터>"]
    AC["AddonConfig <클러스터>-gpu-operator\n(모드·vGPU 값)"]
    TPR["third-party-registry-config\n(vmware-system-vks-public, 선택)"]
  end
  subgraph WC["워크로드 클러스터"]
    HR["HelmRelease\nvmware-system-helm"]
    subgraph NS["vmware-vks-gpu-operator (PSA privileged)"]
      OP["gpu-operator Deployment"]
      NFD["NFD master·gc·worker"]
      CP["ClusterPolicy cluster-policy"]
      OPD["operand DaemonSet\n(driver·toolkit·device plugin 또는 DRA plugin·\nGFD·DCGM exporter·validator·MIG manager)"]
    end
    APP["GPU 워크로드\nnvidia.com/gpu 또는 ResourceClaim"]
  end
  VKSREG["VKS 레지스트리\n오퍼레이터·NFD·DRA 이미지"]
  NV["nvcr.io/nvidia\n(또는 사설 미러)"]
  AI --> HR
  AC --> HR
  TPR -.->|"global.nvidiaRegistry"| HR
  HR --> OP & NFD
  OP --> CP --> OPD
  VKSREG -.-> OP & NFD
  NV -.-> OPD
  OPD --> APP
```

- [근거] 릴리스 노트는 이 애드온을 「Helm add-on」으로 소개하고 기능을 세 가지로 적는다. 드라이버·Container Toolkit·device plugin 배포와 관리, GPU 노드 찾기·라벨, DCGM Exporter 모니터링. 오퍼레이터와 NFD 는 Go 의 FIPS 140 모드로 암호 연산을 한다고도 적는다. (9.1 VKS Add-ons Release Notes, 3.8.0+20261118 What's New)
- [근거] 설치 소개 문서는 애드온이 `gpu-operator` 하나로 오퍼레이터와 operand 를 깔고, **NVIDIA DRA 드라이버를 서브차트로 함께 넣어** 설치 하나로 두 스케줄링 모드를 다 덮는다고 적는다. 애드온은 `cluster-policy` 라는 `ClusterPolicy` 를 만든다. (Install GPU Operator)
- [근거] 업스트림 차트 `v26.3.3` 의 의존성은 NFD 하나뿐이고, VKS 차트에는 `dra-driver-nvidia-gpu` 0.5.1 이 `draDriver` 별칭으로 더해져 있다(기본 `enabled: false`). (두 `Chart.yaml` 비교)
- [추론] 업스트림에서 DRA 를 쓰려면 DRA 드라이버 차트를 따로 깔아야 하는데([`../gpu/05-dra.md`](../gpu/05-dra.md)), VKS 는 그 둘을 한 애드온의 값 전환으로 묶었다.

### 판과 지원 등급 (3.8.0+20261118 기준)

| 항목 | 값 | 근거 |
|---|---|---|
| 애드온 판 | `26.3.3+vmware.1-vks.1` (한 판, 이 판에서 처음 들어옴) | 릴리스 노트 What's New 🆕 |
| 차트 `appVersion` | `26.3.3+vmware.1` | 차트 `Chart.yaml` |
| 지원 등급 | Ecosystem | 릴리스 노트 지원 표 |
| VKr 지원 | 1.37·1.36·1.35 만 Yes (1.34·1.33 칸 비어 있음) | 릴리스 노트 지원 표 |
| 요구 VKS | 3.8.1 이상, VKr 1.35 이상 | 설치 문서 Before you begin |
| 워커 OS | Ubuntu 22.04·24.04 만 | 설치 소개 문서 Deployment considerations |
| 업스트림 판 상태 | 26.3.x = Deprecated (26.7.x 가 Supported, 최신 v26.7.3 2026-11-17) | NVIDIA Platform Support, GitHub Releases (2026-12-01 확인) |

[근거] NVIDIA 수명 규칙은 「새 메이저가 나오면 바로 앞 메이저는 deprecated 로 치명 버그·CVE 패치만 받고, 그보다 오래된 것은 지원 종료」, 「업그레이드는 같은 메이저 안이나 바로 다음 메이저로만 지원」이다. (Platform Support, 2026-12-01 확인)
[추론] 그래서 다음 NVIDIA 메이저가 나오면 26.3.x 는 업스트림 지원 종료로 내려간다. VKS 애드온이 26.7 로 올라올 때도 26.3 → 26.7 은 바로 다음 메이저라 지원 경로 안이지만, 업스트림의 다음 메이저까지 VKS 가 머물면 한 번에 두 메이저를 건너야 한다. 판 선택은 릴리스 노트와 호환 매트릭스로 본다.

### 차트가 고정한 operand 판

[근거] 기본 values 로 렌더링한 `ClusterPolicy` 의 판은 아래와 같다. (3절 렌더링)

| operand | 이미지 | 판 |
|---|---|---|
| GPU 드라이버 | `nvcr.io/nvidia/driver` | `580.126.20` (OS 꼬리표 없는 태그) |
| Container Toolkit | `nvcr.io/nvidia/k8s/container-toolkit` | `v1.19.1` |
| device plugin | `nvcr.io/nvidia/k8s-device-plugin` | `v0.19.3` |
| DCGM Exporter | `nvcr.io/nvidia/k8s/dcgm-exporter` | `4.5.3-4.8.2-distroless` |
| validator | `nvcr.io/nvidia/gpu-operator` | `v26.3.3` (VKS 값에서 명시 고정) |
| 오퍼레이터 | VKS 레지스트리 `containers/nvidia-gpu-operator/gpu-operator` | `v26.3.3_vmware.1`, 다이제스트 고정 |
| NFD | VKS 레지스트리 `containers/nvidia-gpu-operator/node-feature-discovery` | `v0.18.3_vmware.1`, 다이제스트 고정 |
| DRA 드라이버 | VKS 레지스트리 `containers/nvidia-gpu-operator/dra-driver-nvidia-gpu` | `v0.5.1_vmware.1`, 다이제스트 고정 |

[근거] 드라이버 태그엔 OS 꼬리표가 없고, `nvcr.io` 에는 그런 맨 태그가 없다. 에어갭 문서는 `vcf mirror pull` 이 이를 `580.126.20-ubuntu22.04`·`-ubuntu24.04` 로 펼쳐 받는다고 적는다. (Install the GPU Operator add-on in an air-gapped environment)

---

## 2. VKS 에서 어떻게 들어가는가

### 2.1 선행 조건과 드라이버 컴파일

[근거] 선행 조건은 VKS 3.8.1 이상·VKr 1.35 이상, Ubuntu 22.04 또는 24.04 GPU 워커가 있는 클러스터, GPU 를 PCI passthrough 나 vGPU 로 붙이는 VM 클래스, DRA 모드면 `resource.k8s.io/v1` 을 서비스하는 클러스터, 워커에서 `nvcr.io` 와 Ubuntu 패키지 저장소로 가는 네트워크(또는 에어갭 준비)다. (Install GPU Operator add-on using kubectl)

[근거] 드라이버 컨테이너가 각 GPU 노드에서 커널 모듈을 컴파일하므로 Ubuntu 22.04·24.04 워커 이미지만 지원하고, 설치가 최대 20분 걸릴 수 있다. 한 클러스터의 GPU 노드는 드라이버 판 하나만 쓴다. 드라이버 판이 다른 GPU 노드 풀을 한 클러스터에 섞는 것은 지원하지 않는다. (Install GPU Operator, Install ... using kubectl)

[근거] `driver.nvidiaDriverCRD.nodeSelector` 기본값은 `feature.node.kubernetes.io/system-os_release.ID: ubuntu` 이고, 업스트림 기본은 빈 `{}` 다. (values diff)
[추론] Photon 같은 다른 OS 의 GPU 워커가 섞이면 NVIDIADriver 경로에서는 드라이버 Pod 가 아예 안 뜨고, 그 노드의 나머지 operand 는 드라이버 준비를 기다리며 멈춘다(대기 사슬은 [`../gpu/02-gpu-operator.md`](../gpu/02-gpu-operator.md) 1.4).

[근거] Add-on Reference 는 `driver.usePrecompiled` 를 「노드에서 컴파일하지 않고 커널에 맞춘 사전 컴파일 패키지를 쓴다. 애드온 릴리스와 Kubernetes 릴리스가 일대일이어야 한다」고 적고, `driver.repoConfig.configMapName` 으로 사내 APT 미러를 가리킬 수 있다고 적는다. (GPU Operator add-on reference)

### 2.2 설치 틀: 24~26절과 같다

[근거] 설치는 VCF CLI(`vcf addon install create gpu-operator …`) 또는 kubectl(Supervisor 에 `AddonConfig` 와 `AddonInstall`) 두 길이다. `AddonConfig` 이름은 `<cluster-name>-gpu-operator` 이고, 생성된 `HelmRelease` 는 고치지 말고 Supervisor 쪽 값으로 관리하라고 적는다. (VCF CLI·kubectl 설치 문서)

[근거] `helmOptions.targetNamespace` 기본값은 `vmware-vks-gpu-operator` 다. 운영 중에 바꾸면 옛 네임스페이스에 고아 자원이 남을 수 있다고 적는다. (AddonConfigDefinition 스키마, Add-on Reference)

[근거] VCF CLI 의 `vcf addon install update` 는 `--values-config-file`·`--addon-release-name`·`--version` 중 하나만 한 번에 받는다. 판 올리기와 설정 바꾸기는 따로 친다. (Install ... using VCF CLI)

저장소·Add-on Management 자체는 [00절](00-repository-and-install-paths.md), helm-controller 는 [13절](13-helm-controller.md)을 본다. Carvel 기반 레거시 경로(PackageInstall)는 이 애드온에 없다. [근거] 설치 문서가 VCF CLI·kubectl 두 길만 든다.

### 2.3 이미지 두 갈래와 에어갭

[근거] VKS 차트 values 의 주석과 에어갭 문서가 같은 경계를 적는다.

| 이미지 | 어디서 오나 | 무엇으로 돌리나 |
|---|---|---|
| 오퍼레이터, NFD, DRA 드라이버 | VKS 애드온 저장소의 레지스트리(`global.imageRegistry` 접두어) | 애드온 저장소 자체를 오프라인 전달 |
| 드라이버·driver manager·toolkit·device plugin·validator·DCGM(Exporter)·GFD·MIG manager 등 | `nvcr.io/nvidia/*` (업스트림 기본값 그대로) | `global.nvidiaRegistry` |

- [근거] `global.nvidiaRegistry` 는 사용자가 values 로 넣는 값이 아니다. AddonConfigDefinition 의 `templateInputResources` 가 Supervisor 의 `vmware-system-vks-public/third-party-registry-config` ConfigMap 에서 `thirdPartyRegistry` 를 읽어 그 클러스터 values Secret 에 `global.nvidiaRegistry` 로 넣는다. 스키마 `helmValues` 에는 `global` 키 자체가 없다. (ACD, 에어갭 문서)
- [근거] 차트는 `nvcr.io/nvidia` 로 시작하는 repository 만 `<nvidiaRegistry>/<나머지 경로>` 로 바꾸고, 그렇지 않은 값은 건드리지 않는다. `global.nvidiaRegistry=harbor.example.internal/nv` 로 렌더링하면 `ClusterPolicy` 의 repository 가 `harbor.example.internal/nv`·`/nv/k8s`·`/nv/cloud-native` 로 바뀐다. (`_helpers.tpl` 의 `gpu-operator.byoiRepository`, 3절)
- [근거] ConfigMap 은 `vcf mirror push … -r --kubeconfig <Supervisor 관리자>` 가 만들거나 고친다. 레지스트리는 IP 가 아니라 호스트 이름으로 적어야 한다. (에어갭 문서)
- [근거] 미러링과 등록만으로는 애드온 릴리스가 생기지 않는다. 애드온 저장소를 오프라인 전달 절차로 먼저 넣고 `vcf addon available list gpu-operator` 로 보이는지 확인하라고 적는다. (에어갭 문서)
- [근거] vGPU 게스트 드라이버는 `--gpu-operator-version` 으로 받는 목록에 없고, NVIDIA 포털 권한과 vGPU 소프트웨어 자격으로 따로 받는다. `driver.repository` 를 `nvcr.io/nvidia/vgpu` 처럼 적으면 그것도 사설 레지스트리로 바뀐다. (에어갭 문서)
- [추론] 에어갭 GPU 클러스터에는 애드온 저장소, NVIDIA 이미지 미러, Ubuntu 패키지 미러(커널 헤더) 세 가지가 다 있어야 드라이버가 뜬다. 하나라도 빠지면 드라이버 Pod 가 이미지 받기나 컴파일 단계에서 멈춘다.

### 2.4 스케줄링 모드: device plugin 또는 DRA

[근거] 문서는 모드를 하나만 켜라고 적는다. 둘 다 `true` 면 device plugin 과 DRA 드라이버가 같은 GPU 를 두고 다퉈 스케줄링이 불안정해지고, **스키마가 이 조합을 거부하지 않는다**고 명시한다. (kubectl·VCF CLI 설치 문서)

| | device plugin 모드 | DRA 모드 |
|---|---|---|
| 요청 방식 | `resources.limits."nvidia.com/gpu": 1` (정수) | `ResourceClaim`·`ResourceClaimTemplate` + `DeviceClass` |
| 켜는 값 | `devicePlugin.enabled: true` (기본) | `devicePlugin.enabled: false`, `draDriver.enabled: true`, `draDriver.resources.gpus.enabled: true` |
| 함께 필요 | 없음 | `cdi.enabled`·`toolkit.enabled` (Reference: DRA 에 필요) |
| 수락 확인 | 노드 allocatable `nvidia.com/gpu` ≥ 1 | `DeviceClass`·`ResourceSlice` 에 GPU 가 보임 |

- [근거] DRA 모드로 렌더링하면 `DeviceClass` 3개(`gpu.nvidia.com`·`mig.nvidia.com`·`vfio.gpu.nvidia.com`)와 `ValidatingAdmissionPolicy` `resourceslices-policy-dra-driver-nvidia-gpu` 가 더 나온다. (3절)
- (2027-01-01 추가) [근거] DRA 모드로 렌더링한 `gpu.nvidia.com` DeviceClass 에는 `extendedResourceName: nvidia.com/gpu` 가 들어 있다(차트가 `resource.k8s.io/v1` 을 쓸 때. kube-version 1.35·1.36·1.37 로 그려 모두 확인). 이 이름으로 옛 `nvidia.com/gpu` 요청을 DRA 로 받는 기능(`DRAExtendedResource`)은 Kubernetes 1.35 에서는 알파로 기본 꺼짐, 1.36 에서 베타로 기본 켜짐, 1.37 에서 GA 다. (차트 `deviceclass-gpu.yaml`, Kubernetes `kube_features.go`)
- (2027-01-01 추가) [추론] 그래서 VKr 1.36 이상이면 `limits` 에 `nvidia.com/gpu` 를 적은 옛 매니페스트도 DRA 모드에서 스케줄될 것으로 보인다. VKr 1.35 에서는 이 게이트를 켜지 않는 한 Pending 으로 남는다. VKr 이 게이트 기본값을 바꾸는지는 확인하지 못했고, 클러스터에서 시험하지도 않았다. 업스트림 GPU Operator 가 관리하는 DeviceClass 와는 다르다([`../gpu/05-dra.md`](../gpu/05-dra.md) 3.6).
- (2027-01-01 추가) [근거] 9.1 VKS Add-ons Release Notes(Last Updated December 18, 2026)에는 DRA 라는 말이 나오지 않는다. DRA 모드의 조건과 값은 위 설치 문서와 Add-on Reference 에서 본다.
- [근거] ComputeDomain(멀티노드 NVLink 용 IMEX) 은 문서 예시가 모두 끈다. 컨트롤러는 `draDriver.enabled` 와 `draDriver.resources.computeDomains.enabled` 가 둘 다 켜져야 뜬다. (Add-on Reference)
- [근거] vGPU 가 MIG 로 잘린 경우를 포함해, 워커 VM 에 보이는 장치 종류(type `gpu` 또는 `mig`)에 맞춰 `gpu.nvidia.com`·`mig.nvidia.com` 을 고르라고 적는다. 맞는 장치가 없는 클래스를 고르면 claim 이 Pending 으로 남는다. (Run and verify a GPU workload)
- [추론] 업스트림 개념(MIG·time-slicing 차이, DRA API)은 [`../gpu/04-gpu-sharing.md`](../gpu/04-gpu-sharing.md)·[`../gpu/05-dra.md`](../gpu/05-dra.md)를 본다. VKS 에서 달라지는 건 모드 전환이 AddonConfig 값 하나로 끝난다는 점과, 그 전환을 막아 주는 장치가 없다는 점이다.

### 2.5 네임스페이스·Pod Security·정책

[근거] AddonConfigDefinition 의 `templateOutputResources` 가 대상 네임스페이스를 만들며 `pod-security.kubernetes.io/enforce`·`audit`·`warn` 을 모두 `privileged` 로 단다. 문서는 「그 네임스페이스에 다른 워크로드를 두지 말라」고 적는다. (ACD, Install GPU Operator)

[근거] 차트를 기본값으로 렌더링한 결과에는 이미 `hostPath` 볼륨이 7개 있고(NFD worker 등), DRA 모드로 렌더링하면 `hostPath` 12개·`privileged: true` 2개가 된다. 오퍼레이터가 나중에 만드는 operand(드라이버·toolkit)는 렌더링 결과에 없다. (3절)
[추론] PSA baseline 은 `hostPath` 와 privileged 컨테이너를 모두 거부하므로, 차트가 직접 만드는 Pod 만으로도 baseline 네임스페이스에는 설치되지 않는다. privileged 라벨은 선택이 아니라 전제다.

[근거] 차트는 네임스페이스에 하드 한도 없는 `ResourceQuota` `system-priorityclass-resourcequota` 를 만든다. `system-node-critical`·`system-cluster-critical` PriorityClass Pod 를 「추적」하려는 것이고 아무 Pod 도 막지 않는다고 values 주석이 적는다. operand DaemonSet 은 `daemonsets.priorityClassName` 기본 `system-node-critical` 이다. (values, 렌더링)

[근거] Policy Bundle 이나 Gatekeeper 정책을 쓰는 클러스터면 대상 네임스페이스 이름에 `vmware-vks-` 접두어를 붙이라고 적는다. 그 밖의 이름은 정책에 거부될 수 있다고 적는다. (kubectl 설치·vGPU·에어갭 문서)
[추론] 그런데 같은 문서 세트의 Add-on Reference 예시는 `targetNamespace: gpu-operator` 를 쓴다. 3.8.0+20261021 판 Gatekeeper 애드온의 면제 목록과 Policy Bundle 기본 제외 목록에는 `gpu-operator` 가 이름 그대로 들어 있고 접두어는 `vmware-system-` 이었다([12절](12-gatekeeper.md) 2.2, [23절](23-policy-bundle.md)). [근거] 3.8.0+20261118 판에서는 두 목록 모두 `vmware-vks-` 접두어를 면제한다. Gatekeeper 애드온(`3.23.1+vmware.1-vks.3`)의 `exemptNamespacePrefixes` 에 `vmware-vks-` 가, Policy Bundle(`0.2.0+vmware.1-vks.4`)의 `PLATFORM_NAMESPACES` 에 `vmware-vks-*` 가 새로 들어갔다([12절](12-gatekeeper.md) 2.2, [23절](23-policy-bundle.md) 2.3, 패키지 diff 2026-12-01). [추론] 그래서 이 판에서는 기본값 `vmware-vks-gpu-operator` 가 두 목록 모두 접두어로 면제되고, 설치 문서 세 쪽의 `vmware-vks-` 권고가 패키지와 맞는다. 다만 3.8.0+20261021 판 이하의 Gatekeeper·Policy Bundle 에는 이 접두어가 없으므로, 그런 판과 함께 쓰면 `vmware-vks-gpu-operator` 는 면제되지 않는다. 클러스터에서 확인하지는 않았다.

### 2.6 values 검증: helm 은 통과, ACD 는 거부

[근거] VKS 차트에는 `values.schema.json` 이 없다. `helm template … --set devicePlugn.enabled=false`(오타)는 rc=0 으로 조용히 넘어간다. (3절)
[근거] AddonConfigDefinition 스키마의 `helmValues` 와 그 아래 대부분 객체는 `additionalProperties: false` 이고, Reference 는 「스키마는 정의하지 않은 매개변수를 거부한다」고 적는다. (ACD, Add-on Reference)
[추론] 그래서 오타는 helm 이 아니라 AddonConfig 검증에서 걸린다. 25절 Tekton(오타가 끝까지 무시됨)과도, 26절 OpenTelemetry(차트 스키마가 막음)와도 막는 자리가 다르다. 반대로 `devicePlugin`·`draDriver` 동시 켜기 같은 **의미 오류**는 어느 단계도 막지 않는다(2.4).

[근거] 문서의 DRA·vGPU 예시 값(`draDriver.resources.gpus`, `driver.nvidiaDriverCRD.driverType`, `driver.licensingConfig.*` 등)은 모두 ACD 스키마에 정의된 키다. (3절 스키마 대조)

### 2.7 CRD·업그레이드·삭제

- [근거] `operator.upgradeCRD` 기본 `true` 라 helm `pre-upgrade` 훅 Job 이 오퍼레이터 이미지의 `/usr/bin/manage-crds apply` 로 ClusterPolicy·NVIDIADriver·NFD CRD 를 먼저 올린다. NFD 서브차트는 `post-delete` 훅으로 노드 라벨을 지우는 prune Job 을 둔다. (렌더링)
- [근거] 애드온을 지우면 operand 는 없어지지만 `ClusterPolicy`·`NVIDIADriver` 같은 CRD 와 사용자가 만든 Secret·ConfigMap(이미지 pull Secret, 라이선스 설정)은 남는다. `operator.cleanupCRD` 기본이 `false` 이기 때문이다. GPU 워크로드를 먼저 멈추라고 적는다. (설치 문서 Delete the add-on)
- [근거] kubectl 로 만든 `AddonConfig` 는 `clusteraddon.addons.kubernetes.vmware.com/owned-for-deletion: "true"` 어노테이션이 없으면 설치를 지운 뒤에도 Supervisor 에 남는다. (kubectl 설치 문서)
- [근거] 드라이버 DaemonSet 은 values 와 상관없이 늘 `OnDelete` 로 갱신된다(의도치 않은 드라이버 재적재를 막으려고). 다른 operand 는 `daemonsets.updateStrategy` 기본 `RollingUpdate`·`maxUnavailable: "1"` 이다. (ACD 스키마 설명)

### 2.8 vGPU

[근거] ESXi 호스트가 NVIDIA 호스트 드라이버로 물리 GPU 를 나눠 VM 에 virtual GPU 를 붙이고, 호스트 드라이버는 애드온 범위 밖이다. 워커 VM 에는 NVIDIA vGPU **게스트 드라이버**가 필요하고 애드온이 이를 드라이버 컨테이너로 깐다. 표준 데이터센터 드라이버 이미지로는 대신할 수 없다. (Configure the GPU Operator add-on for vGPU)

[근거] 필요한 것은 vGPU 프로필을 주는 VM 클래스, ESXi 드라이버·워커 Ubuntu 와 맞는 게스트 드라이버 이미지(사설 레지스트리), pull Secret, NLS 클라이언트 설정 토큰과 라이선스 서비스 연결이다. 값은 `driver.nvidiaDriverCRD.enabled: true`·`driverType: vgpu`·`licensingConfig.secretName`·`nlsEnabled: true` 다. 컨테이너 워크로드라면 `sandboxWorkloads.enabled` 는 끈 채로 둔다. (같은 문서)

[근거] Secret 과 라이선스 설정은 설치 **전에** 대상 네임스페이스에 있어야 한다. 없으면 드라이버 이미지 받기가 실패하고 나머지 operand 가 초기화 상태로 남는다. (같은 문서)

[추론] GPU 과정은 「B300 에서 vGPU 를 쓰지 않는다」는 전제로 passthrough 를 기본으로 다뤘다([`../gpu/04-gpu-sharing.md`](../gpu/04-gpu-sharing.md) 1.2). passthrough 면 이 절의 vGPU 값은 필요 없고, 기본 `driverType: gpu`·ClusterPolicy 드라이버 경로로 간다.

---

## 3. 클러스터 없이 확인하는 법 (렌더링)

> 도구: helm v4.3.2. 모두 공개 경로에서 익명으로 받는다. 클러스터·자격 증명이 필요 없다.

```bash
REG=projects.packages.broadcom.com/vsphere/supervisor/vks-standard-packages/3.8.0-20261118/vks-addons-helm
mkdir -p /tmp/gpuop && cd /tmp/gpuop

# VKS 차트 (레지스트리 태그는 + 를 _ 로 바꿔 저장하지만 --version 엔 + 로 적는다)
helm pull oci://$REG/gpu-operator --version 26.3.3+vmware.1-vks.1 --untar -d vks

# 업스트림 차트 (비교용)
helm repo add nvidia https://helm.ngc.nvidia.com/nvidia
helm pull nvidia/gpu-operator --version v26.3.3 --untar -d up
diff -rq up/gpu-operator vks/gpu-operator        # dra-driver 서브차트, limitrange·resourcequota 템플릿이 VKS 에만

# AddonConfigDefinition: Chart.yaml 어노테이션에 gzip+base64 로 들어 있다
grep "addon-config-definition" vks/gpu-operator/Chart.yaml | awk '{print $2}' | base64 -d | gunzip > acd.yaml
grep -n -A12 "kind: Namespace" acd.yaml       # PSA privileged 라벨 세 개
grep -n -A6 "templateInputResources" acd.yaml # third-party-registry-config

# 기본 렌더링 (global.imageRegistry 는 Add-on 관리가 채운다고 보고 저장소 경로를 넣었다)
helm template c1-gpu-operator vks/gpu-operator -n vmware-vks-gpu-operator \
  --kube-version 1.37.0 --set global.imageRegistry=$REG > r.yaml
grep "^kind:" r.yaml | sort | uniq -c
grep -c 'hostPath:' r.yaml                    # 7
awk '/^kind: ClusterPolicy/,0' r.yaml | grep -A3 "repository:"

# 에어갭 재작성
helm template x vks/gpu-operator -n vmware-vks-gpu-operator --set global.imageRegistry=$REG \
  --set global.nvidiaRegistry=harbor.example.internal/nv | awk '/^kind: ClusterPolicy/,0' | grep "repository:" | sort | uniq -c

# DRA 모드
helm template x vks/gpu-operator -n vmware-vks-gpu-operator --set global.imageRegistry=$REG \
  --set devicePlugin.enabled=false --set draDriver.enabled=true \
  --set draDriver.resources.gpus.enabled=true --set draDriver.resources.computeDomains.enabled=false > dra.yaml
grep -A3 "kind: DeviceClass" dra.yaml | grep name   # gpu / mig / vfio.gpu .nvidia.com

# 오타가 막히는지 (helm 단계)
helm template x vks/gpu-operator --set devicePlugn.enabled=false; echo rc=$?   # rc=0: 막지 않는다
```

[근거] 위 명령의 결과가 1·2절 표의 출처다. `harbor.example.internal` 은 예시 이름이다. 렌더링 결과는 kube-version 1.34·1.35·1.37 에서 같은 줄 수(1483줄)였다.

[추론] ACD 스키마 검증은 helm 으로 재현되지 않는다. `acd.yaml` 의 `spec.schema.openAPIV3Schema` 를 꺼내 JSON Schema 검사기로 AddonConfig `spec.values` 를 돌려 보면 Supervisor 에 넣기 전에 오타를 잡을 수 있다. 실제 거부 메시지와 상태 필드는 클러스터에서만 볼 수 있다.

GPU 없이 operand 대기 사슬까지 보려면 GPU 과정의 kind 실습([`../gpu/02-gpu-operator.md`](../gpu/02-gpu-operator.md) 4.2)을 쓴다.

---

## 4. 실습

> 아래 YAML 은 설치 문서 예시를 이 절의 설명에 맞춰 줄인 것이다. `<…>` 는 자리 표시다.

### 4.1 device plugin 모드로 설치 (Supervisor 컨텍스트)

```yaml
# gpu-addonconfig.yaml
apiVersion: addons.kubernetes.vmware.com/v1alpha1
kind: AddonConfig
metadata:
  name: <cluster-name>-gpu-operator          # 이름 규칙 고정
  namespace: <cluster-namespace>
  labels:
    addon.kubernetes.vmware.com/addon-namespace: <cluster-namespace>
spec:
  values:
    helmOptions:
      targetNamespace: vmware-vks-gpu-operator
    helmValues:
      nfd: {enabled: true}
      driver: {enabled: true}
      toolkit: {enabled: true}
      devicePlugin: {enabled: true}
      dcgmExporter: {enabled: true}
---
# gpu-addoninstall.yaml
apiVersion: addons.kubernetes.vmware.com/v1alpha1
kind: AddonInstall
metadata:
  name: gpu-operator-<cluster-name>
  namespace: <cluster-namespace>
spec:
  addonRef:
    name: gpu-operator
  clusters:
    - selector:
        matchLabels:
          cluster.x-k8s.io/cluster-name: <cluster-name>
```

```bash
kubectl --context <supervisor-context> get addonreleases -A | grep gpu-operator
kubectl --context <supervisor-context> apply -f gpu-addonconfig.yaml      # 설정 먼저
kubectl --context <supervisor-context> apply -f gpu-addoninstall.yaml
kubectl --context <supervisor-context> get addonconfig,clusteraddon -n <cluster-namespace> | grep gpu-operator
# 드라이버 컴파일 때문에 최대 20분
```

### 4.2 DRA 모드로 바꾸기

`helmValues` 를 아래로 바꾼다. **`devicePlugin.enabled: false` 를 빠뜨리지 않는다**(2.4).

```yaml
    helmValues:
      nfd: {enabled: true}
      driver: {enabled: true}
      toolkit: {enabled: true}
      dcgmExporter: {enabled: true}
      cdi: {enabled: true}
      devicePlugin: {enabled: false}
      draDriver:
        enabled: true
        gpuResourcesEnabledOverride: true
        nvidiaDriverRoot: /run/nvidia/driver
        nvidiaCDIHookPath: /usr/local/nvidia/toolkit/nvidia-cdi-hook
        featureGates: {ComputeDomainCliques: false}
        resources:
          gpus: {enabled: true}
          computeDomains: {enabled: false}
```

### 4.3 확인 (워크로드 클러스터 컨텍스트)

```bash
kubectl get helmrelease -n vmware-system-helm
kubectl get clusterpolicy                                  # STATE ready
kubectl get pods -n vmware-vks-gpu-operator -o wide        # nvidia-cuda-validator 는 Completed 가 정상
kubectl get ns vmware-vks-gpu-operator --show-labels | tr ',' '\n' | grep pod-security

# device plugin 모드
kubectl get nodes -l nvidia.com/gpu.present=true \
  -o custom-columns=NODE:.metadata.name,GPU:.status.allocatable.nvidia\\.com/gpu
# DRA 모드
kubectl get deviceclasses.resource.k8s.io
kubectl get resourceslices.resource.k8s.io
```

### 4.4 시험 Pod

[근거] 문서의 시험 Pod 는 `nvcr.io/nvidia/cuda:12.4.1-base-ubuntu22.04` 를 쓰고 `gpu-test` 네임스페이스에 privileged PSA 라벨을 단다. `command` 를 쓰지 말고 `args` 만 쓰라고 적는다. 이미지 진입점이 `ldconfig` 를 돌려 `nvidia-smi` 가 필요한 라이브러리 링크를 만들기 때문이다. (Run and verify a GPU workload)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-test
  namespace: gpu-test
spec:
  restartPolicy: Never
  nodeSelector:
    nvidia.com/gpu.present: "true"
  containers:
  - name: cuda
    image: nvcr.io/nvidia/cuda:12.4.1-base-ubuntu22.04
    args: ["bash", "-c", "nvidia-smi -L && sleep 3600"]   # command 를 쓰지 않는다
    resources:
      limits:
        nvidia.com/gpu: 1
```

[추론] 이 Pod 스펙엔 `hostPath`·privileged·호스트 네임스페이스가 없어 baseline 으로도 통과할 것으로 보인다. restricted 는 `runAsNonRoot`·`seccompProfile`·capabilities drop 이 없어 거부된다. 문서가 privileged 를 쓰는 이유는 적혀 있지 않고, 이 판단은 클러스터에서 확인하지 않았다. 운영 워크로드 네임스페이스를 시험 Pod 따라 privileged 로 열지 않는다.

DRA 모드 시험은 `ResourceClaimTemplate`(`deviceClassName: gpu.nvidia.com`, `count: 1`)과 Pod 의 `resources.claims` 를 쓴다. 형식은 [`../gpu/05-dra.md`](../gpu/05-dra.md) 실습과 같다.

---

## 5. 업스트림 설치와 다른 점

[근거] 루트 [`../k8s-addon.sh`](../k8s-addon.sh)에는 GPU Operator 가 없다(`grep -i "gpu\|nvidia"` 0줄). 업스트림 설치는 [`../gpu/02-gpu-operator.md`](../gpu/02-gpu-operator.md) 3절의 `helm install nvidia/gpu-operator` 다.

| 항목 | 업스트림 차트 v26.3.3 | VKS Helm add-on |
|---|---|---|
| 설치 주체 | 사용자 `helm install` | Supervisor AddonInstall → helm-controller |
| 오퍼레이터·NFD 이미지 | `nvcr.io/nvidia`·`registry.k8s.io` 태그 | VKS 재빌드 이미지, 다이제스트 고정, FIPS 140 모드 |
| operand 이미지 | `nvcr.io/nvidia/*` | 같음. 사설 미러는 ConfigMap → `global.nvidiaRegistry` |
| DRA 드라이버 | 별도 차트 | 서브차트 `draDriver`(기본 끔) |
| 네임스페이스 | 사용자가 만들고 PSA 라벨도 직접 | 애드온이 privileged 라벨로 생성, 기본 `vmware-vks-gpu-operator` |
| 드라이버 노드 선택 | `{}` | `system-os_release.ID: ubuntu` (NVIDIADriver 경로) |
| toolkit env | 없음 | `CONTAINERD_RESTART_MODE=systemd`, `RUNTIME_EXECUTABLE_PATH=/usr/bin/containerd` |
| validator 판 | `appVersion` 따라감 | `v26.3.3` 명시 고정 |
| 거버넌스 자원 | 없음 | 하드 한도 없는 ResourceQuota, LimitRange(기본 끔) |
| 값 검증 | 차트 스키마 없음 | ACD 스키마(모르는 키 거부, `global` 은 시스템 몫) |
| 지원 OS | Ubuntu·RHEL 등 여럿 | Ubuntu 22.04·24.04 |

[근거] toolkit env 두 개는 values 주석이 「containerd 재시작을 systemd 로 돌리고, nvidia-ctk 가 실제 호스트 containerd 를 보고 설정 스키마 판(VKS 강화 노드의 v3)을 맞추게 해, 하드코딩된 v4 로 떨어져 containerd 가 재시작 루프에 빠지는 것을 막는다」고 설명한다. (VKS values)

---

## 6. 흔한 실수

1. **device plugin 과 DRA 를 둘 다 켠다.** [근거] 스키마·helm 모두 받아 준다(2.4). [추론] DRA 로 바꿀 때 `draDriver.enabled` 만 더하고 `devicePlugin.enabled: false` 를 빠뜨리기 쉽다. 바꾼 뒤 `nvidia-device-plugin-daemonset` 이 사라졌는지 본다.
2. **`toolkit.env` 에 한 줄만 더 넣는다.** [근거] Reference 는 이 값을 줄 때 기본 두 항목을 포함한 전체 목록을 적으라고 한다(배열은 덮어쓰기). [추론] 빠지면 강화 노드에서 containerd 설정 판이 어긋나 노드 전체 컨테이너가 영향을 받는다.
3. **`daemonsets.tolerations` 에 사내 taint 만 적는다.** [근거] Reference 는 목록을 바꿀 때 `nvidia.com/gpu` taint 허용을 남기라고 적는다. ACD 설명은 「차트 기본 GPU taint 허용 위에 더해진다」고 적어 두 문서의 결이 다르다. [추론] 어느 쪽이든 GPU taint 허용을 목록에 직접 남기면 안전하다.
4. **Ubuntu 가 아닌 GPU 워커를 붙인다.** [근거] 지원 OS 는 Ubuntu 22.04·24.04 뿐이다(2.1). [추론] 드라이버 Pod 가 그 노드에 안 뜨고 validator·device plugin 이 대기에 머문다.
5. **에어갭에서 이미지만 미러링한다.** [근거] 애드온 저장소 오프라인 전달, Ubuntu 패키지 미러(커널 헤더), vGPU 게스트 드라이버는 `vcf mirror pull --gpu-operator-version` 이 대신해 주지 않는다(2.3).
6. **vGPU Secret 을 설치 뒤에 만든다.** [근거] 드라이버 DaemonSet 이 뜰 때 없으면 이미지 받기가 실패하고 다른 operand 가 초기화에 멈춘다(2.8). NGC 키를 잘못 넣으면 `insufficient_scope` 가 난다.
7. **AddonConfig 대신 HelmRelease 를 고친다.** [근거] 문서가 금지한다(2.2). [추론] 다음 조정 때 Supervisor 값으로 되돌아간다.
8. **애드온 삭제로 판을 바꾼다.** [근거] CRD 는 남지만 operand 는 지워진다(2.7). [추론] 그동안 GPU Pod 는 GPU 를 잃는다. 판은 `vcf addon install update --version`(설정 변경과 따로)이나 AddonInstall 의 릴리스 지정으로 바꾼다.
9. **시험 Pod 에 `command` 를 쓴다.** [근거] 진입점의 `ldconfig` 가 건너뛰어져 `nvidia-smi` 가 라이브러리를 못 찾을 수 있다(4.4).

---

## 7. 확인 문제

1. DRA 모드로 바꾼다며 AddonConfig 에 `draDriver.enabled: true` 와 `resources.gpus.enabled: true` 만 더했다. 오류는 하나도 안 났는데 GPU Pod 배치가 들쭉날쭉하다. 왜이고, 무엇을 보면 확인되나?
2. 에어갭 클러스터에서 `vcf mirror push … -r` 까지 마쳤는데 `gpu-operator` 오퍼레이터 Pod 가 `ImagePullBackOff` 다. 미러가 도와주지 못하는 이미지는 무엇이고, 어디서 와야 하나?
3. 같은 values 파일을 `helm template` 으로 돌렸을 땐 통과했는데 Supervisor 의 AddonConfig 는 오류를 낸다. 어디서 무엇이 다른가?

<details><summary>답</summary>

1. `devicePlugin.enabled` 기본값이 `true` 라 device plugin 과 DRA kubelet plugin 이 함께 떠 같은 GPU 를 두 방식으로 광고한다. 문서가 「스키마가 이 조합을 거부하지 않는다」고 적은 경우다. 대상 네임스페이스에 `nvidia-device-plugin-daemonset` 과 `dra-driver-nvidia-gpu-kubelet-plugin` 이 둘 다 있는지, 노드 allocatable 에 `nvidia.com/gpu` 가 남아 있는지 본다. `devicePlugin.enabled: false` 를 넣는다.
2. 오퍼레이터·NFD·DRA 드라이버는 VKS 재빌드 이미지라 `global.imageRegistry`(애드온 저장소 레지스트리)에서 오고, `third-party-registry-config` 로는 바뀌지 않는다. 애드온 저장소를 오프라인 전달 절차로 Supervisor 에 넣어야 한다. 미러는 `nvcr.io/nvidia` 로 시작하는 operand 이미지만 돌린다.
3. VKS 차트에는 `values.schema.json` 이 없어 helm 은 모르는 키를 무시한다. AddonConfig 는 AddonConfigDefinition 의 `openAPIV3Schema`(`additionalProperties: false`)로 검사되므로 오타나 `global` 같은 시스템 키를 거부한다. 오류 경로의 키 이름부터 고친다.

</details>

---

## 출처 (따로 적지 않은 것은 모두 2026-12-01 확인)

Broadcom TechDocs (모두 Last Updated November 25, 2026):

- 9.1 VKS Add-ons Release Notes: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/release-notes/vks-addons-release-notes.html>
- Install GPU Operator: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x-install-gpu-operator.html>
- Install GPU Operator add-on using VCF CLI: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x-install-gpu-operator-install-gpu-operator-addon-using-vcf-cli.html>
- Install GPU Operator add-on using kubectl: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x-install-gpu-operator-install-gpu-operator-addon-using-kubectl.html>
- Configure the GPU Operator add-on for vGPU: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x-install-gpu-operator-configure-gpu-operator-for-vgpu.html>
- Install the GPU Operator add-on in an air-gapped environment: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x-install-gpu-operator-install-gpu-operator-in-an-air-gapped-environment.html>
- Run and verify a GPU workload: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x-install-gpu-operator-run-and-verify-a-gpu-workload.html>
- GPU Operator add-on reference: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-standard-package-reference-gpu-operator-package-reference.html>

NVIDIA·Kubernetes:

- GPU Operator Platform Support(수명 표): <https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/platform-support.html>
- GPU Operator 26.3 문서(릴리스 노트의 링크): <https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/26.3/index.html>
- GPU Operator 릴리스(v26.3.3 2026-06-25, v26.7.3 2026-11-17): <https://github.com/NVIDIA/gpu-operator/releases>
- Pod Security Standards(baseline 의 hostPath·privileged 금지): <https://kubernetes.io/docs/concepts/security/pod-security-standards/>

렌더링에 쓴 것:

- 차트: `projects.packages.broadcom.com/vsphere/supervisor/vks-standard-packages/3.8.0-20261118/vks-addons-helm/gpu-operator` `26.3.3+vmware.1-vks.1`, 업스트림 `nvidia/gpu-operator` `v26.3.3`
- 도구: helm v4.3.2
- (2027-01-01 확인) `DRAExtendedResource` 게이트: <https://github.com/kubernetes/kubernetes/blob/v1.37.0/pkg/features/kube_features.go>, DRA 드라이버 차트와 릴리스 노트는 위와 같은 주소
