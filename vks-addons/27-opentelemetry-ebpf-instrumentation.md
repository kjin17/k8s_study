# 27. OpenTelemetry eBPF Instrumentation (OBI)

> 커리큘럼: [CURRICULUM.md](CURRICULUM.md) · 앞 절: [26. OpenTelemetry Operator](26-opentelemetry-operator.md) · 다음 절: [28. GPU Operator](28-gpu-operator.md) · 작성 2026-11-29
> 등급: **[근거]** 출처에 그대로 있는 것, **[추론]** 여러 출처를 엮어 직접 내린 결론.
> 기준 판: VKS Add-ons `3.8.0+20261118` (9.1 VKS Add-ons Release Notes, 2026-11-29 확인, 페이지 표기 Last Updated November 25, 2026, 이 날 기준 가장 높은 판). 판 호환은 이 문서에서 정리하지 않는다. [공식 호환 매트릭스](https://interopmatrix.broadcom.com/)와 릴리스 노트를 직접 볼 것.

OBI 는 노드마다 eBPF 프로브를 거는 DaemonSet 하나로, 앱 코드·SDK·재시작 없이 HTTP·gRPC 같은 요청의 지표와 스팬을 뽑아낸다. 26절 오퍼레이터가 Pod 에 **에이전트를 끼워 넣는** 방식이라면, OBI 는 Pod 를 건드리지 않고 **노드 커널에서 엿보는** 방식이다. 설치 틀은 24~26절과 같은 Helm add-on 이다.

이 절에서 먼저 잡을 것은 여섯 가지다.

1. **에이전트는 기본으로 특권 컨테이너이고, 차트가 네임스페이스를 PSA privileged 로 만든다.** `hostPID`·`hostNetwork` 도 켜진다(2.2, 2.5).
2. **기본 설정은 노드 IP 의 4317·4318 로 OTLP 를 보낸다.** 설치 문서 세 쪽은 「Prometheus 9090 만 연다」는 투로 적지만 레퍼런스와 렌더링 결과는 OTLP 내보내기가 이미 켜져 있다. 받을 Collector 가 없으면 내보내기는 실패만 한다(2.3, 6절 1번).
3. **`config.data` 에 `extensions.obi.version: "2.0"` 표지가 없으면 옛 Config v1 기본값으로 떨어진다.** v2 키를 써도 표지가 없으면 OBI 는 그 키를 조용히 버린다(2.4, 6절 2번).
4. **v2 설정은 엄격하게, v1 설정은 느슨하게 읽는다.** v2 오타는 에이전트 기동 실패로, v1 오타는 무시로 끝난다(2.4).
5. **기본 제외 목록에 VKS 시스템 네임스페이스가 없다.** 업스트림 차트의 GKE 네임스페이스 목록을 그대로 쓴다(2.6).
6. **애드온을 지우면 네임스페이스도 차트와 함께 간다.** VKS 차트가 `Namespace` 를 템플릿으로 만든다(2.7).

[근거] 이 절의 렌더링 결과는 공개 레지스트리 `…/3.8.0-20261118/vks-addons-helm/obi` 의 차트 `0.15.2+vmware.1-vks.1` 과 그 `Chart.yaml` 어노테이션(AddonConfigDefinition), 업스트림 `open-telemetry/opentelemetry-helm-charts` 의 `opentelemetry-ebpf-instrumentation` 0.15.2 차트를 익명으로 받아 helm v4.3.2 로 렌더링·비교한 것이다(3절). 클러스터 실측은 하지 않았다.

---

## 1. 무엇을 하는가

```mermaid
flowchart TB
  subgraph SUP["Supervisor (vSphere Namespace)"]
    AI["AddonInstall obi-<클러스터>"]
    AC["AddonConfig <클러스터>-obi\n(선택)"]
  end
  subgraph WC["워크로드 클러스터"]
    HR["HelmRelease\nvmware-system-helm"]
    subgraph NS["vmware-vks-obi (PSA privileged, 차트가 만든다)"]
      DS["obi DaemonSet\nprivileged·hostPID·hostNetwork"]
      CM["obi ConfigMap\n(Config v2)"]
      KC["obi-k8s-cache\n(k8sCache.replicas>0 일 때만)"]
    end
    APP["앱 Pod\n(건드리지 않음)"]
  end
  COL["노드 IP:4317/4318 의 Collector\n(애드온에 없음)"]
  PROM["Prometheus\n(애드온에 없음)"]
  AI --> HR --> DS
  AC --> HR
  CM --> DS
  DS -. "eBPF 로 커널에서 관찰" .-> APP
  DS -->|"OTLP 트레이스·지표"| COL
  PROM -->|"9090 긁기"| DS
  KC -. "메타데이터 공유" .-> DS
```

- [근거] 릴리스 노트는 OBI 를 「zero-code, kernel-level distributed tracing, metrics, and network observability」로 소개한다. eBPF 프로브로 Go·Java·.NET·Python·Node.js·Ruby·Rust·C·C++ 앱을 코드 수정·SDK 주입·Pod 재시작 없이 계측하고, HTTP/S·gRPC·Kafka·SQL/NoSQL·GenAI/MCP 의 트레이스·스팬 지표·서비스 그래프·네트워크 흐름을 OTLP 나 Prometheus 엔드포인트로 내보낸다. 커널 요구 조건은 업스트림 문서를 보라고 미룬다. (9.1 VKS Add-ons Release Notes, 3.8.0+20261118 What's New)
- [근거] 설치 문서는 「DaemonSet 으로 돌아 대상 Linux 노드마다 Pod 가 하나 있다」, 「Prometheus 서버·OpenTelemetry Collector·텔레메트리 백엔드는 깔지 않는다」, 「CRD 를 깔지 않고 계측 자원도 만들지 않는다」고 적는다. (Install OpenTelemetry eBPF Instrumentation)
- [근거] VKS OBI 애드온은 amd64 Linux 노드를 지원한다. 업스트림 요구 조건은 커널 5.8 이상(eBPF 백포트가 있는 RHEL 계열은 4.18 이상), 커널 BTF, root 또는 기능별 Linux capability 다. (같은 문서, Runtime and instrumentation support)

**26절 오퍼레이터와 무엇이 다른가**

| | 26. OpenTelemetry Operator 자동 계측 | 27. OBI |
|---|---|---|
| 어디서 보나 | Pod 안(언어 에이전트를 init 컨테이너로 주입) | 노드 커널(eBPF) |
| 앱 재시작 | 필요(어노테이션 뒤 Pod 를 다시 만든다) | 필요 없음 [근거] 릴리스 노트 |
| 앱 Pod 의 PSA | 주입된 init 컨테이너까지 통과해야 한다 | 앱 Pod 는 그대로. 대신 OBI 네임스페이스가 privileged |
| 깊이 | 언어 에이전트가 아는 라이브러리 수준 스팬 | 프로토콜 수준 요청·응답, 네트워크 흐름 |
| CRD | 4개 | 없음 |

- [근거] 설치 문서는 OBI 가 OpenTelemetry SDK 로 계측된 서비스와 함께 돌 수 있지만, 트레이스가 이어지는지는 문맥 전파·프로토콜·런타임·설정에 달렸다고 적는다.
- [근거] 기본 설정의 제외 규칙 `exclude-otlp-exporters` 는 4317 로 OTLP protobuf 를 내보내는 프로세스를 계측에서 뺀다(렌더링 결과 ConfigMap). [추론] 그래서 26절 방식으로 이미 OTLP 를 4317 로 내보내는 앱은 OBI 가 중복으로 잡지 않는다. 4318(HTTP)로만 내보내는 앱은 이 규칙에 안 걸리니 두 경로로 같은 요청이 두 번 잡힐 수 있다. 실측은 하지 않았다.

### 판과 지원 등급 (3.8.0+20261118 기준)

| 항목 | 값 | 근거 |
|---|---|---|
| 애드온 판 | `0.15.2+vmware.1-vks.1` (한 판, 이 판에서 처음 들어옴) | 릴리스 노트 What's New 🆕 |
| 차트 `appVersion` | `v0.15.2` | 차트 `Chart.yaml` |
| 지원 등급 | Product | 릴리스 노트 지원 표 |
| VKr 지원 | 표의 다섯 칸(1.37~1.33) 모두 Yes | 릴리스 노트 지원 표 |
| 요구 VKS | 3.8 이상, Kubernetes 1.33 이상 | 설치 문서 Before you begin |
| Add-on 이름 · Release 이름 | `obi` · `obi.0.15.2-vmware.1-vks.1` | 설치 문서 예시 출력 |

- [근거] 업스트림 차트 저장소 `index.yaml` 의 `opentelemetry-ebpf-instrumentation` 최신은 2026-11-24 에 올라온 0.16.5(`appVersion: v1.0.0`)다(2026-11-29 확인). [추론] VKS 판은 업스트림보다 한 마이너 아래이고, 업스트림 1.0 의 설정 변경은 다음 애드온 판에서 다시 봐야 한다.

---

## 2. VKS 에서 어떻게 들어가는가

### 2.1 설치 틀

[근거] 설치는 VCF CLI(`vcf addon install create obi …`) 또는 kubectl(Supervisor 에 `AddonConfig`·`AddonInstall`) 두 길이다. 설정은 Supervisor 쪽 `AddonConfig <cluster-name>-obi` 로 하고, 워크로드 클러스터에 생긴 `HelmRelease` 는 고치지 말라고 적는다. 확인 명령은 `kubectl get helmrelease -n vmware-system-helm` 이다. (Install ... using kubectl / VCF CLI)

[근거] VCF CLI 문서의 예시 출력에는 같은 클러스터에 `cert-manager`·`helm-controller` 애드온이 함께 깔려 있다. 하지만 OBI 설치 문서의 Before you begin 은 둘을 선행 조건으로 적지 않는다.
[추론] OBI 차트에는 cert-manager 자원(Issuer·Certificate)이 없다(2.2 표). 그래서 cert-manager 는 OBI 자체의 의존이 아니다. helm-controller 는 `HelmRelease` 를 처리하는 주체라 24·25절과 같이 필요하다. 저장소·Add-on 관리 일반은 [00절](00-repository-and-install-paths.md), helm-controller 는 [13절](13-helm-controller.md).

### 2.2 차트가 만드는 것

[근거] 기본 values 로 `helm template`(네임스페이스 `vmware-vks-obi`, `--kube-version 1.37.0`)을 돌리면 아래가 나온다.

| kind | 개수 | 메모 |
|---|---|---|
| Namespace | 1 | **VKS 가 더한 것.** enforce·audit·warn 모두 `privileged` |
| LimitRange | 1 | **VKS 가 더한 것.** Container 기본 요청 `100m`·`128Mi` |
| ServiceAccount · ClusterRole · ClusterRoleBinding | 1 · 1 · 1 | `pods`·`services`·`nodes` get/list/watch, `replicasets` list/watch |
| ConfigMap | 1 | `ebpf-instrument-config.yml`, Config v2 |
| DaemonSet | 1 | `ebpf-instrument` 컨테이너 하나 |
| Service · Deployment | 0 · 0 | `k8sCache.replicas: 1` 이면 `obi-k8s-cache` Service·Deployment 가 생긴다 |

DaemonSet 의 Pod 명세(기본값):

| 항목 | 값 |
|---|---|
| `hostPID` · `hostNetwork` | `true` · `true` |
| `dnsPolicy` | `ClusterFirstWithHostNet` |
| `securityContext` | `privileged: true` |
| hostPath | `/sys/fs/cgroup`(읽기 전용), `/sys/kernel/tracing` |
| 포트 | `metrics` 9090 |
| `nodeSelector` | `kubernetes.io/os: linux` (VKS 가 더함) |
| `tolerations` | 없음 |
| `priorityClassName` | `vmware-system-observability` (VKr 1.34 미만이면 템플릿이 뺀다) |
| 환경변수 | `HOST_IP` = `status.hostIP`, `OTEL_EBPF_CONFIG_PATH` |

- [근거] 톨러레이션이 없어 컨트롤 플레인 노드에는 뜨지 않는다. 설치 문서도 「control plane NoSchedule taint 를 견디지 않는다, 필요하면 tolerations 를 더하라」고 적는다.
- [근거] `--kube-version 1.33.0` 렌더링은 1.37.0 렌더링과 `priorityClassName` 한 줄만 다르다(`diff`). 26절과 같은 `semverCompare "<1.34-0"` 보호 장치다.

### 2.3 기본 설정이 실제로 하는 일

[근거] 기본 ConfigMap 의 핵심은 아래다(렌더링 결과 발췌).

```yaml
extensions:
  obi:
    version: "2.0"
    capture:
      network: { capture: { enabled: false } }
      instrumentation: { dns: { enabled: { metrics: true, traces: false } } }
    enrich: { enrichers: { kubernetes: { mode: enabled } } }
meter_provider:
  readers:
  - periodic: { interval: 60000, exporter: { otlp_http: { endpoint: "http://${HOST_IP}:4318" } } }
  - pull: { exporter: { prometheus/development: { port: 9090 } } }
tracer_provider:
  processors:
  - batch: { exporter: { otlp_grpc: { endpoint: "http://${HOST_IP}:4317", tls: { insecure: true } } } }
```

- [근거] 레퍼런스 문서 「Telemetry export」는 이 동작을 그대로 적는다. 「config.data 가 비면 차트의 Config v2 기본값을 쓰고, 이 설정은 이미 트레이스를 OTLP gRPC 로 `http://${HOST_IP}:4317` 에, 지표를 OTLP/HTTP 로 `:4318` 에 보낸다. 그 포트에 Collector 가 있으면 받는다. 애드온은 그 Collector 를 깔지 않는다.」 (OBI add-on reference)
- [근거] 같은 레퍼런스의 Components 절, 설치 개요 쪽의 About 절, VCF CLI·kubectl 두 쪽의 Before you begin 은 「기본 설정은 Prometheus 지표를 9090 에 연다. OTLP 로 내보내려면 exporter 와 닿는 엔드포인트를 설정하라」고만 적는다.
- [추론] 두 문장을 같이 읽으면 「OTLP 는 꺼져 있고 켜야 한다」로 오해하기 쉽다. 실제 기본값은 **OTLP 가 노드 IP 로 켜져 있다.** 노드에 hostPort 4317/4318 로 받는 Collector(26절 오퍼레이터의 `mode: daemonset` + hostPort 같은 구성)가 없으면 트레이스는 버려지고 내보내기 오류만 남는다. 트레이스를 쓰지 않을 거면 6절 1번처럼 `tracer_provider: null` 로 끄는 편이 낫다.
- [근거] 기본 지표 9090 은 Service·ServiceMonitor 없이 Pod(=노드 IP, hostNetwork)에서만 열린다. `service.enabled`·`serviceMonitor.enabled` 는 둘 다 기본 `false` 이고, ServiceMonitor 는 Service 를 같이 켜야 한다. (레퍼런스 Configuration parameters)
- [추론] hostNetwork 라 9090 은 노드의 포트를 직접 잡는다. 같은 노드에서 hostNetwork 로 9090 을 쓰는 다른 프로세스가 있으면 둘 중 하나가 뜨지 못한다. VKS 노드에서 9090 을 쓰는 구성 요소가 있는지는 확인하지 않았다.

### 2.4 Config v1·v2 판별과 오타

**판별** — [근거] 차트 `_helpers.tpl` 의 `obi.configData` 는 「빈 설정은 v2, 비어 있지 않은데 v2 표지가 없으면 v1」로 판정한다. `$isV2 := or (empty $userConfig) (eq $obiVersion "2.0")` 이고, v1 이면 `obi.defaultConfig.v1` 위에 사용자 값을 `mergeOverwrite` 한다. 레퍼런스 문서와 ACD 의 `config.data` 설명도 같은 말을 한다.

[근거] 표지 없이 v2 키 `tracer_provider` 만 넣은 values(3절 `nomark.yaml`)를 렌더링하면 rc=0 이고, ConfigMap 에 v1 키(`discovery`·`otel_traces_export: {endpoint: http://${HOST_IP}:4317}`·`otel_metrics_export`·`prometheus_export`)와 사용자의 `tracer_provider` 가 나란히 들어간다.

[근거] 에이전트 v0.15.2 의 `cmd/obi/main.go` `loadConfigReader` 는 먼저 `schema.ParseStandaloneYAML` 로 v2 를 시도한다. `extensions.obi.version` 이 없으면 `NotV2Error` 를 받고 v1 로더 `obi.LoadConfig` 로 넘어간다. v1 로더는 `gopkg.in/yaml.v3` 의 `yaml.Unmarshal` 로 읽는다(`pkg/obi/config.go`). v2 쪽은 `decoder.KnownFields(true)` 로 읽는다(`internal/config/schema/schema.go` `decodeKnownFields`).

[추론] 그래서:
- 표지 없는 v2 키는 v1 로더가 모르는 키라 **조용히 버려지고**, 트레이스는 v1 기본값대로 노드 IP 4317 로 간다. 사용자는 Collector 주소를 바꿨다고 믿지만 아무것도 바뀌지 않는다.
- 표지가 `"2.0"` 이 아니면 차트가 렌더링 단계에서 `fail` 한다(`unsupported config.data.extensions.obi.version`). `file_format` 만 있고 표지가 없어도 `fail` 한다.

[근거] 표지가 `"2.0"` 인 설정에 오타가 있으면 설정 읽기가 실패하고 에이전트가 종료한다. `ParseStandaloneYAML` 은 표지가 맞으면 `Document.UnmarshalYAML` → `validateOpenTelemetryFields` 로 최상위·하위 OTel 키를 검사해 모르는 키를 `field X not found in config v2 document` 로 거부하고, `extensions.obi` 아래는 `decodeKnownFields`(`KnownFields(true)`)로 읽는다. `AdditionalProperties` 로 모인 키도 `convert.DocumentToRuntime` 의 `validateV2Document` 가 `OpenTelemetry extension fields are not supported` 로 거부한다(`internal/config/convert/import_document.go`). 이 오류들은 `NotV2Error` 가 아니라서 v1 로 넘어가지 않고 `loading config v2: …` 로 돌아간다. `loadConfig` 은 오류면 `slog.Error("wrong configuration", …)` 뒤 `os.Exit(-1)` 하고, 이 호출은 `configuration loaded` 로그보다 앞이다(`cmd/obi/main.go`). [추론] DaemonSet Pod 라 kubelet 이 재시작을 되풀이해 CrashLoopBackOff 로 보일 것이다. 실측은 하지 않았다.

[근거] 예외는 표지 키 이름 자체의 오타(`verison`)다. `ParseStandaloneYAML` 의 `nestedScalar(root, "extensions", "obi", "version")` 이 표지를 못 찾아 `NotV2Error` 로 가고, 에이전트는 v1 로더로 읽는다. 차트도 `eq $obiVersion "2.0"` 이 거짓이라 v1 기본값을 깐다. 이때 오타는 「종료」가 아니라 위 첫 항목처럼 「조용히 v1」이 된다.

**values 오타** — [근거] VKS 차트의 `values.schema.json` 은 맨 위가 `additionalProperties: false` 다. `--set privilegd=false` 는 `at '': additional properties 'privilegd' not allowed`, `--set k8sCache.replica=1` 은 `at '/k8sCache': additional properties 'replica' not allowed` 로 rc=1 이다. ACD 는 `helmValues` 가 `x-kubernetes-preserve-unknown-fields: true` 이고 맨 위 `additionalProperties` 가 없다. `helmOptions` 는 `additionalProperties: false` 이고 `targetNamespace` 하나만 있다. [추론] 26절과 같이 맨 위 values 오타는 Supervisor 를 지나 워크로드 클러스터의 `HelmRelease` 실패로 드러날 것이다. `config.data` 안의 오타는 차트 스키마가 `additionalProperties: true` 라 렌더링을 통과하고 에이전트 기동 때 드러난다(위).

**null 로 기본값 지우기** — [근거] 차트는 `obi.removeNulls` 로 사용자가 `null` 을 준 키를 지운다. `tracer_provider: null`(+ v2 표지)로 렌더링하면 ConfigMap 에서 `tracer_provider` 가 사라지고 `meter_provider` 는 남는다. 레퍼런스 문서는 「목록은 덮어쓰고 맵은 병합한다」, 「`null` 로 기본 exporter 를 지우려면 `kubectl create` 를 써라. `kubectl apply` 는 `null` 값을 지워 Helm 이 기본 exporter 를 남길 수 있다」고 적는다. 설치 문서의 AddonConfig 예시도 `kubectl create -f` 다.

### 2.5 Pod Security 와 덜 특권 모드

- [근거] VKS 차트의 `templates/namespace.yaml` 은 릴리스 네임스페이스를 `Namespace` 자원으로 만들고 `pod-security.kubernetes.io/enforce·audit·warn: privileged` 라벨을 단다. 업스트림 0.15.2 차트에는 이 파일이 없다(`diff -rq`). 설치 문서는 「네임스페이스를 OBI 전용으로 두고 무관하거나 믿을 수 없는 워크로드를 넣지 말라」고 적는다.
- [근거] VKS 릴리스 v1.26 이상으로 만든 클러스터는 비시스템 네임스페이스의 기본이 enforce restricted 다([13절](13-helm-controller.md) 「PSA」 단락이 인용한 VKS 9.0 문서). [추론] 그래서 PSA 쪽 장벽은 차트가 스스로 연다. 남는 장벽은 Policy Bundle 같은 승인 정책이다. 23절 [Policy Bundle](23-policy-bundle.md)을 `deny` 로 올린 클러스터라면 `vmware-vks-obi` 가 그 면제 목록에 있는지 먼저 본다. OBI 문서는 Policy Bundle 을 언급하지 않는다(26절 레퍼런스는 `vmware-vks` 접두사를 요구한다고 적었다). 시험하지 않았다.
- [근거] `privileged: false` 로 렌더링하면 컨테이너가 `runAsUser: 0`·`readOnlyRootFilesystem: true`·`capabilities.drop: [ALL]`·`add: [BPF, SYS_PTRACE, NET_RAW, NET_ADMIN, CHECKPOINT_RESTORE, DAC_READ_SEARCH, PERFMON]` 가 된다. `NET_ADMIN` 은 네트워크 캡처나 문맥 전파가 켜졌을 때만 들어가는데, `contextPropagation.enabled` 기본이 `true` 라 기본으로 들어간다. 레퍼런스 문서는 Go 라이브러리 수준 문맥 전파엔 `SYS_ADMIN` 이 더 필요할 수 있다며 `extraCapabilities` 로 더하라고 적고, 이 모드에서도 네임스페이스는 privileged 라벨을 받는다고 적는다.
- [추론] 덜 특권 모드도 `hostPID`·`hostNetwork`·hostPath 와 root 실행은 그대로라 PSS baseline 조차 넘지 못한다. 이 모드는 「PSA 를 낮추는」 수단이 아니라 「컨테이너가 가진 커널 권한을 줄이는」 수단이다.
- [근거] 레퍼런스 문서는 `contextPropagation.enabled` 에 「host networking 이 필요하다. Kubernetes Service 로 내보낼 때 DNS 동작을 보라」고 적는다. 차트 values 주석은 hostNetwork 에서 클러스터 서비스 DNS 가 깨지는 것을 막으려 `dnsPolicy: ClusterFirstWithHostNet` 를 기본으로 둔다고 적는다. [추론] 그래서 `dnsPolicy` 를 바꾸면 `otel-collector.monitoring.svc` 같은 Service 주소로 보내는 설정이 이름 풀이에서 실패한다.

### 2.6 무엇을 계측하나: 기본 포함·제외 규칙

[근거] 기본 `application` 프리셋의 규칙은 `default_action: exclude`, `first_match_wins` 이고 순서는 아래다(렌더링 결과).

1. `exclude-obi-and-collectors`: 이름이 `obi` 이거나 `otelcol`·`otelcol-contrib` 로 끝나는 실행 파일(`exe_path_glob: '{*/obi,obi,*otelcol,*otelcol-contrib,*otelcol-contrib[!/]*}'`)
2. `exclude-system-namespaces`: `kube-system`·`kube-node-lease`·`local-path-storage`·`cert-manager`·`monitoring`·`gatekeeper-system` 과 `gke-*` 아홉 개
3. `exclude-otlp-exporters`: 4317 로 OTLP protobuf 를 내보내는 프로세스
4. `exclude-ebpf-instrument-and-otelcol`: 경로 어디든 `ebpf-instrument`·`otelcol` 이 들어간 실행 파일(`exe_path_glob: '{*ebpf-instrument*,*otelcol*}'`)
5. `include-all-kubernetes-applications`: 모든 네임스페이스의 모든 실행 파일

- [근거] 이 목록은 업스트림 차트의 기본값을 그대로 쓴 것이다. `values.yaml` 비교에서 이 부분은 바뀌지 않았다.
- [추론] VKS 에서 애드온이 쓰는 네임스페이스(`vmware-system-*`, `vmware-vks-*`, `tanzu-system-*` 등, 01·05·26절 참고)는 이 제외 목록에 없다. 그래서 기본값으로는 VKS 시스템 구성 요소의 요청도 지표·트레이스로 잡힌다. 예를 들어 05절 [Prometheus](05-prometheus.md) 애드온의 기본 네임스페이스 `tanzu-system-monitoring` 은 `monitoring` 과 글자가 달라 제외되지 않는다. 지표 양과 카디널리티를 줄이려면 `extensions.obi.capture.rules` 를 직접 준다. 사용자가 `rules` 를 주면 차트가 프리셋의 `rules` 를 통째로 버리니(`unset $presetCapture "rules"`) 위 다섯 규칙 가운데 남길 것을 다시 적어야 한다.
- [근거] `preset: network` 로 렌더링하면 `extensions.obi.capture.network.capture.enabled: true` 가 된다. 사용자가 그 키를 직접 주면 프리셋이 덮지 않는다.

### 2.7 메타데이터 캐시와 삭제

- [근거] `k8sCache.replicas` 가 0보다 크면 `obi-k8s-cache` Deployment·Service(50055)가 생기고 DaemonSet 에 `OTEL_EBPF_KUBE_META_CACHE_ADDRESS=obi-k8s-cache:50055` 가 들어간다(렌더링 결과). 레퍼런스 문서는 「캐시는 API 서버 watch 를 모아 주지만 에이전트의 직접 API 호출을 모두 없애지는 않는다, 복제본마다 자기 watch 를 가진다」고 적는다. VKS 는 캐시 Pod 에 `kubernetes.io/os: linux` nodeSelector 를 강제로 합친다(`cache-deployment.yaml` 의 `merge`).
- [근거] 삭제 절차는 Supervisor 의 `AddonInstall` 삭제 → `clusteraddon` 삭제 대기 → `AddonConfig` 삭제다. 설치 문서는 「차트가 전용 OBI 네임스페이스와 그 자원을 가진다. 지우기 전에 무관한 워크로드를 옮겨라」, 마지막에 「네임스페이스가 남았는지 보고, 필요 없을 때만 직접 지워라」고 적는다.
- [추론] `Namespace` 가 차트 템플릿이라 helm 릴리스 삭제 때 네임스페이스도 지워지고, 그 안에 사용자가 둔 자원도 함께 사라진다. 문서가 「남았는지 보라」고 한 것은 삭제가 끝나지 않았거나 helm-controller 가 네임스페이스를 남기는 경우를 대비한 것으로 읽힌다. 어느 쪽인지 실측하지 않았다. 같은 이유로 `helmOptions.targetNamespace` 를 이미 있는 네임스페이스로 주면 helm 이 소유하지 않은 `Namespace` 를 만들려다 충돌할 수 있다(26절에는 이 템플릿이 없었다). 실측하지 않았다.
- [근거] OBI 는 CRD·PV 를 만들지 않는다(설치 문서). 26절과 달리 애드온을 지워도 사용자 CR 이 따라 지워지는 일은 없다.

---

## 3. 클러스터 없이 확인하는 법 (렌더링)

> 도구: helm v4.3.2. 모두 공개 경로에서 익명으로 받는다. 클러스터·자격 증명이 필요 없다.

```bash
REG=projects.packages.broadcom.com/vsphere/supervisor/vks-standard-packages/3.8.0-20261118/vks-addons-helm
mkdir -p /tmp/obi && cd /tmp/obi

# VKS 차트 (--version 엔 + 로 적는다)
helm pull oci://$REG/obi --version 0.15.2+vmware.1-vks.1 --untar -d vks

# 업스트림 차트 (이름이 다르다: opentelemetry-ebpf-instrumentation)
helm pull opentelemetry-ebpf-instrumentation \
  --repo https://open-telemetry.github.io/opentelemetry-helm-charts --version 0.15.2 --untar -d up
diff -rq up/opentelemetry-ebpf-instrumentation vks/obi
# VKS 에만: templates/namespace.yaml, templates/limitrange.yaml, examples/, tests/

# AddonConfigDefinition: Chart.yaml 어노테이션에 gzip+base64
grep "addon-config-definition" vks/obi/Chart.yaml | awk '{print $2}' | base64 -d | gunzip > acd.yaml

# 기본 렌더링과 1.34 경계
for v in 1.37.0 1.33.0; do
  helm template obi vks/obi -n vmware-vks-obi --kube-version $v > r$v.yaml
done
grep "^kind:" r1.37.0.yaml | sort | uniq -c
diff r1.37.0.yaml r1.33.0.yaml            # priorityClassName 한 줄
grep -E 'hostPID|hostNetwork|privileged|HOST_IP|:431[78]' r1.37.0.yaml

# v2 표지가 없으면 v1 로 떨어지는 것
cat > nomark.yaml <<'EOT'
config:
  data:
    tracer_provider:
      processors:
        - batch:
            exporter:
              otlp_grpc:
                endpoint: "http://otel-collector.monitoring.svc:4317"
EOT
helm template obi vks/obi -n vmware-vks-obi -f nomark.yaml | grep -E 'otel_traces_export|tracer_provider|discovery'

# 덜 특권 모드의 capability
helm template obi vks/obi -n vmware-vks-obi --set privileged=false | sed -n '/securityContext:/,/ports:/p'

# 오타가 막히는지
helm template obi vks/obi --set privilegd=false; echo rc=$?      # rc=1
```

[근거] 위 명령의 결과가 2.2~2.7 의 출처다.

---

## 4. 실습

> `<…>` 는 자리표시다. Supervisor 컨텍스트와 워크로드 클러스터 컨텍스트를 헷갈리지 않게 `--context` 를 매번 적는다(설치 문서와 같은 방식). 아래 순서는 4.1 의 Collector 를 먼저 띄우고 OBI 가 그리로 보내게 하는 구성이다.

### 4.1 받을 곳 먼저: Collector (워크로드 클러스터)

OBI 는 받는 쪽을 깔지 않는다. 26절 [4.2](26-opentelemetry-operator.md) 처럼 OpenTelemetry Operator 로 Collector 를 먼저 띄운다. 오퍼레이터 없이 업스트림 Collector 를 쓰려면 루트 [`../k8s-logging-monitoring/`](../k8s-logging-monitoring/README.md) 와 [`../k8s-addon.sh`](../k8s-addon.sh) 쪽을 본다.

아래 4.2 는 레퍼런스 문서 예시를 따라 Collector 주소를 `otel-collector.monitoring.svc` 로 적었다. 26절 예시(`otel-collectors` 네임스페이스의 `simplest`)를 그대로 썼다면 `kubectl -n otel-collectors get svc` 로 실제 Service 이름을 보고 바꾼다. [추론] 오퍼레이터는 보통 `<이름>-collector` 꼴의 Service 를 만든다. 확인하지 않은 이름이니 꼭 조회해서 쓴다.

[근거] OBI 기본 제외 규칙은 `monitoring` 네임스페이스와 otelcol 실행 파일을 계측에서 뺀다(2.6). VKS `otel-operator` 차트 `0.122.0+vmware.1-vks.1` 이 쓰는 Collector 이미지(`containers/opentelemetry-operator/otelcol-k8s:v0.158.0_vmware.1`)의 설정은 `Entrypoint ['/otelcol-k8s']` 이고, 레이어에 든 실행 파일도 `otelcol-k8s` 하나다(레지스트리에서 매니페스트·설정 blob·레이어 목록 확인). 이 경로는 1번 규칙(`*otelcol` 로 끝남)에는 **안 걸리고**, 4번 규칙 `*otelcol*` 에 걸린다. OBI 는 `exe_path_glob` 을 `github.com/gobwas/glob` 으로 구분자 인자 없이 컴파일하므로(YAML 설정은 `GlobAttr.UnmarshalYAML` 의 `glob.Compile`, 코드 경로는 `glob.MustCompile(pattern)`) `*` 가 `/` 까지 맞는다(`pkg/appolly/services/attr_glob.go`). 4번이 5번 `include-all-kubernetes-applications` 보다 앞이고 `first_match_wins` 라 네임스페이스와 상관없이 VKS Collector 는 계측에서 빠진다. 클러스터 실측은 하지 않았다.

### 4.2 AddonConfig: 내보낼 곳을 Collector Service 로 (Supervisor)

```yaml
# addonconfig.yaml
apiVersion: addons.kubernetes.vmware.com/v1alpha1
kind: AddonConfig
metadata:
  name: <cluster-name>-obi                # 이름 규칙 <cluster-name>-<addon-name>
  namespace: <cluster-namespace>
  labels:
    addon.kubernetes.vmware.com/addon-namespace: <cluster-namespace>
spec:
  values:
    helmOptions:
      targetNamespace: vmware-vks-obi     # OBI 전용으로 둔다
    helmValues:
      k8sCache:
        replicas: 1
      config:
        data:
          extensions:
            obi:
              version: "2.0"              # 빠지면 v1 기본값으로 떨어진다(2.4)
          tracer_provider:
            processors:
              - batch:
                  exporter:
                    otlp_grpc:
                      endpoint: "http://otel-collector.monitoring.svc:4317"
                      tls:
                        insecure: true
          meter_provider:
            readers:                       # 목록은 통째로 바뀐다. 9090 을 남기려면 pull 도 다시 적는다
              - periodic:
                  interval: 60000
                  exporter:
                    otlp_http:
                      endpoint: "http://otel-collector.monitoring.svc:4318"
                      encoding: protobuf
                      default_histogram_aggregation: explicit_bucket_histogram
              - pull:
                  exporter:
                    prometheus/development:
                      port: 9090
```

[근거] 이 values 는 레퍼런스 문서 「Integration with an OTLP Collector」 예시에 캐시 한 줄을 더한 것이다. VKS 차트로 렌더링하면 rc=0 이고 ConfigMap 의 두 endpoint 가 Service 주소로 바뀐다.

```bash
kubectl --context <supervisor-context> create -f addonconfig.yaml -n <cluster-namespace>

cat > addoninstall.yaml <<'EOT'
apiVersion: addons.kubernetes.vmware.com/v1alpha1
kind: AddonInstall
metadata:
  name: obi-<cluster-name>
  namespace: <cluster-namespace>
spec:
  addonRef:
    name: obi
  clusters:
    - selector:
        matchLabels:
          cluster.x-k8s.io/cluster-name: <cluster-name>
EOT
kubectl --context <supervisor-context> apply -f addoninstall.yaml -n <cluster-namespace>
```

[근거] `AddonConfig` 는 `create`, `AddonInstall` 은 `apply` 로 거는 것은 설치 문서 순서 그대로다.

### 4.3 확인 명령 모음

```bash
# Supervisor
kubectl --context <supervisor-context> get addon obi -n vmware-system-vks-public
kubectl --context <supervisor-context> get addonrelease -A | grep obi
kubectl --context <supervisor-context> get addoninstall,addonconfig,clusteraddon -n <cluster-namespace> | grep obi

# 워크로드 클러스터
kubectl --context <workload-context> get helmrelease -n vmware-system-helm
kubectl --context <workload-context> get ns vmware-vks-obi --show-labels       # PSA privileged 라벨
kubectl --context <workload-context> get ds,deploy,svc,pods -n vmware-vks-obi -o wide
kubectl --context <workload-context> -n vmware-vks-obi get cm obi -o jsonpath='{.data.ebpf-instrument-config\.yml}' | grep -E 'version|endpoint'
kubectl --context <workload-context> -n vmware-vks-obi logs ds/obi | grep -i 'configuration loaded'
#   v0.15.2 은 시작할 때 "configuration loaded" 와 version(v1·v2)을 남긴다(cmd/obi/main.go). v1 이면 4.2 의 표지가 빠진 것이다

# 9090 지표 (hostNetwork 라 노드 IP 로 열린다. 포트포워드로 보는 편이 쉽다)
kubectl --context <workload-context> -n vmware-vks-obi port-forward ds/obi 9090:9090 &
curl -s localhost:9090/metrics | grep -m5 '^http_server'
```

[근거] Supervisor·워크로드 확인 명령은 설치 문서의 것이다. 「agent Pod 가 Running 이라는 것만으로는 설치 성공이 아니다. HelmRelease 상태와 이벤트를 보라」도 설치 문서 문장이다. 로그 문구는 업스트림 소스 `slog.Info("configuration loaded", "version", configVersion)` 에서 읽은 것이고, 지표 이름 `http_server…` 는 [추론]이다(Prometheus 내보내기의 이름 규칙은 업스트림 문서로 확인할 것).

### 4.4 디버그: 잡힌 트레이스를 Pod 로그로 보기

```yaml
helmValues:
  config:
    data:
      extensions:
        obi:
          version: "2.0"
          daemon:
            logging:
              debug_trace_output: text
```

[근거] 레퍼런스 문서의 예시 그대로다. 「Collector 로 보내는 것과 별개로 OBI Pod 표준 출력에 트레이스를 찍는다」고 적는다. [추론] 4.2 의 내보내기 설정과 한 values 에 합쳐 써야 한다. 이 블록만 따로 AddonConfig 에 넣으면 `tracer_provider`·`meter_provider` 가 기본값(노드 IP)으로 돌아간다. 확인이 끝나면 지운다(모든 요청이 로그로 찍힌다).

---

## 5. 업스트림 설치와 다른 점

| 항목 | 업스트림 `opentelemetry-ebpf-instrumentation` 0.15.2 | VKS `obi` 0.15.2+vmware.1-vks.1 |
|---|---|---|
| 자원 이름(릴리스 `obi` 일 때) | `obi-opentelemetry-ebpf-instrumentation` | `obi` (차트 이름이 `obi` 라 릴리스 이름과 겹쳐 줄어든다. 캐시는 `obi-k8s-cache` 고정) |
| 이미지 | `ghcr.io/open-telemetry/opentelemetry-ebpf-instrumentation/ebpf-instrument`, 태그 appVersion | `containers/opentelemetry-ebpf-instrumentation/ebpf-instrument:v0.15.2_vmware.1@sha256:36ea…`, 레지스트리는 `global.imageRegistry`(시스템이 채운다) |
| 캐시 이미지 | `ghcr.io/…/opentelemetry-ebpf-k8s-cache` | `containers/…/k8s-cache:v0.15.2_vmware.1@sha256:ed8e…` |
| Namespace 자원 | 없음 | **있음**, PSA privileged 라벨 |
| LimitRange | 없음 | 기본 요청 `100m`·`128Mi` |
| `resources` | `{}` | requests `100m`·`128Mi` (캐시 `50m`·`128Mi`), limits 없음 |
| `nodeSelector` | `{}` | `kubernetes.io/os: linux` (캐시는 강제 합침) |
| `priorityClassName` | `""` | `vmware-system-observability` (1.34 미만 제거) |
| Service 이름 | 그대로 | `lower` 필터로 소문자화 |
| values 오타 | 스키마로 막힘 | 같음(맨 위 `additionalProperties: false`) |

- [근거] 위 표는 `diff` 결과다(`values.yaml`·`_helpers.tpl`·`daemonset.yaml`·`cache-deployment.yaml`·`cache-service.yaml`·`service.yaml`·`values.schema.json`·`Chart.yaml`, VKS 에만 `namespace.yaml`·`limitrange.yaml`·`examples/`·`tests/`).
- [근거] 기본 OBI 설정(포함·제외 규칙, OTLP 기본 endpoint, Config v1/v2 판별)은 업스트림과 같다. 바뀐 곳은 배포 틀(이미지·네임스페이스·자원·스케줄링)뿐이다.
- 업스트림 설치 일반은 루트 [`../k8s-addon.sh`](../k8s-addon.sh) 의 범위가 아니다(그 스크립트에 OBI 는 없다). 업스트림 문서는 출처의 「Kubernetes 설정」 쪽을 본다.

---

## 6. 흔한 실수

1. **기본값으로 깔고 Collector 를 안 만든다.** [근거] 기본 설정이 노드 IP 4317·4318 로 내보낸다(2.3). [추론] 받을 곳이 없으면 OBI 로그에 내보내기 오류만 쌓인다. 지표만 원하면 레퍼런스 문서의 「Prometheus 만 남기기」 예시처럼 `extensions.obi.version: "2.0"` + `tracer_provider: null` + `meter_provider.readers` 를 `pull` 하나로 바꾼다. 이때 `null` 이 살아 있도록 AddonConfig 는 `kubectl create` 로 만든다(2.4).
2. **`config.data` 에 v2 키를 쓰고 `extensions.obi.version: "2.0"` 을 빠뜨린다.** [근거] 차트가 v1 기본값을 깔고 그 위에 사용자 값을 얹으며, 에이전트의 v1 로더는 모르는 키를 오류 없이 넘긴다(2.4). [추론] 그래서 Collector 주소를 바꿔도 트레이스는 계속 노드 IP 로 간다. 4.3 의 `configuration loaded` 로그의 version 으로 확인한다.
3. **두 형식을 섞는다.** [근거] 레퍼런스 문서는 「한 형식의 필드만 쓰라」고 적는다. v2 표지가 있는데 `otel_traces_export` 같은 v1 키를 넣으면 v2 파서가 모르는 키로 거부하고, 에이전트는 `wrong configuration` 로그를 남기고 `os.Exit(-1)` 로 끝난다(2.4, `cmd/obi/main.go`).
4. **`meter_provider.readers` 에 OTLP 하나만 적어 9090 이 사라진다.** [근거] 목록은 병합되지 않고 바뀐다(레퍼런스 문서). ServiceMonitor 로 9090 을 긁던 Prometheus 가 빈손이 된다. `pull` 항목을 함께 적는다.
5. **OBI 네임스페이스에 다른 워크로드를 둔다.** [근거] 네임스페이스가 PSA privileged 이고 차트가 그 네임스페이스를 가진다(2.5, 2.7). [추론] 다른 Pod 도 특권으로 뜰 수 있게 되고, 애드온 삭제 때 함께 지워질 수 있다.
6. **`privileged: false` 면 PSA 를 낮출 수 있다고 본다.** [근거] 덜 특권 모드도 `hostPID`·`hostNetwork`·hostPath 는 그대로이고, 문서도 이 모드에서 네임스페이스가 privileged 라벨을 받는다고 적는다(2.5).
7. **`dnsPolicy` 를 기본으로 되돌린다.** [근거] 차트 주석과 레퍼런스는 hostNetwork 에서 서비스 DNS 를 쓰려면 `ClusterFirstWithHostNet` 이 필요하다고 적는다. [추론] `otel-collector.monitoring.svc` 로 보내던 내보내기가 이름 풀이에서 실패한다.
8. **컨트롤 플레인 노드의 요청이 안 보인다고 버그로 본다.** [근거] 기본 톨러레이션이 없어 그 노드에 에이전트가 없다(2.2). 필요하면 `tolerations` 를 더한다.
9. **VKS 시스템 트래픽이 지표를 불린다.** [추론] 기본 제외 목록이 GKE 이름이라 `vmware-system-*` 등은 잡힌다(2.6). `capture.rules` 를 직접 주되, 프리셋 규칙이 통째로 빠지니 자기 제외 규칙(OBI·Collector 실행 파일, 4317 내보내기)도 다시 적는다. [근거] VKS Collector 실행 파일 `/otelcol-k8s` 는 1번 규칙이 아니라 4번 규칙 `*otelcol*` 로 빠진다(4.1). 1번만 옮기면 VKS Collector 가 계측 대상으로 돌아오니 4번의 `*otelcol*` 을 남긴다.

---

## 7. 확인 문제

1. 기본값으로 OBI 를 깔고 이틀 뒤 보니 Prometheus 지표는 잘 나오는데 트레이스는 아무 데도 없고, OBI 로그에 연결 거부 오류가 계속 찍힌다. 무엇을 보내려 하고 있었고, 지표만 쓰려면 values 를 어떻게 바꾸나?
2. 팀원이 레퍼런스 문서의 OTLP 예시를 보고 `config.data` 에 `tracer_provider` 만 적어 적용했다. 렌더링도 HelmRelease 도 성공했는데 Collector 에 트레이스가 안 온다. 왜 오류가 없었고, 클러스터에서 무엇으로 확인하나?
3. 보안 검토에서 「OBI 를 `privileged: false` 로 돌리면 네임스페이스를 restricted 로 둘 수 있나?」라는 질문이 왔다. 답과 그 근거는?

<details><summary>답</summary>

1. 기본 Config v2 가 트레이스를 `http://${HOST_IP}:4317`(OTLP gRPC), 지표를 `:4318`(OTLP/HTTP)로 보내고 있었다. 노드에 받는 Collector 가 없으니 연결이 거부된다. 지표만 쓰려면 `extensions.obi.version: "2.0"`, `tracer_provider: null`, `meter_provider.readers` 를 `pull`(`prometheus/development`, 9090) 하나로 바꾸고, AddonConfig 는 `null` 이 지워지지 않게 `kubectl create` 로 만든다.
2. `extensions.obi.version: "2.0"` 표지가 없어 차트가 Config v1 기본값을 깔았고, 에이전트는 v2 판별에 실패해 v1 로더로 읽으면서 모르는 키 `tracer_provider` 를 조용히 버렸다. 트레이스는 v1 기본 `otel_traces_export`(노드 IP 4317)로 간다. ConfigMap 에 `otel_traces_export`·`discovery` 가 들어 있는지, 에이전트 로그의 `configuration loaded` 줄이 v1 인지 본다.
3. 둘 수 없다. 덜 특권 모드는 컨테이너 capability 를 BPF·PERFMON 등으로 줄일 뿐 `hostPID`·`hostNetwork`·hostPath·root 실행은 그대로라 PSS baseline 도 넘지 못한다. 레퍼런스 문서도 이 모드에서 차트가 네임스페이스에 privileged 라벨을 단다고 적는다. 대신 네임스페이스를 OBI 전용으로 두고, 승인 정책(Policy Bundle 등)에서 이 네임스페이스만 예외로 둔다.

</details>

---

## 출처 (모두 2026-11-29 확인)

Broadcom TechDocs (모두 Last Updated November 25, 2026):

- 9.1 VKS Add-ons Release Notes: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/release-notes/vks-addons-release-notes.html>
- Install OpenTelemetry eBPF Instrumentation: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x-install-obi.html>
- Install ... using VCF CLI: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x-install-obi-install-obi-addon-using-vcf-cli.html>
- Install ... using kubectl: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x-install-obi-install-obi-addon-using-kubectl.html>
- OpenTelemetry eBPF Instrumentation add-on reference: <https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/installing-addons-on-vks-clusters/installing-standard-packages-on-tkg-service-clusters-standard-package-reference-obi-package-reference.html>

업스트림:

- OBI 문서: <https://opentelemetry.io/docs/zero-code/obi/>
- OBI 보안·권한·capability: <https://opentelemetry.io/docs/zero-code/obi/security/>
- OBI Kubernetes 설정: <https://opentelemetry.io/docs/zero-code/obi/setup/kubernetes/>
- OBI v0.15.2 릴리스: <https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/releases/tag/v0.15.2>
- 설정 판별 `cmd/obi/main.go`: <https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/blob/v0.15.2/cmd/obi/main.go>
- v1 로더 `pkg/obi/config.go`: <https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/blob/v0.15.2/pkg/obi/config.go>
- v2 파서 `internal/config/schema/schema.go`: <https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/blob/v0.15.2/internal/config/schema/schema.go>
- 차트 릴리스 opentelemetry-ebpf-instrumentation-0.15.2: <https://github.com/open-telemetry/opentelemetry-helm-charts/releases/tag/opentelemetry-ebpf-instrumentation-0.15.2>
- v2→런타임 변환 `internal/config/convert/import_document.go`: <https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/blob/v0.15.2/internal/config/convert/import_document.go>
- 실행 파일 글롭 `pkg/appolly/services/attr_glob.go`: <https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/blob/v0.15.2/pkg/appolly/services/attr_glob.go>
- 차트 저장소 색인(최신 판 확인): <https://open-telemetry.github.io/opentelemetry-helm-charts/index.yaml>

렌더링에 쓴 것:

- 차트: `projects.packages.broadcom.com/vsphere/supervisor/vks-standard-packages/3.8.0-20261118/vks-addons-helm/obi` `0.15.2+vmware.1-vks.1`, 업스트림 `opentelemetry-ebpf-instrumentation` 0.15.2
- 도구: helm v4.3.2
- Collector 이미지(4.1, 2026-11-29 확인): `projects.packages.broadcom.com/vsphere/supervisor/vks-standard-packages/3.8.0-20261118/vks-addons-helm/containers/opentelemetry-operator/otelcol-k8s:v0.158.0_vmware.1` (VKS `otel-operator` 차트 `0.122.0+vmware.1-vks.1` 의 `--collector-image`), 매니페스트·설정 blob·레이어 목록만 봤고 실행하지 않았다
