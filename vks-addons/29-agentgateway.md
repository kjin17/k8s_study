# 29. Agentgateway

> 커리큘럼: [CURRICULUM.md](CURRICULUM.md) · 앞 절: [28. GPU Operator](28-gpu-operator.md) · 다음 절: 없음(Part 7 마지막) · 작성 2026-12-01
> 등급: **[근거]** 출처에 그대로 있는 것, **[추론]** 여러 출처를 엮어 직접 내린 결론.
> 기준 판: VKS Add-ons `3.8.0+20261118` (9.1 VKS Add-ons Release Notes, 2026-12-01 다시 확인, 페이지 표기 Last Updated November 25, 2026, 이 날 기준 가장 높은 판). 판 호환은 이 문서에서 정리하지 않는다. [공식 호환 매트릭스](https://interopmatrix.broadcom.com/)와 릴리스 노트를 직접 볼 것.

Agentgateway 는 Gateway API 로 설정하는 프록시다. 보통의 HTTP 라우팅도 하지만, 에이전트가 LLM·MCP 서버·다른 에이전트(A2A)를 부르는 트래픽을 알아보고 인증·인가·토큰 속도 제한·관측을 거는 데 초점을 둔다. 애드온은 **컨트롤러만** 깐다. 실제로 요청을 받는 프록시는 사용자가 `Gateway` 를 만들 때마다 컨트롤러가 그 네임스페이스에 Deployment·Service 로 만든다. 설치 틀은 24~28절과 같은 Helm add-on(Supervisor `AddonInstall` → 클러스터의 helm-controller `HelmRelease`)이다. Gateway API 자체는 루트 [`../istio-gateway-api.md`](../istio-gateway-api.md) 2·3절을 먼저 본다.

이 절에서 먼저 잡을 것은 여섯 가지다.

1. **업스트림보다 많이 뒤의 판이다.** 애드온은 업스트림 `v1.3.1`(2026-06-22) 기반이고, 업스트림 최신은 2026-12-01 기준 `v1.8.0` 이다(1절).
2. **컨트롤러 설정과 프록시 설정은 따로 논다.** AddonConfig 로 바꾸는 것은 컨트롤러뿐이고, 프록시의 복제 수·자원·스케줄링·보안·pull secret 은 클러스터의 `AgentgatewayParameters` 로 준다(2.3).
3. **Gateway API CRD 는 깔지 않는다.** VKS 가 관리하는 Gateway API 설치에 기대고, 문서 예시는 standard 채널 1.5.1 이상을 요구한다(2.2).
4. **프록시 Pod 는 기본으로 PSA restricted 에 걸린다.** seccomp 프로필이 없어서다. 컨트롤러는 통과한다(2.5).
5. **values 오타는 helm 단계에서도 막힌다.** 28절과 달리 차트에 `values.schema.json` 이 있다(2.6).
6. **애드온을 지우면 `agentgateway.dev` 커스텀 리소스가 클러스터 전체에서 지워진다.** 반대로 Gateway·Route·프록시는 남는다(2.7).

[근거] 이 절의 렌더링 결과는 공개 레지스트리 `…/3.8.0-20261118/vks-addons-helm/agentgateway` 의 차트 `1.3.1-789` 와 그 `Chart.yaml` 어노테이션(AddonConfigDefinition), 업스트림 `oci://cr.agentgateway.dev/charts/agentgateway`·`agentgateway-crds` `v1.3.1` 을 익명으로 받아 helm v4.3.2 로 렌더링·비교한 것이다(3절). 클러스터 실측은 하지 않았다.

---

## 1. 무엇을 하는가

```mermaid
flowchart TB
  subgraph SUP["Supervisor (vSphere Namespace)"]
    AI["AddonInstall agentgateway-<클러스터>"]
    AC["AddonConfig <클러스터>-agentgateway\n(컨트롤러 값만)"]
  end
  subgraph WC["워크로드 클러스터"]
    HR["HelmRelease\nvmware-system-helm"]
    subgraph NS["vmware-vks-agentgateway-system"]
      CTL["agentgateway 컨트롤러\nDeployment + Service(xDS 9978)"]
      LR["LimitRange ns-limit-range"]
    end
    GC["GatewayClass agentgateway\n(agentgateway.dev/agentgateway)"]
    subgraph APP["애플리케이션 네임스페이스"]
      PRM["AgentgatewayParameters\n(프록시 복제·자원·seccomp)"]
      GW["Gateway + HTTPRoute"]
      PX["프록시 Deployment + Service\n(LoadBalancer, 컨트롤러가 생성)"]
      BE["Service / AgentgatewayBackend\n(LLM·MCP·A2A)"]
    end
  end
  AI --> HR --> CTL
  AC --> HR
  CTL -. watch .-> GW
  GW --> PRM
  CTL -- 생성 --> PX
  CTL -- xDS --> PX
  PX --> BE
```

- [근거] 릴리스 노트는 이 애드온을 「agent-to-LLM, agent-to-tool(MCP), agent-to-agent(A2A) 트래픽을 라우팅·보호·관측하는 Kubernetes 네이티브 AI 인식 프록시」로 소개한다. 주요 기능으로 여러 LLM 제공자·MCP 서버·A2A 사이의 라우팅과 장애 조치, JWT/OAuth 2.1 인증, Cedar 기반 RBAC, mTLS, 프롬프트·응답 가드레일, 소비자별 토큰 속도 제한·지출 상한, OpenTelemetry 트레이스·지표·감사 로그를 든다. (9.1 VKS Add-ons Release Notes)
- [근거] 설치 문서는 같은 애드온을 「VKS 클러스터에서 애플리케이션 트래픽을 라우팅하는 컨트롤러와 프록시」로 적는다. 컨트롤러는 Gateway API 설정을 보고 Gateway 마다 프록시 Deployment·Service 를 만든다. 설치만으로는 애플리케이션 게이트웨이가 생기지 않는다. (Install Agentgateway)
- [근거] 애드온이 까는 커스텀 리소스는 `AgentgatewayBackend`(백엔드), `AgentgatewayParameters`(프록시 배포 설정), `AgentgatewayPolicy`(정책) 세 개다. GatewayClass `agentgateway` 는 컨트롤러 이름 `agentgateway.dev/agentgateway` 를 쓴다. (같은 문서)
- [근거] 렌더링한 차트에 GatewayClass 객체는 없다(3절 kind 목록). [추론] GatewayClass 는 컨트롤러가 뜬 뒤 스스로 만든다. 그래서 설치 확인 절차가 컨트롤러 rollout 다음에 `get gatewayclass agentgateway` 를 본다.

### 판과 지원 등급 (3.8.0+20261118 기준)

| 항목 | 값 | 등급 |
|---|---|---|
| 애드온 판 | `1.3.1-789` (한 판) | [근거] 릴리스 노트 지원 표 |
| 지원 등급 | Ecosystem | [근거] 같은 표 |
| VKr | 1.37·1.36 만 Yes (1.35·1.34·1.33 칸 없음) | [근거] 같은 표 |
| 차트의 쿠버네티스 제약 | `addons.kubernetes.vmware.com/kubernetes-version-constraint: '>=1.36.0'` | [근거] `Chart.yaml` 어노테이션 |
| 업스트림 기준 | agentgateway `v1.3.1` + 뒤 판의 수정 일부 | [근거] Release considerations |
| 업스트림 최신 | `v1.8.0` (2026-12-01 공개) | [근거] GitHub releases API, 2026-12-01 확인 |

- [근거] 판 표기 `1.3.1-789` 에서 앞 세 자리는 업스트림 판, `-789` 는 GA 빌드 번호이고 베타 표지가 아니다. 다른 애드온의 `+vmware.N-vks.N` 꼴과 다르다. (Release considerations)
- [근거] 1.3 계열이 뒤 판에서 가져온 수정은 두 가지다. Gemini 임베딩 응답에 usage 객체가 없을 때 503 을 내던 문제, 그리고 `AgentgatewayBackend`·`AgentgatewayPolicy` CRD 의 기간(duration) 필드에 최대 길이를 적어 쿠버네티스 1.37 같은 새 판이 CRD 를 받아들이게 한 것이다. (같은 문서) 업스트림 `agentgateway-crds` v1.3.1 과 VKS 차트의 CRD 를 diff 하면 이 `maxLength: 32` 줄이 VKS 쪽에만 있다(3절).
- [근거] 지원 등급 표에서 Ecosystem 은 설치·업그레이드는 Broadcom, 문제 분석은 Broadcom·파트너, 취약점 패치·런타임 버그 수정·설정 지원은 파트너 몫이다. 표의 별표는 문제 분석이 애드온 서비스 상태와 문서에 나온 파라미터로 한정되고 사용자 워크로드는 빠진다고 적는다. (9.1 릴리스 노트 머리의 지원 등급 표)
- [추론] 이 애드온에서 사용자가 실제로 쓰는 설정(LLM 백엔드, MCP 라우팅, 인증 정책)은 거의 다 `AgentgatewayBackend`·`AgentgatewayPolicy` 같은 사용자 리소스다. 지원 범위가 「문서에 나온 파라미터」로 묶여 있으니, 업스트림 1.4 이후 문서에서 본 필드를 1.3.1 에 쓰기 전에 그 판의 CRD 에 있는지부터 본다(`kubectl explain agentgatewaypolicy.spec`).

---

## 2. VKS 에서 어떻게 들어가는가

### 2.1 설치 범위: DSM 클러스터는 빼고, 한 클러스터씩

- [근거] Data Services Manager 가 관리하는 클러스터에는 깔지 말라고 적는다. `crossNamespaceSelection: Blocked` 와 클러스터 이름 셀렉터를 유지하라고 하고, 빈 클러스터 선택은 그 Supervisor 네임스페이스의 모든 클러스터에 깔린다고 경고한다. 두 설정 모두 DSM 클러스터를 알아보지는 못한다. (Agentgateway installation scope)
- [추론] 그래서 예시 AddonInstall 은 `releaseFilter.ref` 로 판을 박고 `cluster.x-k8s.io/cluster-name` 하나로 대상을 좁힌다(4.1). 다른 애드온처럼 `vmware-system-vks-public` 의 VCF 제공 AddonInstall 로 여러 클러스터에 뿌리는 방식은 이 문서 세트에 나오지 않는다.

### 2.2 Gateway API 는 따로 있어야 한다

- [근거] 애드온은 `agentgateway.dev` CRD 세 개만 넣고 Gateway API CRD 는 넣지 않는다. 「VKS 가 관리하는 `gateway-api` 애드온 설치」를 쓰고, 클러스터가 그것을 빼기로 했다면 호환되는 Gateway API 를 먼저 깔라고 한다. (Install Agentgateway)
- [근거] 컨트롤러는 `Gateway`·`GatewayClass`·`HTTPRoute` 의 `v1` 이 꼭 있어야 하고, 다른 Route·정책 CRD 는 있으면 본다. `BackendTLSPolicy` 는 Gateway API 1.4 이상, `TLSRoute`·`ListenerSet` 은 1.5 이상, `TCPRoute` 는 experimental 채널 `v1alpha2` 가 필요하다. (같은 문서)
- [근거] 「Create an application gateway」 예시의 `infrastructure.parametersRef` 는 standard 채널 Gateway API 1.5.1 이상을 요구한다. (Create an application gateway with Agentgateway)
- [추론] 클러스터의 Gateway API 판은 CRD 어노테이션으로 본다: `kubectl get crd gateways.gateway.networking.k8s.io -o jsonpath='{.metadata.annotations.gateway\.networking\.k8s\.io/bundle-version}{" "}{.metadata.annotations.gateway\.networking\.k8s\.io/channel}'`. 1.5.1 보다 낮으면 4.4 예시의 `parametersRef` 가 API 서버에서 거절되거나 무시될 수 있으니, 그때는 `gatewayClassParametersRefs`(클래스 단위로 Parameters 를 묶는 컨트롤러 값)를 대안으로 검토한다. 어느 쪽이 되는지는 클러스터에서 확인해야 한다.
- [근거] `InferencePool` 로 보내려면 Gateway API Inference Extension CRD 를 따로 깔고 `inferenceExtension.enabled: true` 를 준다. 이 값은 endpoint picker 나 모델 워크로드를 깔지 않는다. (Install Agentgateway, Release considerations)

### 2.3 설정이 두 군데로 갈린다

| 무엇 | 어디서 | 무엇으로 |
|---|---|---|
| 컨트롤러 Deployment·Service | 설치 네임스페이스(기본 `vmware-vks-agentgateway-system`) | Supervisor `AddonConfig.spec.values.helmValues` |
| 프록시 Deployment·Service | 각 Gateway 의 네임스페이스 | 클러스터의 `AgentgatewayParameters` |
| 설치·판 | Supervisor 의 클러스터 네임스페이스 | `AddonInstall`·`AddonConfig` |

[근거] 위 표는 Add-on Reference 의 「Components and scope」 표를 옮긴 것이다. 같은 문서와 Release considerations 가 반복해서 적는 것: 컨트롤러 `replicaCount`(1~5)·자원은 프록시 용량과 상관없다. 컨트롤러의 보안·스케줄링 설정은 프록시로 퍼지지 않는다. 컨트롤러의 `imagePullSecrets` 는 프록시 자격 증명이 되지 않는다. `podAnnotations`·`podLabels`·`commonLabels` 도 컨트롤러가 만든 프록시에는 붙지 않는다.

- [근거] 컨트롤러 기본은 복제 1, PDB·HPA 없음이다. `controller.podDisruptionBudget`·`horizontalPodAutoscaler`·`verticalPodAutoscaler` 를 줄 수 있지만 데이터 경로에는 영향이 없다. (Release considerations, Add-on Reference)
- [근거] 프록시 컨테이너는 자원 요청·한도를 항상 가진다. 안 주면 애드온이 `requests` 100m/128Mi, `limits` 1/512Mi 를 채운다. (Create an application gateway)

### 2.4 이미지와 에어갭

- [근거] 업스트림 차트는 `image.registry: cr.agentgateway.dev` 를 기본으로 쓰지만, VKS 차트는 기본 레지스트리가 없고 `global.imageRegistry` 가 비면 `global.imageRegistry must be set` 으로 렌더링이 실패한다. Add-on 관리는 이 값을 애드온 저장소 어노테이션 `addonrepository.addons.kubernetes.vmware.com/global-image-registry` 에서 채운다. (Release considerations, 3절 렌더링)
- [근거] 컨트롤러와 프록시 이미지는 저장소 접두어 아래 `containers/agentgateway/controller`·`containers/agentgateway/agentgateway` 경로이고, 태그는 `v1.3.1-789@sha256:…` 처럼 다이제스트로 박혀 있다. 프록시 이미지는 컨트롤러 환경 변수 `AGW_PROXY_IMAGE_REGISTRY`·`AGW_PROXY_IMAGE_REPOSITORY`·`AGW_PROXY_IMAGE_TAG` 로 넘어간다. (3절 렌더링 결과)
- [근거] `controller.image` 와 `proxy` 절은 AddonConfigDefinition 에서 빠져 있어 AddonConfig 로 바꿀 수 없다. 레지스트리를 옮기려면 애드온 저장소 쪽에서 바꾸고, 옮길 때 다이제스트와 위 두 경로를 지키라고 적는다. (Release considerations, Add-on Reference)
- [근거] 두 이미지 모두 Linux AMD64 바이너리뿐이다. Windows·ARM64 이미지는 없다. (Release considerations)
- [근거] 에어갭에서 이미지를 옮겨도 LLM API·IdP 같은 외부 의존은 따로 닿게 해야 한다. (같은 문서) [추론] 이 애드온의 쓰임새상 프록시 네임스페이스에서 외부 모델 엔드포인트로 나가는 egress 가 가장 먼저 막히는 곳이 된다.

### 2.5 네임스페이스·Pod Security·권한

- [근거] AddonConfigDefinition 에는 GPU·OBI 애드온과 달리 `Namespace` 객체나 PSA 라벨이 없고, 차트 렌더링 결과에도 `Namespace` 가 없다. 차트는 설치 네임스페이스에 `LimitRange ns-limit-range`(기본 요청 128m/256Mi, 한도 없음)를 만든다. (3절, `acd.yaml`·`r.yaml`)
- [근거] Broadcom 의 PSA 문서는 VKr 1.26 이상에서 시스템이 아닌 네임스페이스의 기본을 `enforce: restricted` 로 적는다. (Configure PSA for VKr 1.25 and Later, 9.0) PSA 수준은 루트 [`../podsecurity_admission.md`](../podsecurity_admission.md)에 있다.
- [근거] 렌더링한 컨트롤러 Pod 는 Pod 수준 `seccompProfile: RuntimeDefault`, 컨테이너 수준 `allowPrivilegeEscalation: false`·`readOnlyRootFilesystem: true`·`runAsNonRoot: true`·`capabilities.drop: [ALL]` 을 갖는다. 삭제 훅 Job 도 같은 항목을 갖는다. hostPath·hostNetwork 는 없다. (3절) [추론] 그래서 컨트롤러와 정리 Job 은 restricted 네임스페이스에서도 뜬다.
- [근거] 업스트림 v1.3.1 차트의 기본 `podSecurityContext` 는 `{}` 이고 컨테이너 자원 한도도 없다. VKS 차트는 seccomp `RuntimeDefault` 와 한도 1 CPU/512Mi 를 기본값으로 넣었고, ACD 는 `podSecurityContext` 를 그 값 하나로만, `securityContext` 를 `{}` 로만 허용한다. (values diff, Add-on Reference) [추론] 업스트림 차트를 그대로 restricted 네임스페이스에 깔면 seccomp 가 없어 컨트롤러 Pod 가 거절된다.
- [근거] 컨트롤러가 만드는 **프록시** 컨테이너는 non-root·읽기 전용 루트·권한 상승 금지·ALL 제거를 갖지만 seccomp 프로필을 설정하지 않는다. Restricted 를 강제하는 네임스페이스는 프록시 Pod 를 거절하니, `AgentgatewayParameters` 로 `seccompProfile: RuntimeDefault` 를 넣으라고 문서가 적는다. (Create an application gateway)
- [근거] 컨트롤러 ClusterRole 은 클러스터 전체 `secrets`·`serviceaccounts` 에 create·delete·get·list·patch·watch 를 가진다. 이 규칙은 업스트림 차트와 같고, VKS 차트는 삭제 훅용 ClusterRole(정해진 CRD 세 개 이름에 get·delete, 세 리소스에 list·delete)을 더했을 뿐이다. (3절 ClusterRole diff) [추론] 컨트롤러가 Gateway 마다 프록시 ServiceAccount·xDS 인증 자료를 만들기 때문으로 보이지만, 실제로 어느 코드가 어떤 Secret 을 쓰는지는 소스로 확인하지 않았다. `discoveryNamespaceSelectors` 로 감시 범위를 좁혀도 RBAC 는 그대로 클러스터 전체다.
- [근거] `controller.priorityClassName` 기본은 `vmware-system-important` 다. `system-cluster-critical`·`system-node-critical` 을 고르면 차트가 그 클래스 범위의 ResourceQuota 를 설치 네임스페이스에 만든다. (Add-on Reference, `templates/resourcequota.yaml`)
- [근거] 컨트롤러 Pod 에는 `kubernetes.io/os: linux` 필수 nodeAffinity 가 사용자 affinity 에 AND 로 붙는다. 아키텍처 조건은 붙지 않는다. (VKS `templates/deployment.yaml` diff) [추론] 이미지가 AMD64 뿐이니 ARM64 노드가 섞인 클러스터에서는 문서 예시처럼 `nodeSelector` 에 `kubernetes.io/arch: amd64` 를 직접 넣어야 한다. 프록시에도 같은 것을 `AgentgatewayParameters` 로 따로 넣는다.

### 2.6 values 검증: helm 단계에서 이미 막힌다

- [근거] VKS 차트에는 `values.schema.json` 이 있어 `controler.replicaCount`(오타)는 `additional properties 'controler' not allowed`, `controller.replicaCount=7` 은 `maximum: got 7, want 5` 로 렌더링이 실패한다. ACD 스키마도 맨 위와 주요 객체에 `additionalProperties: false` 를 16곳 둔다. (3절)
- [근거] 문서는 AddonConfig 검증이 비동기로 돌고 `status.fieldErrors`·`ValidConfig=True`·`observedGeneration` 으로 결과를 보라고 적는다. 「중첩 객체」로 표시된 필드(`controller.service`·`affinity`·`monitoring.*` 등)는 스키마가 모르는 키를 받아들이고 차트는 아는 키만 읽는다. (Add-on Reference)
- [근거] 요청이 한도보다 크면 개별 값이 스키마를 통과해도 차트의 `resources-guard.yaml` 이 `requests.memory (1Gi) exceeds limits.memory (512Mi); raise the limit too` 로 렌더링을 멈춘다. (3절, Add-on Reference) [근거] 프록시 쪽은 이런 가드가 없고, 요청만 한도보다 크게 주면 쿠버네티스가 Pod 를 거절해 ReplicaSet 에 `FailedCreate` 가 남는다고 문서가 적는다. (Create an application gateway) 이 거절은 API 서버의 컨테이너 자원 검증(요청 ≤ 한도)에서 온다. ([Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/))
- [근거] 비밀번호·토큰·개인 키를 AddonConfig 값에 넣지 말라고 적는다. 값은 Supervisor 에서 읽을 수 있고, 클러스터에는 `<클러스터>-agentgateway-values` Secret 으로 렌더링된다. (Add-on Reference, `acd.yaml` 의 `templateOutputResources`) LLM API 키 같은 백엔드 자격 증명은 애플리케이션 API 의 Secret 참조로 넣는다.

### 2.7 CRD·업그레이드·삭제

- [근거] CRD 세 개는 차트의 `crds/` 디렉터리에 들어 있다. 업그레이드 때는 Add-on 관리가 기존 `agentgateway.dev` CRD 정의를 대상 판의 것으로 바꾼다고 문서가 적는다. 업그레이드 전에 AddonConfig·AddonInstall 과 Gateway·Route·Parameters·Backend·Policy 를 백업하라고 한다. (Configure, upgrade, and remove Agentgateway) [추론] helm 자체는 `crds/` 를 업그레이드 때 건드리지 않으니, 이 교체는 Add-on 관리가 따로 해 주는 일이다. 업스트림을 helm 으로 직접 올릴 때와 다르다(5절).
- [근거] 판 업그레이드는 `AddonInstall.spec.releaseFilter.ref.name` 을 새 AddonRelease 이름으로 patch 한다. `releaseFilter` 가 없으면 Add-on 관리가 가장 새로운 호환 판을 고른다. VCF CLI 의 `--addon-release-name`·`--version`·`--values-config-file` 은 함께 쓸 수 없고, `--values-config-file` 은 값 전체를 그 파일로 바꾼다. (같은 문서, kubectl 설치 문서)
- [근거] `helmOptions.targetNamespace` 는 설치 후 바꾸지 않는다. 네임스페이스 이동은 별도 이전 작업이다. (같은 문서, Add-on Reference)
- [근거] 삭제하면 `pre-delete` 훅 Job `agentgateway-crd-cleanup` 이 클러스터 전체의 `AgentgatewayBackend`·`AgentgatewayParameters`·`AgentgatewayPolicy` 를 지우고 이어서 CRD 를 지운다. 훅은 최대 12분(`activeDeadlineSeconds: 720`) 걸릴 수 있고, 실패하면 Job·ServiceAccount·ClusterRole·ClusterRoleBinding 을 남기며 finalizer 는 지우지 않는다. (같은 문서, 3절 렌더링)
- [근거] 삭제는 Gateway·Route·그 프록시 워크로드를 지우지 않는다. Gateway API CRD 도 공유 의존이라 남는다. 먼저 Gateway 를 지우거나 옮기고, 프록시 Deployment·Service 가 사라진 것을 본 뒤 AddonInstall 을 지우라고 적는다. (같은 문서) [추론] 순서를 거꾸로 하면 컨트롤러 없이 프록시만 남아 마지막으로 받은 xDS 설정으로 계속 돌거나, Parameters 가 지워진 Gateway 가 고아로 남는다. 어느 쪽인지는 클러스터에서 보지 않았다.
- [근거] Gateway 이름이 63자를 넘으면 컨트롤러가 프록시는 만들지만 이후 조정마다 잘못된 라벨 셀렉터 오류로 실패하고, Gateway 상태(주소 포함)가 갱신되지 않을 수 있다. (Release considerations, Known issues)

### 2.8 관측

- [근거] 컨트롤러는 9092 `/metrics`, 프록시는 15020 `/metrics` 로 지표를 낸다. `monitoring.enabled` 는 이 리스너를 켜고 끄지 않고, 켜면 ServiceMonitor 두 개와 Grafana 대시보드 ConfigMap 을 만든다. Prometheus Operator CRD 가 없으면 생성이 실패한다. (Verify Agentgateway metrics endpoints, 3절 렌더링: `monitoring.enabled=true` 에서 ServiceMonitor 2·ConfigMap 1 추가)
- [근거] 프록시 ServiceMonitor 는 `metrics` 라는 이름의 포트를 가진 Service 를 고르는데, 기본 프록시 Service 는 리스너 포트만 내므로 대상이 하나도 잡히지 않는다. 프록시 Pod 에는 `prometheus.io/scrape`·`port`·`path` 어노테이션이 있어 어노테이션 기반 수집은 된다. (같은 문서) [추론] 05절 Prometheus 애드온의 어노테이션 수집 설정을 쓰거나 PodMonitor 를 따로 만드는 편이 빠르다.
- [근거] 리스너 포트 15000·15020·15021 은 프록시가 쓴다. (Create an application gateway)

---

## 3. 클러스터 없이 확인하는 법 (렌더링)

> 도구: helm v4.3.2. 모두 공개 경로에서 익명으로 받는다. 클러스터·자격 증명이 필요 없다.

```bash
REG=projects.packages.broadcom.com/vsphere/supervisor/vks-standard-packages/3.8.0-20261118
mkdir -p /tmp/agw && cd /tmp/agw

# VKS 차트
helm pull oci://$REG/vks-addons-helm/agentgateway --version 1.3.1-789 --untar -d vks

# 업스트림 차트와 CRD 차트 (비교용)
helm pull oci://cr.agentgateway.dev/charts/agentgateway --version v1.3.1 --untar -d up
helm pull oci://cr.agentgateway.dev/charts/agentgateway-crds --version v1.3.1 --untar -d upcrd
diff -rq up/agentgateway vks/agentgateway     # crds/, crd-cleanup·ns-limit-range·resourcequota·resources-guard, values.schema.json 이 VKS 에만
diff upcrd/agentgateway-crds/templates/agentgateway.dev_agentgatewaypolicies.yaml \
     vks/agentgateway/crds/agentgateway.dev_agentgatewaypolicies.yaml | head   # maxLength: 32 추가

# AddonConfigDefinition: Chart.yaml 어노테이션에 gzip+base64 로 들어 있다
grep "addon-config-definition" vks/agentgateway/Chart.yaml | awk '{print $2}' | base64 -d | gunzip > acd.yaml
grep -n "kind: Namespace" acd.yaml; echo "Namespace 없음 rc=$?"
grep -c "additionalProperties: false" acd.yaml   # 16
grep kubernetes-version-constraint vks/agentgateway/Chart.yaml   # '>=1.36.0'

# 기본 렌더링 (global.imageRegistry 는 Add-on 관리가 채운다고 보고 저장소 경로를 넣었다)
helm template c1-agentgateway vks/agentgateway -n vmware-vks-agentgateway-system \
  --kube-version 1.37.0 --set global.imageRegistry=$REG > r.yaml
grep "^kind:" r.yaml | sort | uniq -c        # ClusterRole 2, ClusterRoleBinding 2, Deployment, Job, LimitRange, Service, ServiceAccount 2
grep -E "seccomp|runAsNonRoot|readOnlyRoot|AGW_PROXY_IMAGE" r.yaml

# 업스트림과 보안·한도 비교
helm template c1-agentgateway up/agentgateway -n agentgateway-system > u.yaml
grep -c seccomp u.yaml                        # 0

# 막히는 입력
helm template x vks/agentgateway -n n; echo rc=$?                                    # global.imageRegistry must be set
helm template x vks/agentgateway -n n --set global.imageRegistry=$REG --set controler.replicaCount=2   # additional properties
helm template x vks/agentgateway -n n --set global.imageRegistry=$REG --set controller.replicaCount=7  # maximum 5
helm template x vks/agentgateway -n n --set global.imageRegistry=$REG --set resources.requests.memory=1Gi  # resources-guard

# 모니터링 켰을 때 더해지는 것
helm template x vks/agentgateway -n n --set global.imageRegistry=$REG --set monitoring.enabled=true | grep "^kind:" | sort | uniq -c
```

[근거] 위 명령의 결과가 1·2절의 출처다. 기본 렌더링은 554줄이었다. `--kube-version 1.33.0` 으로도 렌더링은 성공한다. [추론] 1.36 미만을 막는 것은 차트가 아니라 `kubernetes-version-constraint` 어노테이션을 읽는 Add-on 관리다.

[추론] ACD 스키마 검증은 helm 의 `values.schema.json` 과 별개다. 두 스키마가 같은 키를 같은 방식으로 막는지는 `acd.yaml` 의 `spec.schema.openAPIV3Schema` 를 꺼내 JSON Schema 검사기로 AddonConfig `spec.values` 를 돌려 봐야 안다. 실제 `status.fieldErrors` 모양은 클러스터에서만 볼 수 있다.

---

## 4. 실습

> 아래 YAML 은 문서 예시를 이 절의 표기로 옮긴 것이다. `<클러스터>`·`<네임스페이스>` 는 자기 환경 값으로 바꾼다. 클러스터에서 돌려 보지는 않았다.

### 4.1 설치 (Supervisor 컨텍스트)

```bash
# 판 고르기: 첫 열 NAME 을 적어 둔다
kubectl get addonreleases -n vmware-system-vks-public | grep agentgateway
kubectl get cluster <클러스터> -n <네임스페이스> --show-labels
```

```yaml
# agentgateway-addonconfig.yaml — 이름은 반드시 <클러스터>-agentgateway
apiVersion: addons.kubernetes.vmware.com/v1alpha1
kind: AddonConfig
metadata:
  name: <클러스터>-agentgateway
  namespace: <네임스페이스>
  labels:
    addon.kubernetes.vmware.com/addon-namespace: <네임스페이스>
spec:
  values:
    helmOptions:
      targetNamespace: vmware-vks-agentgateway-system
    helmValues:
      controller:
        replicaCount: 1
        logLevel: info
      nodeSelector:
        kubernetes.io/os: linux
        kubernetes.io/arch: amd64
      inferenceExtension:
        enabled: false
      monitoring:
        enabled: false
---
# agentgateway-addoninstall.yaml
apiVersion: addons.kubernetes.vmware.com/v1alpha1
kind: AddonInstall
metadata:
  name: agentgateway-<클러스터>
  namespace: <네임스페이스>
spec:
  addonRef:
    name: agentgateway
  crossNamespaceSelection: Blocked
  releaseFilter:
    ref:
      name: <AddonRelease 이름>
      namespace: vmware-system-vks-public
  clusters:
    - selector:
        matchLabels:
          cluster.x-k8s.io/cluster-name: <클러스터>
```

```bash
kubectl apply -f agentgateway-addonconfig.yaml -f agentgateway-addoninstall.yaml
kubectl get addonconfig <클러스터>-agentgateway -n <네임스페이스> -o yaml   # fieldErrors 없음, ValidConfig=True, observedGeneration == generation
kubectl get clusteraddon <클러스터>-agentgateway -n <네임스페이스> -o yaml  # releaseRef 가 고른 판, Ready=True
```

VCF CLI 로는 `vcf addon available get agentgateway -v <판> -o agentgateway-values.yaml` 로 값 파일을 만들고 `vcf addon install create agentgateway --cluster-name <클러스터> -n <네임스페이스> --addon-release-name <AddonRelease 이름> --values-config-file agentgateway-values.yaml -y` 로 깐다. 이름이 같은 AddonInstall·AddonConfig 가 만들어진다. [근거] (Install Agentgateway by using VCF CLI)

### 4.2 확인 (워크로드 클러스터 컨텍스트)

```bash
kubectl -n vmware-vks-agentgateway-system rollout status deployment/agentgateway --timeout=5m
kubectl get crd agentgatewaybackends.agentgateway.dev agentgatewayparameters.agentgateway.dev agentgatewaypolicies.agentgateway.dev
kubectl get gatewayclass agentgateway -o jsonpath='{.spec.controllerName}{" "}{.status.conditions[?(@.type=="Accepted")].status}{"\n"}'
# 기대: agentgateway.dev/agentgateway True

# Gateway API 판 (2.2)
kubectl get crd gateways.gateway.networking.k8s.io \
  -o jsonpath='{.metadata.annotations.gateway\.networking\.k8s\.io/bundle-version} {.metadata.annotations.gateway\.networking\.k8s\.io/channel}{"\n"}'

# 설치 네임스페이스 PSA 라벨 (2.5) — 애드온이 붙이지 않으므로 클러스터 기본을 따른다
kubectl get ns vmware-vks-agentgateway-system --show-labels
```

[근거] Deployment 이름 `agentgateway` 는 문서 예시 값이다. `nameOverride`·`fullnameOverride` 를 줬으면 바뀐다. (kubectl 설치 문서) [근거] 이 절의 렌더링에서는 Deployment·Service 이름이 릴리스 이름 `c1-agentgateway` 를 따랐다(3절). [추론] 그러니, 실제 이름은 HelmRelease 이름에 따라 달라질 수 있다. 막히면 `kubectl -n vmware-vks-agentgateway-system get deploy` 로 먼저 본다.

### 4.3 컨트롤러 복제 수 바꾸기

```bash
kubectl edit addonconfig <클러스터>-agentgateway -n <네임스페이스>   # spec.values.helmValues.controller.replicaCount: 2
# 워크로드 클러스터
kubectl -n vmware-vks-agentgateway-system get deployment agentgateway
```

[근거] 이것은 컨트롤러만 늘린다. 리더 하나만 조정 지표를 낸다. (Configure…, Verify metrics) 프록시를 늘리는 것은 4.4 의 `AgentgatewayParameters.spec.deployment.spec.replicas` 다.

### 4.4 애플리케이션 게이트웨이 (워크로드 클러스터 컨텍스트)

`applications` 네임스페이스에 `backend` Service(8080)가 있다고 둔다.

```yaml
# application-gateway.yaml
apiVersion: agentgateway.dev/v1alpha1
kind: AgentgatewayParameters
metadata:
  name: application-proxy
  namespace: applications
spec:
  deployment:
    spec:
      replicas: 1
      template:
        spec:
          nodeSelector:
            kubernetes.io/os: linux
            kubernetes.io/arch: amd64
          securityContext:
            seccompProfile:
              type: RuntimeDefault        # 없으면 restricted 네임스페이스에서 프록시 Pod 거절
  resources:                              # 요청을 올리면 한도도 같이 (2.6)
    requests:
      memory: 256Mi
    limits:
      memory: 1Gi
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: application-gateway               # 63자 이하
  namespace: applications
spec:
  gatewayClassName: agentgateway
  infrastructure:
    parametersRef:                         # Gateway API 1.5.1+ standard
      group: agentgateway.dev
      kind: AgentgatewayParameters
      name: application-proxy
  listeners:
    - name: http
      port: 8080                           # 15000·15020·15021 은 쓰지 않는다
      protocol: HTTP
      allowedRoutes:
        namespaces:
          from: Same
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: application-route
  namespace: applications
spec:
  parentRefs:
    - name: application-gateway
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: backend
          port: 8080
```

[근거] Parameters·Gateway·HTTPRoute 는 문서 예시 그대로다. `spec.resources` 블록은 같은 문서의 「Set proxy resource requests and limits」 절 예시를 합친 것이다. (Create an application gateway)

```bash
kubectl apply -f application-gateway.yaml
kubectl -n applications get gateway application-gateway -o yaml     # Accepted=True, Programmed=True
kubectl -n applications get httproute application-route -o yaml     # Accepted=True, ResolvedRefs=True
kubectl -n applications get deploy,pods,svc -l gateway.networking.k8s.io/gateway-name=application-gateway
# Service 는 LoadBalancer, 리스너 포트 8080 하나

GATEWAY_ADDRESS=$(kubectl -n applications get gateway application-gateway -o jsonpath='{.status.addresses[0].value}')
curl --fail "http://${GATEWAY_ADDRESS}:8080/"
# 주소에 닿지 않으면
kubectl -n applications port-forward service/application-gateway 18080:8080 --address=127.0.0.1

# 프록시 Pod 가 안 보이면
kubectl -n applications describe replicaset -l gateway.networking.k8s.io/gateway-name=application-gateway   # FailedCreate
```

[근거] Programmed=True 여도 프록시 Pod 가 아직 준비되지 않았을 수 있으니 Pod 를 따로 보라고 적는다. (같은 문서) LLM·MCP 백엔드(`AgentgatewayBackend`)와 인증·속도 제한 정책(`AgentgatewayPolicy`)은 이 문서 세트에 예시가 없고 업스트림 문서로 미룬다. [추론] 그 예시를 쓸 때는 업스트림 문서의 판 선택기를 1.3 으로 맞추고, 4.2 의 `kubectl explain` 으로 필드가 있는지 확인한다.

### 4.5 지표 확인

```bash
kubectl -n vmware-vks-agentgateway-system port-forward pod/<컨트롤러 Pod> 19092:9092 --address=127.0.0.1
curl -s http://127.0.0.1:19092/metrics | grep -E "agentgateway_controller_reconciliations_total|agentgateway_xds_auth_rq_total" | head
kubectl -n applications port-forward pod/<프록시 Pod> 19020:15020 --address=127.0.0.1
curl -s http://127.0.0.1:19020/metrics | head
```

[근거] 포트·지표 이름은 Verify Agentgateway metrics endpoints 문서 값이다.

### 4.6 지우기

```bash
# 워크로드 클러스터: Gateway 먼저
kubectl delete -f application-gateway.yaml
kubectl -n applications get deploy,svc -l gateway.networking.k8s.io/gateway-name=application-gateway   # 비어야 함
# Supervisor
kubectl delete addoninstall agentgateway-<클러스터> -n <네임스페이스> --wait=true
kubectl wait --for=delete clusteraddon/<클러스터>-agentgateway -n <네임스페이스> --timeout=15m
kubectl delete addonconfig <클러스터>-agentgateway -n <네임스페이스> --ignore-not-found
# 실패하면 워크로드 클러스터에서
kubectl -n vmware-vks-agentgateway-system logs job/agentgateway-crd-cleanup
```

---

## 5. 업스트림 설치와 다른 점

이 애드온은 루트 `k8s-addon.sh`(오픈소스 15종 Helm 설치)에 없다. 업스트림은 `agentgateway-crds` 와 `agentgateway` 두 차트를 `oci://cr.agentgateway.dev/charts` 에서 따로 깐다.

| 항목 | 업스트림 v1.3.1 차트 | VKS 애드온 1.3.1-789 | 등급 |
|---|---|---|---|
| CRD | 별도 차트 `agentgateway-crds` | 같은 차트 `crds/` 에 합침, duration 필드 `maxLength: 32` 추가 | [근거] diff |
| 이미지 | `cr.agentgateway.dev/controller:v1.3.1`, 레지스트리·태그 바꿀 수 있음 | 저장소 접두어 + 다이제스트 고정, AddonConfig 로 못 바꿈 | [근거] values diff, ACD |
| 레지스트리 비었을 때 | 기본 `cr.agentgateway.dev` | 렌더링 실패 | [근거] 3절 |
| 컨트롤러 seccomp | 없음(`podSecurityContext: {}`) | `RuntimeDefault` 고정 | [근거] values diff |
| 컨트롤러 자원 한도 | 없음 | 1 CPU / 512Mi, 요청 > 한도면 렌더링 실패 | [근거] values diff, `resources-guard.yaml` |
| PriorityClass | 비어 있음 | `vmware-system-important` | [근거] values diff |
| 노드 조건 | 사용자 affinity 그대로 | `kubernetes.io/os: linux` 필수 조건을 AND | [근거] deployment diff |
| 설치 네임스페이스 LimitRange | 없음 | 기본 요청 128m/256Mi | [근거] `ns-limit-range.yaml` |
| values 스키마 | 없음 | `values.schema.json` + ACD, 오타·범위 거부 | [근거] 3절 |
| `extraEnv`·`extraVolumes`·`extraVolumeMounts` | 자유 | `{}`·`[]` 만 허용 | [근거] Add-on Reference |
| 삭제 | CRD·커스텀 리소스 남김(helm 기본) | pre-delete 훅이 커스텀 리소스·CRD 삭제 | [근거] `crd-cleanup.yaml`, 문서 |
| CRD 업그레이드 | helm 은 `crds/` 를 올리지 않음, CRD 차트를 따로 올림 | Add-on 관리가 대상 판 CRD 로 교체 | [근거] 문서 / [추론] helm 동작 |
| 판 | 2026-12-01 기준 v1.8.0 까지 | 1.3.1 기반 | [근거] releases |
| 클러스터 RBAC | 컨트롤러 ClusterRole | 같음 + 삭제 훅 ClusterRole | [근거] 3절 |

[추론] 업스트림 v1.4~v1.8 사이의 기능·CRD 변경을 이 절에서 따라가지 않았다. 업스트림 문서의 최신 예시가 1.3.1 CRD 에 맞지 않을 수 있다는 것만 기억한다.

---

## 6. 흔한 실수

1. **AddonConfig 로 프록시를 늘리려 한다.** [근거] `controller.replicaCount`·`resources` 는 컨트롤러만 바꾼다(2.3). 트래픽이 늘면 `AgentgatewayParameters.spec.deployment.spec.replicas` 를 바꾼다.
2. **restricted 네임스페이스에 Gateway 를 만들고 Programmed=True 만 본다.** [근거] 프록시에 seccomp 가 없어 Pod 가 거절되고, Gateway 는 Programmed 여도 Pod 가 없을 수 있다(2.5, 4.4). `AgentgatewayParameters` 에 `RuntimeDefault` 를 넣고 ReplicaSet 이벤트를 본다.
3. **프록시 요청만 올린다.** [근거] 기본 한도 512Mi 보다 큰 요청만 주면 Pod 가 `FailedCreate` 로 거절된다(2.6). 요청과 한도를 같이 준다.
4. **사설 레지스트리 pull secret 을 컨트롤러에만 준다.** [근거] `imagePullSecrets` 는 설치 네임스페이스에서만 풀리고 프록시에는 안 간다. 프록시는 Gateway 네임스페이스의 Secret 을 `AgentgatewayParameters` 의 `spec.deployment.spec.template.spec.imagePullSecrets` 오버레이로 준다(2.3, 4.4). [근거] 1.3.1 Parameters CRD 의 `spec` 최상위에는 `imagePullSecrets` 키가 없고 `deployment`·`resources`·`service` 등만 있다.
5. **ARM64 노드가 섞인 클러스터에서 arch 조건을 빠뜨린다.** [근거] 이미지가 AMD64 뿐이고 차트가 붙이는 필수 조건은 OS 뿐이다(2.4, 2.5). 컨트롤러와 프록시 양쪽에 `kubernetes.io/arch: amd64` 를 준다.
6. **AddonInstall 을 먼저 지운다.** [근거] 커스텀 리소스와 CRD 는 사라지지만 Gateway·Route·프록시는 남는다(2.7). Gateway 부터 지우고 프록시가 사라진 걸 확인한다.
7. **`monitoring.enabled: true` 로 프록시 지표가 수집된다고 본다.** [근거] 기본 프록시 Service 에 `metrics` 포트가 없어 ServiceMonitor 대상이 0개다(2.8). 어노테이션 수집이나 PodMonitor 를 쓴다.
8. **Gateway 이름을 길게 짓는다.** [근거] 63자를 넘으면 처음엔 프록시가 뜨지만 이후 조정이 계속 실패하고 주소가 갱신되지 않을 수 있다(2.7).
9. **LLM API 키를 AddonConfig 나 values 파일에 넣는다.** [근거] 값은 Supervisor 에서 읽을 수 있고 클러스터에 values Secret 으로 내려간다(2.6). 백엔드 자격 증명은 애플리케이션 리소스의 Secret 참조로 준다.
10. **`releaseFilter` 를 빼고 깐다.** [근거] 그러면 Add-on 관리가 가장 새로운 호환 판을 고른다(2.7). 판을 통제하려면 `ref.name` 을 적는다.

---

## 7. 확인 문제

1. 팀원이 AddonConfig 의 `controller.replicaCount` 를 3 으로 올리고 `resources.limits.memory` 를 2Gi 로 바꿨는데, LLM 요청이 몰릴 때 응답이 여전히 느리고 프록시 Pod 는 하나뿐이다. 무엇을 잘못 짚었고 무엇을 바꿔야 하나?
2. VKr 1.37 클러스터의 `applications` 네임스페이스(PSA 기본 restricted)에 문서 예시에서 `AgentgatewayParameters` 를 빼고 Gateway·HTTPRoute 만 만들었다. Gateway 는 Accepted·Programmed 인데 curl 이 연결되지 않는다. 어디를 보면 원인이 나오고, 원인은 무엇인가?
3. 클러스터를 정리하려고 `kubectl delete addoninstall agentgateway-<클러스터>` 를 먼저 실행했다. 무엇이 지워지고 무엇이 남는가? 정해진 순서는?

<details><summary>답</summary>

1. AddonConfig 값은 컨트롤러(설정을 계산해 xDS 로 내려 주는 쪽)만 바꾼다. 요청을 받는 것은 Gateway 마다 만들어진 프록시이고, 그 복제 수·자원은 Gateway 네임스페이스의 `AgentgatewayParameters` 의 `spec.deployment.spec.replicas` 와 `spec.resources` 로 준다. 컨트롤러 복제를 늘려도 조정은 리더 하나가 한다.
2. `kubectl -n applications describe replicaset -l gateway.networking.k8s.io/gateway-name=<게이트웨이>` 에서 `FailedCreate` 이벤트를 본다. 컨트롤러가 만드는 프록시 컨테이너는 non-root·ALL 제거 등은 갖지만 seccomp 프로필이 없어 PSA restricted 가 Pod 생성을 거절한다. Gateway 의 Programmed 는 프록시 Pod 준비를 뜻하지 않는다. `AgentgatewayParameters` 로 `seccompProfile: RuntimeDefault` 를 넣고 `infrastructure.parametersRef` 로 잇는다(Gateway API 1.5.1 이상).
3. pre-delete 훅 Job 이 클러스터 전체의 `AgentgatewayBackend`·`AgentgatewayParameters`·`AgentgatewayPolicy` 와 그 CRD 를 지우고, 이어서 컨트롤러가 지워진다. Gateway·HTTPRoute·이미 만들어진 프록시 Deployment·Service 와 Gateway API CRD 는 남는다. 순서는 Gateway·Route 를 먼저 지우거나 옮기고, 프록시 Deployment·Service 가 사라진 것을 확인한 뒤 AddonInstall 을 지우고 ClusterAddon 삭제를 기다린 다음 AddonConfig 를 지운다.

</details>

---

## 출처 (모두 2026-12-01 확인)

Broadcom TechDocs (모두 Last Updated November 25, 2026):

- 9.1 VKS Add-ons Release Notes: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/release-notes/vks-addons-release-notes.html>
- Install Agentgateway: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x-install-agentgateway.html>
- Install Agentgateway by using VCF CLI: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x-install-agentgateway-install-agentgateway-addon-using-vcf-cli.html>
- Install Agentgateway by using kubectl: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x-install-agentgateway-install-agentgateway-addon-using-kubectl.html>
- Agentgateway installation scope: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x-install-agentgateway-agentgateway-installation-scope.html>
- Configure, upgrade, and remove Agentgateway: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x-install-agentgateway-manage-agentgateway.html>
- Create an application gateway with Agentgateway: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x-install-agentgateway-create-an-agentgateway.html>
- Release considerations for Agentgateway: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x-install-agentgateway-agentgateway-release-considerations.html>
- Verify Agentgateway metrics endpoints: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x-install-agentgateway-verify-agentgateway-metrics.html>
- Agentgateway add-on reference: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-standard-package-reference-agentgateway-package-reference.html>
- Configure PSA for VKr 1.25 and Later (9.0): <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-0/managing-vsphere-kuberenetes-service-clusters-and-workloads/managing-security-for-tkg-service-clusters/configure-psa-for-tkr-1-25-and-later.html>

업스트림:

- agentgateway 문서: <https://agentgateway.dev/docs/>
- agentgateway v1.3.1 릴리스: <https://github.com/agentgateway/agentgateway/releases/tag/v1.3.1>
- agentgateway 릴리스 목록(최신 판 확인): <https://github.com/agentgateway/agentgateway/releases>
- 쿠버네티스 자원 요청·한도: <https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/>

렌더링에 쓴 것:

- 차트: `projects.packages.broadcom.com/vsphere/supervisor/vks-standard-packages/3.8.0-20261118/vks-addons-helm/agentgateway` `1.3.1-789`, 업스트림 `oci://cr.agentgateway.dev/charts/agentgateway`·`agentgateway-crds` `v1.3.1`
- 도구: helm v4.3.2
