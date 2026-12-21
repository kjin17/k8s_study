# 26. OpenTelemetry Operator

> 커리큘럼: [CURRICULUM.md](CURRICULUM.md) · 앞 절: [25. Tekton Operator](25-tekton-operator.md) · 다음 절: [27. OpenTelemetry eBPF Instrumentation](27-opentelemetry-ebpf-instrumentation.md) · 작성 2026-11-29
> 등급: **[근거]** 출처에 그대로 있는 것, **[추론]** 여러 출처를 엮어 직접 내린 결론.
> 기준 판: VKS Add-ons `3.8.0+20261118` (9.1 VKS Add-ons Release Notes, 2026-11-29 확인, 페이지 표기 Last Updated November 25, 2026, 이 날 기준 가장 높은 판). 판 호환은 이 문서에서 정리하지 않는다. [공식 호환 매트릭스](https://interopmatrix.broadcom.com/)와 릴리스 노트를 직접 볼 것.

OpenTelemetry Operator 는 `OpenTelemetryCollector`·`Instrumentation`·`TargetAllocator` 자원을 받아 Collector 를 띄우고, 애플리케이션 Pod 에 계측 에이전트를 끼워 넣는 오퍼레이터다. 24절 ESO·25절 Tekton 과 같은 **Helm add-on** 이라 설치 틀(Supervisor `AddonInstall` → 클러스터의 helm-controller `HelmRelease`)은 같고, 이 절은 그 위에서 이 애드온만 다른 점을 본다.

이 절에서 먼저 잡을 것은 여섯 가지다.

1. **애드온은 오퍼레이터·CRD·웹훅만 깐다.** Collector 도, 저장소도, 화면도 없다. `OpenTelemetryCollector` 는 사용자가 만든다(1절, 4.2).
2. **cert-manager 와 helm-controller 가 먼저 있어야 한다.** 차트가 웹훅 인증서용 `Issuer`·`Certificate` 를 렌더링한다(2.2).
3. **계측 이미지를 비워 두면 업스트림 ghcr.io 이미지로 떨어진다.** VKS 는 계측 이미지를 주지 않고, 오퍼레이터 소스의 기본값은 `ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-*` 다. VKS 빌드는 판 변수가 비어 그 태그가 ghcr.io 에 없는 `0.0.0` 이 될 것으로 보여, 인터넷이 되는 클러스터에서도 주입된 Pod 가 이미지를 못 받는다(추론, 2.4, 6절 1번).
4. **Pod 주입 웹훅은 `failurePolicy: Ignore` 다.** 오퍼레이터가 죽어 있으면 Pod 는 계측 없이 조용히 뜬다(2.5, 6절 3번).
5. **values 오타는 이번엔 조용히 넘어가지 않는다.** 25절 Tekton 과 달리 차트에 `values.schema.json` 이 있고 맨 위가 `additionalProperties: false` 라 helm 렌더링이 실패한다(2.3, 6절 6번).
6. **애드온 삭제는 Collector·Instrumentation 자원까지 지운다.** CRD 가 차트 템플릿 안에 있다(2.6).

[근거] 이 절의 렌더링 결과는 공개 레지스트리 `…/3.8.0-20261118/vks-addons-helm/otel-operator` 의 차트 `0.122.0+vmware.1-vks.1` 과 그 `Chart.yaml` 어노테이션(AddonConfigDefinition), 업스트림 `open-telemetry/opentelemetry-helm-charts` 의 `opentelemetry-operator` 0.122.0 차트를 익명으로 받아 helm v4.3.2 로 렌더링·비교한 것이다(3절). 클러스터 실측은 하지 않았다.

---

## 1. 무엇을 하는가

```mermaid
flowchart TB
  subgraph SUP["Supervisor (vSphere Namespace)"]
    AI["AddonInstall otel-operator-<클러스터>"]
    AC["AddonConfig <클러스터>-otel-operator\n(선택)"]
  end
  subgraph WC["워크로드 클러스터"]
    HR["HelmRelease\nvmware-system-helm"]
    subgraph OPNS["vmware-vks-otel-operator (애드온이 까는 것)"]
      OP["otel-operator Deployment\n+ 웹훅 Service + Certificate"]
    end
    COL["OpenTelemetryCollector\n(사용자가 만든다)"]
    INS["Instrumentation\n(사용자가 만든다)"]
    APP["앱 Pod\n주입 어노테이션"]
  end
  BE["관측 백엔드\n(애드온에 없음)"]
  AI --> HR --> OP
  AC --> HR
  OP -->|"Deployment·DaemonSet·\nStatefulSet·Sidecar"| COL
  OP -->|"mpod 웹훅: init 컨테이너·환경변수 주입"| APP
  INS -.-> OP
  APP -->|"OTLP 4317/4318"| COL --> BE
```

- [근거] 릴리스 노트는 이 애드온을 「Helm based add-on」으로 소개하고, 오퍼레이터와 구성 요소 판을 0.158.0 으로 적는다. 주요 기능은 세 가지다. CRD(`OpenTelemetryCollector`·`TargetAllocator`·`Instrumentation`) 자동 설치, Collector 를 Deployment·DaemonSet·StatefulSet·Sidecar 로 띄우기, 네임스페이스·Pod 어노테이션으로 여러 언어 자동 계측 주입. (9.1 VKS Add-ons Release Notes, 3.8.0+20261118 What's New)
- [근거] 소개 문서는 「애드온에 텔레메트리 저장소나 시각화는 없다. Collector 와 에이전트가 사용자의 관측 백엔드로 내보내게 설정하라」고 적고, eBPF 계측(OBI)은 별도 애드온이라고 적는다. (Installing and using the OpenTelemetry add-on)
- [추론] 그래서 이 애드온 하나로는 지표·트레이스를 볼 곳이 없다. 같은 저장소의 05절 [Prometheus](05-prometheus.md)로 지표를 받거나, 바깥 백엔드로 OTLP 를 내보내는 구성을 함께 정해야 한다. 관측 일반론은 루트 [`../k8s-logging-monitoring/`](../k8s-logging-monitoring/README.md) 에 있다.

### 판과 지원 등급 (3.8.0+20261118 기준)

| 항목 | 값 | 근거 |
|---|---|---|
| 애드온 판 | `0.122.0+vmware.1-vks.1` (한 판, 이 판에서 처음 들어옴) | 릴리스 노트 What's New 🆕 |
| 차트 `appVersion` | `0.158.0+vmware.1` | 차트 `Chart.yaml` |
| 지원 등급 | Product | 릴리스 노트 지원 표 |
| VKr 지원 | 표의 다섯 칸(1.37~1.33) 모두 Yes | 릴리스 노트 지원 표 |
| 요구 VKS | 3.8 이상 | 설치 문서 Before You Begin |
| 업스트림 차트 | opentelemetry-operator 0.122.0 | 릴리스 노트의 업스트림 링크 |

---

## 2. VKS 에서 어떻게 들어가는가

### 2.1 설치 틀: 24·25절과 같다

[근거] 선행 조건은 VKS 3.8 이상 클러스터, cert-manager 애드온, helm-controller 애드온, `otel-operator` 를 제공하는 Supervisor 쪽 AddonRepository 다. 설치는 VCF CLI 또는 kubectl 두 길이 있다. (Install the OpenTelemetry Operator add-on)

[근거] kubectl 길은 Supervisor 에 `AddonConfig`(선택)와 `AddonInstall` 을 만들고, `clusteraddon <클러스터>-otel-operator` 의 READY 를 본다. `AddonConfig` 이름은 반드시 `<cluster-name>-otel-operator` 다. 설정 반영 주기는 10분이다. (Install ... using kubectl)

저장소·Add-on Management 자체는 [00절](00-repository-and-install-paths.md), helm-controller 는 [13절](13-helm-controller.md), cert-manager 는 [01절](01-cert-manager.md)을 본다. Carvel 기반 레거시 경로(PackageInstall)는 이 애드온에 없다. [근거] 설치 문서가 VCF CLI·kubectl(AddonInstall) 두 길만 든다.

### 2.2 차트가 만드는 것

[근거] 기본 values 로 `helm template`(네임스페이스 `vmware-vks-otel-operator`, `--kube-version 1.37.0`)을 돌리면 아래가 나온다. `Pod` 3개는 `templates/tests/` 의 helm test 훅이라 설치 때는 만들지 않는다.

| kind | 개수 | 메모 |
|---|---|---|
| CustomResourceDefinition | 4 | `templates/` 안에 있다(`crds.create: true`) |
| Deployment | 1 | 오퍼레이터 `manager` 컨테이너 하나 |
| Service | 2 | 지표(8443)·웹훅(443→9443) |
| MutatingWebhookConfiguration | 1 | 웹훅 3개 |
| ValidatingWebhookConfiguration | 1 | 웹훅 4개 |
| Issuer · Certificate | 1 · 1 | cert-manager 자체 서명 Issuer, `cert-manager.io/inject-ca-from` 어노테이션 |
| LimitRange | 1 | **VKS 가 더한 것**, 2.3 |
| ClusterRole · ClusterRoleBinding · Role · RoleBinding · ServiceAccount | 2 · 1 · 1 · 1 · 1 | |

[근거] 레퍼런스 문서도 「웹훅 인증서는 기존 cert-manager 설치로 발급한다」고 적는다. (OpenTelemetry Operator add-on reference, Installed Components)

### 2.3 values: 업스트림 차트와 다른 기본값

[근거] 두 차트를 `diff -rq` 로 비교하면 바뀐 곳은 `Chart.yaml`·`values.yaml`·`values.schema.json`·`templates/deployment.yaml`·`templates/_helpers.tpl` 이고, VKS 쪽에만 `templates/limitrange.yaml` 과 `examples/` 가 있다.

| 키 | 업스트림 0.122.0 | VKS `0.122.0+vmware.1-vks.1` |
|---|---|---|
| `global.imageRegistry` | 없음 | `""` (시스템이 채운다, ACD 가 사용자 값을 막음) |
| `manager.image` | `ghcr.io/…/opentelemetry-operator`, 태그는 appVersion | `containers/opentelemetry-operator/otel-operator:v0.158.0_vmware.1@sha256:b0e6…` |
| `manager.collectorImage` | `ghcr.io/…/opentelemetry-collector-k8s:0.158.0` | `containers/opentelemetry-operator/otelcol-k8s:v0.158.0_vmware.1@sha256:c057…` |
| `manager.targetAllocatorImage` | 비어 있음(플래그를 안 넘김) | `containers/opentelemetry-operator/target-allocator:v0.158.0_vmware.1@sha256:af08…` |
| `manager.resources` | `{}` | requests `cpu: 50m`, `memory: 64Mi`, `ephemeral-storage: 50Mi`, limits 없음 |
| `priorityClassName` | `""` | `vmware-system-observability` (VKr 1.34 미만이면 템플릿이 지운다) |
| `nsLimitRange` | 없음 | `defaultRequests: {cpu: 100m, memory: 128Mi}`, limits 비움 |
| `manager.autoInstrumentationImage.*` | 모두 `""` | 모두 `""` (같음) |
| `manager.autoInstrumentation.go.enabled` | `false` | `false` (같음) |

- [근거] `deployment.yaml` 은 `semverCompare "<1.34-0" .Capabilities.KubeVersion.Version` 이고 값이 `vmware-system-observability` 일 때 `priorityClassName` 을 지운다. `--kube-version 1.33.0` 렌더링엔 이 줄이 없고 1.37.0 렌더링엔 있다. [추론] VKr 1.33 클러스터에는 그 PriorityClass 가 없다고 보고 넣은 보호 장치로 읽힌다. 실제 클러스터에 그 PriorityClass 가 있는지는 확인하지 않았다.
- [근거] `limitrange.yaml` 은 오퍼레이터 네임스페이스에 Container 기본 요청 `100m`·`128Mi` 를 건다. [추론] 같은 네임스페이스에 Collector 를 두면 resources 를 안 적은 컨테이너가 이 값을 받는다. 4.2 처럼 Collector 는 따로 네임스페이스를 쓰는 편이 낫다.
- [근거] 이미지 경로는 `containers/…` 로 레지스트리가 빠져 있고 `_helpers.tpl` 이 `global.imageRegistry` 를 앞에 붙인다. ACD 의 `global` 은 `additionalProperties: false` 에 「global is managed by the system. User-specified values are not allowed.」다.

**values 오타와 ACD** — [근거] VKS 차트의 `values.schema.json` 은 맨 위가 `additionalProperties: false` 다. `--set replicaCont=2` 는 `additional properties 'replicaCont' not allowed`, `--set manager.autoInstrumentationImage.java.repostory=foo` 는 `at '/manager/autoInstrumentationImage/java': additional properties 'repostory' not allowed` 로 helm 이 rc=1 로 끝난다. ACD 쪽은 `helmValues` 가 `x-kubernetes-preserve-unknown-fields: true` 이고, 맨 위에는 `additionalProperties` 가 없으며 `manager` 아래는 `additionalProperties: false` 다. [추론] 그래서 `manager` 아래 오타는 Supervisor 의 `AddonConfig` `status.fieldErrors` 에서, 맨 위 오타는 ACD 를 지나 워크로드 클러스터의 `HelmRelease` 실패로 드러날 것이다. 실측은 하지 않았다.

**`namespaceOverride` 와 `extraObjects`** — [근거] 레퍼런스 문서는 두 키를 「downstream add-on 에서 허용하지 않는다」고 적는다. `extraObjects` 는 「Helm 배포 중 임의 스크립트를 돌리는 자원을 넣을 수 있어 보안 위험」이 이유다. ACD 의 `namespaceOverride` 는 `enum: [""]` 로 막혀 있다. 하지만 받은 ACD 822줄에 `extraObjects` 라는 낱말은 없고, 차트의 `templates/extramanifests.yaml` 은 업스트림과 같아서 `--set-json 'extraObjects=[…ConfigMap zz…]'` 로 렌더링하면 ConfigMap `zz` 가 나온다. [추론] `extraObjects` 를 막는 곳이 있다면 차트·ACD 밖(Add-on Manager 쪽 검사)이다. 이 판에서 실제로 거부되는지는 클러스터에서 확인해야 한다(후속).

### 2.4 자동 계측 이미지: 비우면 어디로 가나

[근거] 레퍼런스 문서는 「이 애드온은 기본 계측 이미지를 주지 않는다. 오퍼레이터 전체 기본값(`AddonConfig` 의 `manager.autoInstrumentationImage.<언어>`)이나 자원별 `Instrumentation.spec.<언어>.image` 로 맞는 이미지를 넣어라. 자원별 값이 이긴다」고 적는다. 언어 키는 `java`·`nodejs`·`python`·`dotnet`·`go`·`apacheHttpd`·`nginx` 다. (add-on reference, Image Settings)

[근거] 차트는 `repository` 와 `tag` 가 **둘 다** 있을 때만 `--auto-instrumentation-<언어>-image` 플래그를 넘긴다(`deployment.yaml` 82~104행). 플래그가 없으면 오퍼레이터 v0.158.0 의 기본값이 쓰인다. 그 기본값은 `ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-java:<판>` 꼴이다(`internal/config/config.go` 206~209행). 업스트림 공식 빌드라면 판은 `versions.txt` 의 `autoinstrumentation-java=2.30.0`, `nodejs=0.78.0`, `python=0.64b0`, `dotnet=1.16.0`, `apache-httpd=1.0.4`, `nginx=1.0.4` 다.

[근거] 그런데 이 판들은 빌드 때 `-X` 링커 플래그로 `internal/version` 변수에 들어간다. VKS 이미지의 `manager` 바이너리에는 `0.158.0`·`0.64b0`·`0.78.0` 문자열이 하나도 없고, `2.30.0`·`1.16.0`·`1.0.4` 도 업스트림 ghcr v0.158.0 바이너리보다 한 줄씩 적다(두 바이너리 `grep -ac` 대조, 2026-12-20). 업스트림 `internal/version/main.go` 는 변수가 비면 판 대신 `"0.0.0"` 을 돌려준다(83~161행). ghcr.io 에는 `autoinstrumentation-java:0.0.0`·`autoinstrumentation-dotnet:0.0.0` 태그가 없다(매니페스트 조회 404, 2026-12-21).

[추론] 그래서 VKS 빌드의 기본 계측 이미지는 `…/autoinstrumentation-java:2.30.0` 이 아니라 `…/autoinstrumentation-java:0.0.0` 이 될 것으로 보인다(실행해 확인하지는 않았다). 「기본 이미지를 주지 않는다」는 말은 「계측이 꺼져 있다」가 아니라 「비워 두면 없는 태그를 가리킨다」는 뜻으로 읽어야 한다. 인터넷이 막힌 클러스터는 물론, **인터넷이 되는 클러스터에서도** 주입된 init 컨테이너가 `ImagePullBackOff` 로 멈출 것이다. 한쪽만 적어도(예: `repository` 만) 플래그가 안 넘어가니 같은 일이 난다.

[근거] 2026-12-18 갱신된 「Configure auto-instrumentation」은 이미지를 AddonConfig 기본값이나 `Instrumentation.spec.<언어>.image` 로 주는 것을 Before You Begin(전제 조건)에 적는다. 문서의 `Instrumentation` 예시에는 `image` 칸이 없다(AddonConfig 쪽을 쓰는 구성). [추론] 예시만 붙이고 AddonConfig 를 건너뛰면 위 경우가 된다.

[추론] 이미지 없이 만든 `Instrumentation` 에는 웹훅이 그 기본값(`…:0.0.0`)을 `spec.<언어>.image` 에 써 넣는다(`internal/webhook/instrumentation_webhook.go` 71~72·177행). 나중에 AddonConfig 로 이미지를 주고 오퍼레이터가 다시 뜨면 자동 업그레이드가 이 값을 새 기본값으로 바꾼다. 단 **같은 ghcr 저장소로 판만** 주면 Java(2.0.0)·.NET(1.3.0) 은 `(0.0.0, 새 판]` 구간의 호환 안 되는 판에 걸려 바꾸기가 막히고 `status.upgradeBlockedVersions` 에 경고만 남는다(`internal/instrumentation/upgrade/upgrade.go` 112~173행, `internal/version/unupgradable.go` 44~46·71~83행). 사내 레지스트리처럼 저장소가 다르면 막히지 않는다.

**언어별 기본 켜짐** — [근거] 오퍼레이터 기본값은 Java·Node.js·Python·.NET·Apache HTTPD·멀티 계측이 `true`, Go·Nginx 가 `false` 다(`config.go` 188~195행). 차트는 Go 만 `manager.autoInstrumentation.go.enabled` 로 켜는 길을 주고, Nginx 는 값 키가 없다. 끄고 켜는 플래그 이름은 `--enable-nginx-instrumentation`·`--enable-go-instrumentation` 이다(`internal/config/cli.go` 33·35행). `manager.extraArgs: ["--enable-nginx-instrumentation=true"]` 로 렌더링하면 Deployment 인자에 그 줄이 들어간다(helm v4.3.2, rc=0).
[근거] 레퍼런스 문서는 Go 계측을 「기본으로 꺼져 있고, Pod 에 특권 사이드카를 넣어 보안 위험이라 권하지 않는다」고 적는다.

### 2.5 웹훅과 Pod Security

| 웹훅 | 대상 | failurePolicy |
|---|---|---|
| `minstrumentation.kb.io` | Instrumentation 기본값 채우기 | Fail |
| `mopentelemetrycollectorbeta.kb.io` | Collector 기본값 채우기 | Fail |
| `mpod.kb.io` | **Pod 생성 때 계측 주입** | **Ignore** |
| `vinstrumentationcreateupdate.kb.io` · `vopentelemetrycollectorcreateupdatebeta.kb.io` | 만들기·고치기 검증 | Fail |
| `vinstrumentationdelete.kb.io` · `vopentelemetrycollectordeletebeta.kb.io` | 지우기 검증 | Ignore |

- [근거] 위 표는 1.37.0 렌더링 결과 그대로다. 두 설정 모두 `namespaceSelector`·`objectSelector` 가 없다.
- [추론] `mpod` 가 Ignore 라 오퍼레이터가 내려가 있는 동안 만든 Pod 는 계측 없이 뜨고, 경고도 남지 않는다. 오퍼레이터가 돌아와도 이미 뜬 Pod 는 그대로다. 레퍼런스 문서도 「어노테이션을 단 뒤 Pod 를 만들거나 다시 시작하라」고 적는다.
- [근거] 오퍼레이터 Pod 는 Pod 수준 `runAsNonRoot: true`·`runAsUser: 65532`·`fsGroup: 65532`, 컨테이너 수준 `allowPrivilegeEscalation: false`·`capabilities.drop: [ALL]`·`runAsNonRoot: true`·`seccompProfile: RuntimeDefault`, `hostNetwork: false` 다. 이는 Pod Security Standards restricted 조건을 채운다.
- [근거] VKS 릴리스 v1.26 이상으로 만든 클러스터는 비시스템 네임스페이스(`kube-system`·`tkg-system`·`vmware-system-cloud-provider` 제외)의 기본이 enforce restricted 다([13절](13-helm-controller.md) 「PSA」 단락이 인용한 VKS 9.0 문서). [추론] 오퍼레이터 자체는 기본 PSA 를 통과한다. 걸리는 곳은 사용자가 만드는 자원이다. 레퍼런스 문서의 `filelog`·`hostmetrics` Collector 예시는 `hostPath` 를 쓰므로 그 네임스페이스에 `pod-security.kubernetes.io/enforce: privileged` 를 달라고 직접 적는다.
- [근거] Kubernetes 승인 단계는 변형(mutating) 웹훅 뒤에 검증 단계가 돈다(Admission Controllers 문서). [추론] 그래서 PSA 는 **주입이 끝난 Pod** 를 본다. 계측 init 컨테이너가 restricted 를 어기면 앱 Pod 생성 자체가 거부된다. 설치 문서의 `Instrumentation` 예시가 `initContainerSecurityContext` 를 restricted 꼴로 적어 두는 까닭으로 읽힌다(4.3).
- [근거] 레퍼런스 문서는 Policy Bundle 이 `Deny` 모드면 오퍼레이터 네임스페이스가 `vmware-vks` 접두사를 써야 하고, 다른 이름을 쓰려면 Policy Bundle 면제 목록에 넣으라고 적는다. 23절 [Policy Bundle](23-policy-bundle.md) 참고.

### 2.6 CRD 와 삭제

[근거] CRD 4개는 `crds.create: true` 로 `templates/` 에서 렌더링되고, `helm.sh/resource-policy: keep` 어노테이션은 렌더링 결과 어디에도 없다.
[추론] helm 은 `crds/` 디렉터리가 아닌 템플릿 CRD 를 릴리스 자원으로 다루므로, 애드온을 지우면 CRD 가 지워지고 그 CRD 의 `OpenTelemetryCollector`·`Instrumentation` 자원도 함께 사라진다. 판 바꾸기는 지웠다 다시 까는 대신 `AddonInstall` 의 `releaseFilter` 로 한다(24·25절과 같은 결론).

[추론] 직접 설치한 업스트림 오퍼레이터에서 이 애드온으로 갈아탈 때 `OpenTelemetryCollector` 를 상태째 넘기면 조심한다. VKS 빌드는 자기 Collector 판을 `0.0.0` 으로 알고(2.4 의 `-X` 누락), `status.version` 에 `0.1xx.0` 이 남은 Collector 는 upgrade 분기에서 고칠 것 없이 1초 재큐만 돌며 본 조정(매니페스트 반영)에 못 갈 수 있다(`pkg/collector/upgrade/upgrade.go` 44~51·102~116행, `internal/controllers/opentelemetrycollector_controller.go` 319~325행). 상태 값은 비었을 때만 채워지므로 스스로 풀리지 않는다. 새로 만드는 Collector 는 해당 없다. 코드 읽기로만 본 것이니 넘기기 전에 시험 클러스터에서 조정 로그를 확인한다.

---

## 3. 클러스터 없이 확인하는 법 (렌더링)

> 도구: helm v4.3.2. 모두 공개 경로에서 익명으로 받는다. 클러스터·자격 증명이 필요 없다.

```bash
REG=projects.packages.broadcom.com/vsphere/supervisor/vks-standard-packages/3.8.0-20261118/vks-addons-helm
mkdir -p /tmp/otel && cd /tmp/otel

# VKS 차트 (레지스트리 태그는 + 를 _ 로 바꿔 저장하지만 --version 엔 + 로 적는다)
helm pull oci://$REG/otel-operator --version 0.122.0+vmware.1-vks.1 --untar -d vks

# 업스트림 차트 (비교용)
helm repo add otel https://open-telemetry.github.io/opentelemetry-helm-charts
helm pull otel/opentelemetry-operator --version 0.122.0 --untar -d up
diff -rq up/opentelemetry-operator vks/otel-operator

# AddonConfigDefinition: Chart.yaml 어노테이션에 gzip+base64 로 들어 있다
grep "addon-config-definition" vks/otel-operator/Chart.yaml | awk '{print $2}' | base64 -d | gunzip > acd.yaml

# 렌더링: 판 경계(1.34)를 넘나들며 비교
for v in 1.37.0 1.33.0; do
  helm template c1-otel-operator vks/otel-operator -n vmware-vks-otel-operator --kube-version $v > r$v.yaml
done
grep -c 'priorityClassName: "vmware-system-observability"' r1.37.0.yaml r1.33.0.yaml   # 1 과 0
grep "^kind:" r1.37.0.yaml | sort | uniq -c

# 계측 이미지 플래그가 언제 생기는지
cat > v.yaml <<'EOF'
manager:
  autoInstrumentationImage:
    java:
      repository: registry.example.internal/otel/autoinstrumentation-java
      tag: "2.30.0"
EOF
helm template x vks/otel-operator -n vmware-vks-otel-operator -f v.yaml | grep auto-instrumentation-java-image

# 오타가 막히는지
helm template x vks/otel-operator --set replicaCont=2; echo rc=$?   # rc=1
```

[근거] 위 명령의 결과가 2.2~2.6 표의 출처다. `registry.example.internal` 은 예시 이름이다.

---

## 4. 실습

> 아래 `<…>` 는 자리표시다. Supervisor 컨텍스트와 워크로드 클러스터 컨텍스트를 헷갈리지 않게 `--context` 를 매번 적는다(설치 문서와 같은 방식).

### 4.1 설치: 계측 이미지를 사내 레지스트리로 고정 (Supervisor 컨텍스트)

계측을 쓸 거라면 설치 **전에** AddonConfig 를 만든다. 쓰는 언어만 적는다.

```yaml
# operator-addonconfig.yaml
apiVersion: addons.kubernetes.vmware.com/v1alpha1
kind: AddonConfig
metadata:
  name: <cluster-name>-otel-operator        # 이 이름이어야 한다
  namespace: <supervisor-namespace>
  labels:
    addon.kubernetes.vmware.com/addon-namespace: <supervisor-namespace>
spec:
  clusterName: <cluster-name>
  values:
    helmOptions:
      targetNamespace: vmware-vks-otel-operator   # 기본값. Policy Bundle Deny 면 vmware-vks 접두사 유지
    helmValues:
      manager:
        autoInstrumentationImage:
          java:
            repository: <사내-레지스트리>/otel/autoinstrumentation-java
            tag: "2.30.0"                    # repository 와 tag 를 둘 다 적어야 플래그가 넘어간다
```

```yaml
# operator-addoninstall.yaml
apiVersion: addons.kubernetes.vmware.com/v1alpha1
kind: AddonInstall
metadata:
  name: otel-operator-<cluster-name>
  namespace: <supervisor-namespace>
spec:
  releaseFilter:
    ref:
      name: <addon-release-name>            # kubectl get addonreleases -n vmware-system-vks-public 의 NAME
      namespace: vmware-system-vks-public
  addonRef:
    name: otel-operator
  clusters:
    - selector:
        matchLabels:
          cluster.x-k8s.io/cluster-name: <cluster-name>
```

```bash
kubectl --context=<supervisor> get addonreleases -n vmware-system-vks-public
kubectl --context=<supervisor> apply -f operator-addonconfig.yaml
kubectl --context=<supervisor> apply -f operator-addoninstall.yaml
kubectl --context=<supervisor> get clusteraddon <cluster-name>-otel-operator -n <supervisor-namespace>
kubectl --context=<supervisor> get addonconfig <cluster-name>-otel-operator -n <supervisor-namespace> \
  -o jsonpath='{.status.fieldErrors}{"\n"}'
```

[근거] 매니페스트 꼴과 명령은 kubectl 설치 문서를 따랐다. 자리표시 `<사내-레지스트리>` 와 태그 `2.30.0`(업스트림 v0.158.0 의 `versions.txt` 값)은 이 절이 고른 예시다.

### 4.2 Collector 하나 띄우기 (워크로드 클러스터 컨텍스트)

오퍼레이터 네임스페이스(LimitRange 가 있다, 2.3)가 아닌 곳에 둔다. 기본 PSA(restricted)를 통과하도록 `securityContext` 를 적는다.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: otel-collectors
---
apiVersion: opentelemetry.io/v1beta1
kind: OpenTelemetryCollector
metadata:
  name: simplest
  namespace: otel-collectors
spec:
  mode: deployment
  replicas: 1
  securityContext:
    allowPrivilegeEscalation: false
    capabilities:
      drop: [ALL]
    runAsNonRoot: true
    seccompProfile:
      type: RuntimeDefault
  resources:
    requests: {cpu: 100m, memory: 128Mi}
    limits:   {cpu: 500m, memory: 512Mi}
  config:
    receivers:
      otlp:
        protocols:
          grpc: {endpoint: 0.0.0.0:4317}
          http: {endpoint: 0.0.0.0:4318}
    processors:
      memory_limiter: {check_interval: 1s, limit_percentage: 75, spike_limit_percentage: 15}
      batch: {}
    exporters:
      debug: {verbosity: detailed}
    service:
      pipelines:
        traces:  {receivers: [otlp], processors: [memory_limiter, batch], exporters: [debug]}
        metrics: {receivers: [otlp], processors: [memory_limiter, batch], exporters: [debug]}
        logs:    {receivers: [otlp], processors: [memory_limiter, batch], exporters: [debug]}
```

- [근거] 위 Collector 는 「Configure the OpenTelemetry Collector」 문서의 `simplest` 예시에서 `health_check` 확장만 뺀 것이다. 그 문서는 `otelcol-k8s` 배포판 매니페스트에 있는 구성 요소만 쓸 수 있다고 적는다.
- [근거] `image` 를 안 적으면 오퍼레이터의 `--collector-image`(2.3 표의 VKS `otelcol-k8s` 이미지)가 쓰인다. 플래그 설명이 「CustomResource 에 이미지가 없을 때 쓰는 기본 Collector 이미지」다(`cli.go` 41행).

### 4.3 앱 하나 계측하기

```yaml
apiVersion: opentelemetry.io/v1alpha1
kind: Instrumentation
metadata:
  name: java-inst
  namespace: <application-ns>
spec:
  exporter:
    endpoint: http://simplest-collector.otel-collectors.svc:4317
  propagators: [tracecontext, baggage]
  sampler:
    type: parentbased_traceidratio
    argument: "0.25"
  initContainerSecurityContext:        # restricted 네임스페이스에서 init 컨테이너가 거부되지 않게
    allowPrivilegeEscalation: false
    capabilities: {drop: [ALL]}
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 1000
    seccompProfile: {type: RuntimeDefault}
  java:
    env:
      - name: OTEL_EXPORTER_OTLP_PROTOCOL
        value: grpc
```

앱 Deployment 의 **Pod 템플릿** 어노테이션에 `instrumentation.opentelemetry.io/inject-java: "java-inst"` 를 달고(같은 네임스페이스면 이름만, 다르면 `<ns>/<이름>`) 롤아웃을 다시 한다.

```bash
kubectl --context=<workload-cluster> -n <application-ns> rollout restart deploy/<app>
kubectl --context=<workload-cluster> -n <application-ns> get pod -l app=<app> \
  -o jsonpath='{range .items[*]}{.metadata.name}{"  init="}{.spec.initContainers[*].name}{"  img="}{.spec.initContainers[*].image}{"\n"}{end}'
```

- [근거] Instrumentation 예시와 `initContainerSecurityContext`·어노테이션 꼴은 「Configure auto-instrumentation」 문서를 줄인 것이다. 문서는 주입 때 init 컨테이너·환경변수·공유 볼륨이 붙는다고 적는다.
- [추론] 마지막 명령의 `img=` 가 `ghcr.io/...` 로 나오면 4.1 의 이미지 고정이 안 먹은 것이다(2.4).

### 4.4 확인 명령 모음

```bash
# Supervisor
kubectl --context=<supervisor> describe clusteraddon <cluster-name>-otel-operator -n <supervisor-namespace>

# 워크로드 클러스터
kubectl --context=<workload-cluster> get helmrelease <cluster-name>-otel-operator -n vmware-system-helm \
  -o jsonpath='{.spec.targetNamespace}{"\n"}'
kubectl --context=<workload-cluster> get deploy,pods,svc,endpointslices,certificates,limitrange \
  -n vmware-vks-otel-operator -l app.kubernetes.io/name=otel-operator
kubectl --context=<workload-cluster> get deploy -n vmware-vks-otel-operator \
  -l app.kubernetes.io/name=otel-operator -o jsonpath='{.items[0].spec.template.spec.containers[0].args}' | tr ',' '\n'
kubectl --context=<workload-cluster> get crd opentelemetrycollectors.opentelemetry.io instrumentations.opentelemetry.io
kubectl --context=<workload-cluster> get mutatingwebhookconfiguration -o yaml | grep -B2 -A1 "name: mpod.kb.io"
```

[추론] Deployment 이름은 Helm 릴리스 이름을 따른다. 릴리스 이름에 `otel-operator` 가 들어 있으면 릴리스 이름 그대로, 아니면 `<릴리스>-otel-operator` 다(`_helpers.tpl` 의 fullname, 릴리스 이름 `c1-otel-operator` 렌더링 → Deployment `c1-otel-operator`). 설치 문서의 `deployment/otel-operator` 가 안 맞으면 위처럼 라벨로 찾는다. 문서도 「name override 가 있으면 Deployment 이름을 맞춰라」고 적는다.

---

## 5. 업스트림 설치와 다른 점

[근거] 루트 [`../k8s-addon.sh`](../k8s-addon.sh)에는 OpenTelemetry 가 없다(`grep -i "otel\|opentelemetry"` 0줄). 업스트림 설치는 `helm install` 로 `open-telemetry/opentelemetry-operator` 차트를 쓴다.

| 항목 | 업스트림 차트 0.122.0 | VKS Helm add-on |
|---|---|---|
| 설치 주체 | 사용자 `helm install` | Supervisor AddonInstall → helm-controller |
| 이미지 | ghcr.io, 태그 | VKS 레지스트리, 다이제스트 고정, `global.imageRegistry` 는 시스템 몫 |
| Target Allocator 이미지 | 플래그 없음(오퍼레이터 기본 ghcr.io) | VKS 이미지로 플래그 고정 |
| 계측 이미지 | 오퍼레이터 기본 ghcr.io | 같은 ghcr.io 저장소지만 태그가 `0.0.0` 이 될 것으로 보임(추론, 2.4). VKS 는 대신 주지 않는다 |
| 오퍼레이터 requests | 없음 | 50m·64Mi·50Mi |
| PriorityClass | 없음 | `vmware-system-observability`(1.34 이상) |
| 네임스페이스 LimitRange | 없음 | 100m·128Mi 기본 요청 |
| 네임스페이스 바꾸기 | `namespaceOverride` 또는 `-n` | `helmOptions.targetNamespace` 만 |
| 값 검증 | 차트 스키마 | 차트 스키마 + ACD(`manager` 아래는 모르는 키 거부) |
| 웹훅 인증서 | cert-manager 또는 자동 생성 선택 | cert-manager 전제(선행 조건) |

---

## 6. 흔한 실수

1. **계측 이미지를 비워 둔다(인터넷이 되는 클러스터도).** [근거] VKS 는 계측 이미지를 주지 않고, 문서는 이미지 지정을 전제 조건으로 둔다(2.4). [추론] VKS 빌드의 기본 태그는 ghcr.io 에 없는 `0.0.0` 이 될 것으로 보여, 주입된 Pod 가 `ImagePullBackOff` 로 멈춘다. AddonConfig 나 `Instrumentation.spec.<언어>.image` 로 이미지를 준다.
2. **`repository` 만 적고 `tag` 를 빠뜨린다.** [근거] 차트는 둘 다 있을 때만 플래그를 넘긴다(`deployment.yaml` 82~104행). 하나만 적으면 값이 없는 것과 같다.
3. **오퍼레이터가 내려간 동안 배포하고 계측이 붙었다고 믿는다.** [근거] `mpod.kb.io` 는 `failurePolicy: Ignore` 다(2.5). [추론] 그 사이 뜬 Pod 는 계측 없이 남는다. 4.3 의 init 컨테이너 확인을 배포 점검에 넣는다.
4. **어노테이션을 Deployment `metadata` 에 단다.** [근거] 주입은 Pod 생성 때 Pod 어노테이션을 본다(설치 문서 「Instrument the Application Pod」). Pod 템플릿에 달고 롤아웃한다.
5. **Collector 를 오퍼레이터 네임스페이스에 둔다.** [근거] 그 네임스페이스엔 VKS 가 더한 LimitRange 가 있고, Policy Bundle 면제도 그 네임스페이스 기준이다(2.3, 2.5). [추론] 자원 요청이 뜻하지 않게 붙고, 애드온 수명 주기와 섞인다.
6. **values 오타가 무시될 거라 생각하고 넘어간다.** [근거] 25절과 달리 이 차트는 맨 위부터 모르는 키를 거부한다(2.3). [추론] AddonConfig 를 고친 뒤 10분 반영 주기가 지나도 바뀌지 않으면 `status.fieldErrors` 와 `HelmRelease` 상태부터 본다.
7. **filelog·hostmetrics 예시를 기본 네임스페이스에 그대로 넣는다.** [근거] `hostPath` 를 쓰므로 문서가 직접 `enforce: privileged` 라벨을 요구한다(2.5). 기본 restricted 네임스페이스에선 DaemonSet Pod 가 거부된다.
8. **Go·Nginx 계측이 기본으로 될 거라 본다.** [근거] 둘 다 오퍼레이터 기본 `false` 다. Nginx 는 `manager.extraArgs` 로 켜야 하고, Go 는 특권 사이드카라 문서가 권하지 않는다(2.4).
9. **애드온을 지웠다 다시 깔아 판을 바꾼다.** [추론] CRD 가 템플릿 소유라 Collector·Instrumentation 자원이 모두 사라진다(2.6). `releaseFilter` 로 바꾼다.
10. **이미지 없이 만든 Instrumentation 을 두고, 나중에 같은 ghcr 저장소로 판만 준다.** [추론] CR 에 `…:0.0.0` 이 박힌 뒤라 Java·.NET 은 자동 교체가 막히고 경고만 남는다(2.4). `Instrumentation.spec.<언어>.image` 를 직접 고치거나 다시 만든다.
11. **업스트림 오퍼레이터가 만든 Collector 를 상태째 넘긴다.** [추론] `status.version` 때문에 재큐만 돌고 설정 변경이 반영되지 않을 수 있다(2.6). 시험 클러스터에서 먼저 확인한다.

---

## 7. 확인 문제

1. 인터넷이 막힌 VKS 클러스터에 기본값으로 이 애드온을 깔고 Java 앱에 `inject-java` 어노테이션을 달았더니 앱 Pod 가 뜨지 않는다. 무엇이 일어났고, 어디에 무엇을 넣어야 하나?
2. 오퍼레이터를 업그레이드하는 10분 사이에 배포한 앱만 트레이스가 없다. 왜 오류가 하나도 안 났고, 어떻게 찾아내나?
3. 노드 컨테이너 로그를 모으는 `filelog` Collector 를 새 네임스페이스에 만들었는데 DaemonSet Pod 가 하나도 안 생긴다. 무엇이 막았고, 무엇을 바꿔야 하나?

<details><summary>답</summary>

1. 계측 이미지를 안 줬으니 차트가 `--auto-instrumentation-java-image` 플래그를 넘기지 않았고, 오퍼레이터 기본값이 init 컨테이너에 들어가 이미지를 못 받는다. VKS 빌드에선 그 기본값이 `ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-java:0.0.0` 이 될 것으로 보이고(추론, 2.4), 그 태그는 ghcr.io 에도 없어 인터넷이 되는 클러스터에서도 같은 일이 난다. Supervisor 의 `AddonConfig <cluster-name>-otel-operator` 에 `helmValues.manager.autoInstrumentationImage.java.repository` 와 `tag` 를 **둘 다** 넣거나, `Instrumentation.spec.java.image` 에 사내 이미지 전체 주소를 넣는다. 그 뒤 앱을 다시 롤아웃한다.
2. Pod 주입 웹훅 `mpod.kb.io` 가 `failurePolicy: Ignore` 라, 오퍼레이터가 응답하지 않으면 API 서버가 주입 없이 Pod 를 통과시킨다. 앱 Pod 의 `spec.initContainers` 에 계측 init 컨테이너가 있는지 보면 찾을 수 있고, 오퍼레이터가 돌아온 뒤 그 앱을 다시 롤아웃하면 붙는다.
3. VKS 기본 PSA 가 비시스템 네임스페이스에 restricted 를 걸고, `filelog` 예시는 `/var/log/pods` `hostPath` 와 root 실행을 쓰므로 거부된다. 문서대로 그 네임스페이스에 `pod-security.kubernetes.io/enforce: privileged` 라벨을 달고, Policy Bundle 이 Deny 모드면 그 네임스페이스를 면제 목록에도 넣는다.

</details>

---

## 출처 (모두 2026-11-29 확인)

Broadcom TechDocs (모두 Last Updated November 25, 2026):

- 9.1 VKS Add-ons Release Notes: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/release-notes/vks-addons-release-notes.html>
- Installing and using the OpenTelemetry add-on: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x-install-and-use-opentelemetry.html>
- Install the OpenTelemetry Operator add-on: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x-install-and-use-opentelemetry-install-opentelemetry-operator.html>
- Install ... using kubectl: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x-install-and-use-opentelemetry-install-opentelemetry-operator-install-opentelemetry-operator-addon-using-kubectl.html>
- Configure the OpenTelemetry Collector: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x-install-and-use-opentelemetry-using-opentelemetry-configure-opentelemetry-collector.html>
- Configure auto-instrumentation: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x-install-and-use-opentelemetry-using-opentelemetry-configure-opentelemetry-instrumentation.html>
- OpenTelemetry Operator add-on reference: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-standard-package-reference-opentelemetry-operator-package-reference.html>

업스트림·Kubernetes:

- 차트 릴리스 opentelemetry-operator-0.122.0: <https://github.com/open-telemetry/opentelemetry-helm-charts/releases/tag/opentelemetry-operator-0.122.0>
- 오퍼레이터 v0.158.0 기본 설정: <https://github.com/open-telemetry/opentelemetry-operator/blob/v0.158.0/internal/config/config.go>
- 오퍼레이터 v0.158.0 플래그: <https://github.com/open-telemetry/opentelemetry-operator/blob/v0.158.0/internal/config/cli.go>
- 오퍼레이터 v0.158.0 판 목록: <https://github.com/open-telemetry/opentelemetry-operator/blob/v0.158.0/versions.txt>
- 오퍼레이터 v0.158.0 판 변수(비면 0.0.0): <https://github.com/open-telemetry/opentelemetry-operator/blob/v0.158.0/internal/version/main.go>
- 오퍼레이터 v0.158.0 계측 이미지 자동 업그레이드·차단 판: <https://github.com/open-telemetry/opentelemetry-operator/blob/v0.158.0/internal/instrumentation/upgrade/upgrade.go>
- 오퍼레이터 v0.158.0 Collector 업그레이드 분기: <https://github.com/open-telemetry/opentelemetry-operator/blob/v0.158.0/pkg/collector/upgrade/upgrade.go>
- Kubernetes Admission Controllers(변형 뒤 검증 순서): <https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/>

렌더링에 쓴 것:

- 차트: `projects.packages.broadcom.com/vsphere/supervisor/vks-standard-packages/3.8.0-20261118/vks-addons-helm/otel-operator` `0.122.0+vmware.1-vks.1`, 업스트림 `open-telemetry/opentelemetry-operator` 0.122.0
- 도구: helm v4.3.2
- 2026-12-20·21 덧붙임(2.4·2.6·6절 10·11번·7절 답 1): VKS `otel-operator` 이미지 `manager` 와 업스트림 ghcr v0.158.0 `manager` 의 판 문자열 대조, ghcr 매니페스트 조회, 위 업스트림 코드 읽기. Configure auto-instrumentation·add-on reference 는 Last Updated December 18, 2026 판으로 다시 읽음. 실행(클러스터 주입·업그레이드) 확인은 하지 않았다.
