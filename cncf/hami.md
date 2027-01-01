# HAMi: GPU 한 장을 메모리 단위로 나눠 쓰기

> 목록: [README.md](README.md) · 작성 2026-12-30 · 기준 판: HAMi v2.11.1 (공식 문서는 v2.11.0판)
> 등급: **[근거]** 출처에 그대로 있는 것, **[추론]** 여러 출처를 엮어 직접 내린 결론. 출처 번호는 맨 아래에 있다.

## 한 줄로

HAMi는 GPU 한 장을 여러 Pod가 「메모리 몇 MiB, 연산 몇 %」씩 나눠 쓰게 하고, 컨테이너 안에서 그 한도를 지키게 하는 도구다. 애플리케이션 코드는 고치지 않는다. NVIDIA 말고도 AMD, Huawei Ascend 등 여러 회사의 가속기를 다룬다. [근거: 1, 2, 3]

이름은 Heterogeneous AI Computing Virtualization Middleware의 줄임말이고, 예전 이름은 `k8s-vGPU-scheduler`다. [근거: 1]

## 없으면 무엇이 불편한가

Kubernetes의 기본 방식(device plugin)은 GPU를 개수로만 센다. `nvidia.com/gpu: 1`은 한 장을 통째로 준다는 뜻이다. 스케줄러는 메모리가 얼마나 남았는지 모른다. [근거: 4]

그래서 이런 일이 생긴다. **[추론]**

- 메모리 6GB만 쓰는 추론 서버가 80GB짜리 GPU 한 장을 독차지한다
- time-slicing으로 나누면 여러 Pod가 함께 뜨지만 메모리 한도가 없어서, 하나가 많이 쓰면 옆 Pod까지 메모리 부족에 빠진다
- MIG로 나누면 격리는 확실하지만 지원하는 GPU가 정해져 있고 크기도 정해진 조각 중에서 골라야 한다

time-slicing, MIG, MPS가 각각 무엇인지는 [`../gpu/04-gpu-sharing.md`](../gpu/04-gpu-sharing.md)에 자세히 있다. HAMi는 그 문서에 없는 네 번째 방법이다.

## 어떻게 동작하나

NVIDIA GPU에서 `nvidia.com/gpumem: 3000`을 적은 Pod가 뜨는 과정이다.

```mermaid
flowchart LR
  U["Pod 생성<br/>gpumem: 3000"] --> W["MutatingWebhook<br/>schedulerName을<br/>hami-scheduler로 바꿈"]
  W --> S["HAMi 스케줄러<br/>3000MiB가 남은<br/>노드와 GPU를 고름"]
  N["노드 annotation<br/>GPU별 메모리·연산·모델"] -.->|"읽기"| S
  S -->|"고른 GPU와 몫을<br/>Pod annotation에 기록"| D["HAMi device plugin<br/>(GPU 노드마다)"]
  D -->|"GPU·libvgpu.so·한도 전달"| P
  subgraph P["컨테이너"]
    A["앱"] -->|"CUDA 호출"| L["HAMi-core<br/>(libvgpu.so)"]
  end
  L -->|"한도 안이면 통과"| G["GPU"]
  L -.->|"넘으면 메모리 부족 오류"| A
```

[근거: 5, 6]

- **개수 부풀리기**: device plugin이 GPU 한 장을 기본 10개로 알린다. 한 장에 컨테이너가 10개까지 함께 올라갈 수 있다는 뜻이다. [근거: 4, 7]
- **메모리 한도**: HAMi-core가 메모리 할당 호출을 가로채고, 한도를 넘으면 그 컨테이너에만 `CUDA_ERROR_OUT_OF_MEMORY`를 돌려준다. 컨테이너 안의 `nvidia-smi`에도 한도만큼만 보인다. [근거: 8]
- **연산 한도**: GPU에 일을 보내는 호출을 잠깐씩 기다리게 해서 평균 사용률을 맞춘다. 연산 유닛을 따로 떼어 두는 것이 아니어서, 바쁜 이웃의 영향을 완전히 막지는 못한다(best effort). [근거: 8]

## 맛보기

> **돌려 보지 않음.** GPU 노드가 없어 공식 문서의 명령을 옮겼고, 차트 2.11.1을 아래 값으로 `helm template` 렌더링해 옵션과 결과만 확인했다. 기대 결과는 공식 문서 기준이다.

전제는 이렇다. 드라이버와 Container Toolkit은 NVIDIA GPU Operator가 관리한다. 호스트에 직접 깔았다면 값이 달라지므로 HAMi 준비 문서의 표를 본다. [근거: 9]

- **Kubernetes 1.32~1.36.** HAMi 자체는 1.23 이상이면 되지만, HAMi 문서가 예로 드는 GPU Operator v26.3.3의 검증 범위가 여기까지다. 배포판에 따라 다른 곳도 있으니(예: Canonical MicroK8s는 1.33~1.35) 지원표를 함께 본다. [근거: 9, 10]
- **네임스페이스 두 개에 `privileged` 라벨.** 렌더링해 보니 HAMi device plugin은 `privileged: true`, `hostPID: true`, `hostPath` 볼륨을 쓴다. Pod Security Admission이 baseline이나 restricted를 강제하는 클러스터라면 라벨이 없을 때 이 Pod가 거부된다. GPU Operator도 같은 라벨을 요구한다. [근거: 10, 11, 12] 기본 개념은 [`../podsecurity_admission.md`](../podsecurity_admission.md)에 있다.

```bash
# 1) 네임스페이스
for ns in gpu-operator hami-system; do
  kubectl create namespace $ns
  kubectl label namespace $ns pod-security.kubernetes.io/enforce=privileged
done

# 2) GPU Operator: 자체 device plugin 은 끈다 (HAMi 것과 겹친다)
helm repo add nvidia https://helm.ngc.nvidia.com/nvidia
helm repo add hami-charts https://project-hami.github.io/HAMi/
helm repo update
helm install gpu-operator nvidia/gpu-operator --version v26.3.3 -n gpu-operator \
  --set devicePlugin.enabled=false --set cdi.enabled=false --wait
kubectl get runtimeclass nvidia      # 있어야 다음으로 간다

# 3) HAMi 가 맡을 GPU 노드에 라벨
kubectl label node <GPU 노드> gpu=on

# 4) HAMi
cat > hami-values.yaml <<'YAML'
devices:
  nvidia:
    runtimeClassName: nvidia
devicePlugin:
  deviceListStrategy: envvar
  nvidiaDriverRoot: /run/nvidia/driver   # Operator 가 깐 드라이버 위치
  gpuOperatorToolkitReady:
    enabled: true
YAML
helm install hami hami-charts/hami --version 2.11.1 -n hami-system -f hami-values.yaml
kubectl get pods -n hami-system      # hami-scheduler, hami-device-plugin 이 Running

# 5) 3000MiB 만 받는 Pod
kubectl create namespace hami-test
kubectl label namespace hami-test pod-security.kubernetes.io/enforce=baseline
kubectl apply -f - <<'YAML'
apiVersion: v1
kind: Pod
metadata:
  name: gpu-pod
  namespace: hami-test
spec:
  containers:
  - name: main
    image: ubuntu:22.04
    command: ["sleep", "86400"]
    resources:
      limits:
        nvidia.com/gpu: 1          # GPU 한 장에서
        nvidia.com/gpumem: 3000    # 3000MiB 만 (단위 글자 없이 숫자만)
YAML

# 6) 확인
kubectl wait -n hami-test --for=condition=Ready pod/gpu-pod --timeout=120s
kubectl get pod gpu-pod -n hami-test -o jsonpath='{.spec.schedulerName}{"\n"}'  # hami-scheduler
kubectl exec -n hami-test gpu-pod -- nvidia-smi    # 전체 메모리가 3000MiB 로 보인다
```

걸리기 쉬운 곳 다섯 가지다.

1. **device plugin은 노드마다 하나만.** HAMi와 NVIDIA의 device plugin은 둘 다 `nvidia.com/gpu`를 등록해서 충돌한다. 꼭 함께 써야 하면 HAMi 쪽 자원 이름을 `hami.io/gpu` 등으로 바꾼다. [근거: 9, 13]
2. **`nvidia.com/gpu: 1`만 적으면 여전히 한 장 전체다.** `gpumem`을 같이 적어야 나눠 쓴다. `nvidia.com/gpu: 2`는 같은 GPU의 두 조각이 아니라 서로 다른 GPU 두 장이다. [근거: 7, 13]
3. **`gpumem`만 적으면 연산 한도는 없다.** 연산도 나누려면 `nvidia.com/gpucores: 30`처럼 적는다. 이때도 기본 설정에서는 같은 GPU에서 우선순위가 같거나 높은 다른 컨테이너가 일할 때만 한도가 걸린다. 항상 걸려면 `force` 모드를 쓴다. [근거: 7, 8]
4. **`gpu=on` 라벨이 없으면 device plugin이 뜨지 않는다.** 차트의 기본 nodeSelector가 이 라벨이다. [근거: 9, 11]
5. **GPU Operator 25.10부터는 `runtimeClassName: nvidia`를 적는다.** 이 판부터 CDI가 기본으로 켜지면서 Operator가 `nvidia` 런타임을 기본 런타임으로 두지 않는다. 위 예시는 CDI를 껐지만 HAMi 문서가 안내하는 대로 이 값을 함께 적었다. HAMi 값에 적으면, `runtimeClassName`을 따로 적지 않은 GPU Pod에는 웹훅이 같은 값을 넣어 준다. 다른 스케줄러를 `schedulerName`에 적었거나 `hami.io/webhook: ignore` 라벨이 붙은 Pod·네임스페이스는 웹훅이 건너뛴다. [근거: 9, 11, 14, 15, 23]

## 언제 쓰고 언제 안 쓰나

아래 판단은 **[추론]**이고, 괄호에 적은 사실만 출처가 있다.

**잘 맞는 경우**

- 작은 추론 서버나 개발용 노트북이 많고, 하나하나는 GPU 메모리의 일부만 쓸 때
- MIG를 지원하지 않는 GPU를 나누고 싶을 때 (NVIDIA는 드라이버 440 이상이면 된다 [근거: 13])
- 여러 회사의 가속기를 비슷한 방식으로 요청하고 싶을 때 (기능은 장치마다 다르다. 지원표를 먼저 본다 [근거: 3])

**맞지 않는 경우**

- **서로 믿지 못하는 사용자끼리 나눌 때.** HAMi의 한도는 컨테이너 안에 끼워 넣은 라이브러리가 지키는 것이라 보안 경계가 아니다. Pod를 만드는 사람이 환경 변수 `CUDA_DISABLE_CONTROL=true`를 넣으면 한도가 풀린다. 공식 문서도 하드웨어 격리가 필요하면 MIG를 쓰라고 한다. [근거: 8, 13]
- 학습처럼 GPU를 통째로 계속 쓰는 작업뿐일 때. 나눌 것이 없으니 구성 요소만 늘어난다
- KubeVirt나 Kata Containers로 돌리는 워크로드 (지원하지 않는다 [근거: 13])

## 비슷한 도구와 차이

| 도구 | GPU를 나누는 방법 | HAMi와의 차이 |
|---|---|---|
| NVIDIA time-slicing | 시간을 나눠 번갈아 씀 | 메모리 한도가 없다. HAMi는 같은 식으로 나누면서 컨테이너별 메모리·연산 한도를 더한다 [근거: 6, 7] |
| NVIDIA MPS | 여러 프로세스를 동시에 실행 | device plugin으로 쓰면 몫이 모두 똑같이 1/N이다([GPU 04절](../gpu/04-gpu-sharing.md) 3.3). HAMi는 Pod마다 크기를 다르게 적는다 [근거: 7] |
| NVIDIA MIG | 하드웨어를 정해진 크기로 자름 | 격리가 더 강한 대신 지원 GPU와 크기가 정해져 있다. HAMi가 MIG 조각을 필요할 때 만들어 주는 동적 MIG 모드도 있다 [근거: 13, 16] |
| Kubernetes DRA | 장치를 요청하고 배정하는 표준 API | 역할이 다르다. DRA는 「누구에게 얼마를 줄지」를 정하고, 컨테이너가 실제로 넘지 못하게 막는 일은 하지 않는다. HAMi-DRA를 쓰면 요청은 DRA로, 한도는 HAMi-core로 처리한다 [근거: 4, 17]. DRA 자체는 [GPU 05절](../gpu/05-dra.md) |
| Volcano, KAI Scheduler | 갱 스케줄링과 큐가 있는 스케줄러 | 이미 쓰고 있다면 HAMi를 따로 깔지 않는다. HAMi-core를 각자의 방식으로 끼워 쓴다 [근거: 18]. 큐와 갱 스케줄링은 [GPU 09절](../gpu/09-gang-scheduling-queues.md) |

이름이 비슷한 **NVIDIA vGPU**와는 다른 것이다. NVIDIA vGPU는 GPU 한 장을 여러 가상 머신이 함께 쓰게 하는 NVIDIA 소프트웨어이고 [근거: 19], HAMi 문서에서 말하는 vGPU는 컨테이너가 받는 GPU 몫을 가리킨다. [근거: 13]

HAMi-DRA는 Kubernetes 1.34 이상, `DRAConsumableCapacity` 기능 게이트, CDI가 필요하고, 웹훅 인증서용으로 cert-manager를 깔거나 인증서를 직접 넣는다. 이 게이트는 1.34와 1.35에서는 기본으로 꺼져 있고 1.36부터 켜져 있다. 조건이 하나라도 빠지면 이 글에서 설명한 기본 방식을 쓴다. [근거: 17, 18]

## VKS 애드온에 있나

이 리포의 [VKS 애드온 목차](../vks-addons/CURRICULUM.md)에는 HAMi 절이 없다(2026-12-30 확인). VKS에 올린다면 위처럼 업스트림 차트를 직접 설치하는 쪽이 된다. **[추론]**

바탕이 되는 GPU Operator는 애드온에 있다([`../vks-addons/28-gpu-operator.md`](../vks-addons/28-gpu-operator.md)). 그 애드온은 자체 device plugin이 기본으로 켜져 있으므로 HAMi를 올리려면 `devicePlugin.enabled: false`로 꺼야 한다. 이 조합이 지원되는지는 확인하지 못했다. **[추론]**

## 프로젝트 정보

| 항목 | 값 |
|---|---|
| CNCF 단계 | Incubating. 2024-08-21 Sandbox로 합류, 2026-07-02 승격 (공식 발표 글은 2026-07-15) [근거: 2, 20] |
| 라이선스 | Apache-2.0 [근거: 1] |
| 최신 정식 판 | v2.11.1 (2026-12-01) [근거: 21] |
| 함께 보는 하위 프로젝트 | HAMi-core(한도를 지키는 라이브러리), HAMi-DRA(DRA 연결, 최신 0.2.4), HAMi-WebUI(화면) [근거: 2, 17, 22] |
| 확인 날짜 | 2026-12-30 |

## 출처

모두 2026-12-30에 확인했다. 공식 문서 주소는 최신 판을 보여 주므로 나중에는 내용이 달라질 수 있다.

1. HAMi 리포 README와 라이선스, v2.11.1: <https://github.com/Project-HAMi/HAMi/tree/v2.11.1>
2. CNCF 블로그, HAMi becomes a CNCF incubating project (2026-07-15): <https://www.cncf.io/blog/2026/07/15/hami-becomes-a-cncf-incubating-project/>
3. 지원 장치 표: <https://project-hami.io/docs/userguide/device-supported>
4. Device Plugin and DRA: <https://project-hami.io/docs/core-concepts/device-plugin-and-dra>
5. Architecture: <https://project-hami.io/docs/core-concepts/architecture>
6. GPU Virtualization Principles: <https://project-hami.io/docs/core-concepts/gpu-virtualization>
7. Device sharing: <https://project-hami.io/docs/key-features/device-sharing>
8. Device resource isolation: <https://project-hami.io/docs/key-features/device-resource-isolation>
9. Prerequisites: <https://project-hami.io/docs/installation/prerequisites>
10. NVIDIA GPU Operator 26.3 지원표와 설치 안내: <https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/26.3/platform-support.html>, <https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/26.3/getting-started.html>
11. 공식 차트 `hami` 2.11.1 (`https://project-hami.github.io/HAMi/`), helm으로 받아 렌더링. 소스: <https://github.com/Project-HAMi/HAMi/tree/v2.11.1/charts/hami>
12. Kubernetes Pod Security Standards: <https://kubernetes.io/docs/concepts/security/pod-security-standards/>
13. FAQ: <https://project-hami.io/docs/faq>
14. Troubleshooting, GPU Operator 25.10+: <https://project-hami.io/docs/troubleshooting>
15. 웹훅의 NVIDIA 처리 코드, v2.11.1: <https://github.com/Project-HAMi/HAMi/blob/v2.11.1/pkg/device/nvidia/device.go>
16. 동적 MIG: <https://project-hami.io/docs/userguide/nvidia-device/dynamic-mig-support>
17. CNCF 블로그, Does Kubernetes DRA replace HAMi? (2026-08-07): <https://www.cncf.io/blog/2026/08/07/does-kubernetes-dra-replace-hami/>
18. Choose your setup: <https://project-hami.io/docs/get-started/choose-your-setup>
19. NVIDIA vGPU 소프트웨어 문서: <https://docs.nvidia.com/vgpu/index.html>
20. CNCF 프로젝트 페이지: <https://www.cncf.io/projects/hami/>
21. 릴리스 목록: <https://github.com/Project-HAMi/HAMi/releases>
22. HAMi-DRA 릴리스 목록: <https://github.com/Project-HAMi/HAMi-DRA/releases>
23. 웹훅의 대상 Pod 판단 코드와 차트 템플릿, v2.11.1 (2027-01-01 확인): <https://github.com/Project-HAMi/HAMi/blob/v2.11.1/pkg/scheduler/webhook.go>, <https://github.com/Project-HAMi/HAMi/blob/v2.11.1/charts/hami/templates/scheduler/webhook.yaml>
