# KServe: 모델을 YAML 한 장으로 서비스하기

> 목록: [README.md](README.md) · 작성 2026-12-29 · 기준 판: KServe v0.21.0
> 등급: **[근거]** 출처에 그대로 있는 것, **[추론]** 여러 출처를 엮어 직접 내린 결론. 출처 번호는 맨 아래에 있다.

## 한 줄로

KServe는 학습이 끝난 AI 모델을 Kubernetes에서 HTTP API로 내보내는 플랫폼이다. 사이킷런 같은 전통적인 예측 모델과 LLM 같은 생성형 모델을 같은 방식으로 다룬다. [근거: 1, 2]

## 없으면 무엇이 불편한가

모델 파일 하나를 서비스하려면 직접 챙길 것이 많다. **[추론]**

- 모델 파일을 S3나 Hugging Face에서 내려받는 단계
- 프레임워크에 맞는 서버 이미지 고르기
- Deployment, Service, Ingress(또는 HTTPRoute), HPA를 각각 쓰고 서로 맞추기
- 새 모델을 일부 트래픽에만 먼저 내보내는 장치
- 모델마다 제각각인 요청 형식

KServe에서는 「모델 형식」과 「모델 위치」만 적은 `InferenceService` 하나를 만든다. 나머지 리소스는 컨트롤러가 만든다. [근거: 3, 4]

## 어떻게 동작하나

아래는 Standard 모드에 Gateway API를 쓸 때의 흐름이다.

```mermaid
flowchart LR
  U["사용자"] -->|"InferenceService 적용"| C["KServe 컨트롤러"]
  R["ClusterServingRuntime<br/>(형식별 서버 틀)"] -.->|"형식에 맞는 것 선택"| C
  C -->|"생성"| D["Deployment"]
  C -->|"생성"| S["Service"]
  C -->|"생성"| H["HTTPRoute"]
  C -->|"생성"| A["HPA 또는<br/>KEDA ScaledObject"]
  A -.->|"복제본 수 조절"| D
  D --> P
  subgraph P["모델 서버 Pod"]
    I["init: storage-initializer<br/>모델 내려받기"] --> M["모델 서버<br/>/mnt/models 읽기"]
  end
  ST[("S3 · GCS · Hugging Face 등")] --> I
  Q["요청"] --> H --> S --> P
```

- **ServingRuntime / ClusterServingRuntime**: 모델 형식별 Pod 틀이다. 서버 이미지와 지원 형식이 적혀 있다. 둘의 차이는 네임스페이스 범위냐 클러스터 범위냐뿐이다. [근거: 5]
- **storage-initializer**: 모델을 내려받아 모델 서버에 넘겨주는 init 컨테이너다. [근거: 6]
- **배포 모드 두 가지**: Standard는 일반 Deployment를 쓴다. Knative는 요청 수에 따라 늘고 줄며 0까지 내려간다. 공식 문서는 생성형 모델에 Standard를 권한다. [근거: 3, 7]
- **LLM 전용 CRD**: `LLMInferenceService`가 따로 있다. 접두사 캐시를 고려한 라우팅, prefill과 decode 분리, 여러 노드 추론이 필요할 때 쓴다. [근거: 4, 8]

## 맛보기

> **돌려 보지 않음.** 공식 설치 문서의 명령을 옮겼고, 차트 v0.21.0을 `helm template`으로 렌더링해 옵션 이름과 결과만 확인했다. 기대 결과는 공식 문서와 소스 코드 기준이다.

필요한 것은 둘이다.

- **Kubernetes 1.34 이상.** KServe 자체는 1.32 이상이면 되지만, 아래 예시의 cert-manager 1.22가 지원하는 범위가 1.34부터다. 1.33이라면 cert-manager 1.21을 쓴다. 1.32를 지원하는 cert-manager 판은 지금 유지보수 목록에 없다. [근거: 3, 20]
- **cert-manager.** KServe 설치 안내는 1.15.0 이상, 의존성 문서는 1.17.0 이상으로 적는다. 높은 쪽에 맞추면 둘 다 만족한다. [근거: 3, 18]

Ingress 컨트롤러나 Gateway는 깔지 않고 `port-forward`로만 확인하는 구성이다.

```bash
# 1) cert-manager (웹훅 인증서용)
helm install cert-manager oci://quay.io/jetstack/charts/cert-manager --version v1.22.0 \
  -n cert-manager --create-namespace --set crds.enabled=true --wait

# 2) KServe: CRD → 컨트롤러 → 서빙 런타임
helm install kserve-crd oci://ghcr.io/kserve/charts/kserve-crd --version v0.21.0 \
  -n kserve --create-namespace
helm install kserve-resources oci://ghcr.io/kserve/charts/kserve-resources --version v0.21.0 \
  -n kserve --set kserve.controller.deploymentMode=Standard --wait
helm install kserve-runtime-configs oci://ghcr.io/kserve/charts/kserve-runtime-configs --version v0.21.0 \
  -n kserve --set kserve.servingruntime.enabled=true --wait

# 3) 붓꽃 분류 모델 올리기 (GPU 필요 없음)
kubectl create namespace kserve-test
kubectl apply -f - <<'EOF'
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: sklearn-iris
  namespace: kserve-test
spec:
  predictor:
    model:
      modelFormat:
        name: sklearn
      storageUri: gs://kfserving-examples/models/sklearn/1.0/model
      resources:
        requests: {cpu: 100m, memory: 512Mi}
        limits: {cpu: "1", memory: 1Gi}
EOF

# 4) 확인
kubectl get clusterservingruntimes                    # kserve-sklearnserver 가 보여야 한다
kubectl get inferenceservice sklearn-iris -n kserve-test   # READY 가 True
kubectl port-forward -n kserve-test svc/sklearn-iris-predictor 8080:80
# 다른 터미널에서
curl -s -H 'Content-Type: application/json' \
  -d '{"instances": [[6.8, 2.8, 4.8, 1.4], [6.0, 3.4, 4.5, 1.6]]}' \
  http://localhost:8080/v1/models/sklearn-iris:predict
# 기대: {"predictions": [1, 1]}
```

걸리기 쉬운 곳 네 가지다.

1. **기본 모드는 Knative다.** `kserve-resources` 차트의 `deploymentMode` 기본값이 `Knative`라, Knative 없이 쓰려면 위처럼 `Standard`를 꼭 적는다. [근거: 3, 9]
2. **런타임은 따로 켠다.** `kserve-resources`는 컨트롤러만 깐다. `kserve-runtime-configs`도 `kserve.servingruntime.enabled=true`가 없으면 런타임을 만들지 않는다. 렌더링해 보니 옵션이 없으면 `ClusterServingRuntime`이 0개, 있으면 14개였다. [근거: 9, 10]
3. **`control-plane` 라벨이 붙은 네임스페이스에는 올리지 않는다.** 웹훅이 이런 네임스페이스를 건너뛰어 모델 내려받기가 빠지고, Pod는 `/mnt/models`를 못 찾아 실패한다. [근거: 11]
4. **Restricted Pod 보안을 강제하는 네임스페이스에서는 거부될 수 있다.** 렌더링한 sklearn 런타임과 storage-initializer에는 `seccompProfile`이 없고, Restricted는 이 값을 요구한다. `spec.predictor.securityContext.seccompProfile.type: RuntimeDefault`를 더하면 이 항목은 채워진다. **[추론]** (9와 12를 대조, 실측하지 않음) 기본 개념은 [`../podsecurity_admission.md`](../podsecurity_admission.md)에 있다.

## 보안 공지: `storageUri`로 내부 주소에 요청 보내기 (2027-01-01 확인)

v0.21.0에는 알려진 높음(High) 등급 결함이 있다. `InferenceService`를 만들 수 있는 사용자가 `storageUri`에 내부 `http(s)://` 주소를 적으면, storage-initializer가 클러스터 안에서 그 주소로 요청을 보낸다(SSRF, GHSA-9qqf-96g5-8234). 공지는 Pod를 만들 권한이 없는 사용자도 이 길로 내부 서비스에 닿는 것을 보였고, 클라우드 메타데이터 주소도 같은 경로로 닿을 수 있다고 적는다. [근거: 21]

- **영향받는 판**: 공지에는 0.5.0 이상이고, 고친 판 칸은 비어 있다. [근거: 21]
- **고친 코드**: 수정 커밋은 v0.22.0-rc0부터 들어 있다. v0.21.0과 `release-0.21` 브랜치에는 없다. 그래서 오늘 기준으로 수정이 든 정식 판은 없고, 0.22는 아직 사전 판(rc1)이다. [근거: 16, 22]
- **0.22로 올릴 때 걸릴 것**: 수정된 코드는 `http(s)://` 모델 주소가 사설 IP이거나, 이름이 `.svc`·`.cluster.local`·`.internal`로 끝나거나, 이름을 풀어 보니 사설 IP이면 거절한다. 사내 파일 서버에서 `http(s)://`로 모델을 받는 곳은 모델을 못 받게 된다. 이 검사를 끄는 운영용 설정은 v0.22.0-rc1의 해당 코드에서 찾지 못했다. [근거: 22, 23]
- **그때까지 할 수 있는 것**: `InferenceService`를 만들고 고치는 권한을 믿는 사용자로 좁힌다. 모델을 받는 Pod가 나갈 수 있는 곳을 NetworkPolicy 등으로 제한한다. 공지에 적힌 방법은 아니고 시험하지도 않았다. **[추론]**

## 언제 쓰고 언제 안 쓰나

아래 판단은 **[추론]**이고, 괄호에 적은 사실만 출처가 있다.

**잘 맞는 경우**

- 모델이 여러 개이고 프레임워크도 섞여 있어서, 배포 방식을 하나로 맞추고 싶을 때
- 새 모델을 일부 트래픽으로 시험하고 싶을 때 (Standard 모드의 `spec.canary`는 0.20부터 있고 단일 모델 서빙에서만 된다. Gateway API에서 비율대로 나누는 것은 0.21부터다. Ingress로는 나누지 않는다 [근거: 13])
- 가끔만 쓰는 예측 모델을 0개까지 줄이고 싶을 때 (Knative 모드 [근거: 7])

**굳이 필요 없는 경우**

- 모델이 하나뿐이고 바뀔 일도 드물 때. 모델 서버를 Deployment로 직접 띄우는 편이 구성 요소가 적다
- 학습이나 배치 작업이 목적일 때. KServe는 추론용이다. 학습은 [`../gpu/07-kubeflow-trainer.md`](../gpu/07-kubeflow-trainer.md)를 본다
- Standard 모드의 `InferenceService`로 HTTP 요청이 오면 0에서 깨어나길 기대할 때 (지원하지 않는다 [근거: 3])

## 비슷한 도구와 차이

| 도구 | 하는 일 | KServe와의 관계 |
|---|---|---|
| vLLM | LLM 추론 엔진 | 경쟁이 아니라 부품이다. KServe가 vLLM이 든 Pod를 배포하고 관리한다 [근거: 1, 14] |
| llm-d | Kubernetes용 분산 LLM 서빙 틀 | `LLMInferenceService`가 llm-d를 바탕으로 만들어졌다 [근거: 8] |
| KubeRay `RayService` | Ray 클러스터를 띄우고 그 위에 Ray Serve 앱을 올림 | 서빙 로직을 파이썬 코드로 짜거나 이미 Ray를 쓰면 이쪽, 모델 파일만 주고 표준 API를 받고 싶으면 KServe가 자연스럽다 **[추론]**. 자세히: [`../kuberay/04_rayservice.md`](../kuberay/04_rayservice.md) |
| Knative Serving | 요청 수에 따라 늘고 주는 범용 앱 실행 | KServe Knative 모드의 바탕이다. 모델 내려받기나 추론 형식은 KServe가 더한다 [근거: 6, 7, 19] |

## VKS 애드온에 있나

이 리포의 [VKS 애드온 목차](../vks-addons/CURRICULUM.md)에는 KServe 절이 없다(2026-12-29 확인). VKS에 올린다면 위처럼 업스트림 차트로 직접 설치하는 쪽이 된다. 미리 필요한 cert-manager는 [`../vks-addons/01-cert-manager.md`](../vks-addons/01-cert-manager.md)에 있다. **[추론]**

## 프로젝트 정보

| 항목 | 값 |
|---|---|
| CNCF 단계 | Incubating (2025-09-29 합류) [근거: 15] |
| 시작 | 2019년 KFServing으로 공개, 2021-09-27 KServe로 이름을 바꾸고 독립 GitHub 조직으로 옮김 [근거: 19] |
| 라이선스 | Apache-2.0 [근거: 1] |
| 최신 정식 판 | v0.21.0 (2026-09-25). 다음 판은 v0.22.0-rc1 (2026-12-09) [근거: 16] |
| 주요 API | `InferenceService` v1beta1. `LLMInferenceService`는 v0.21.0 CRD에서 v1alpha1과 v1alpha2를 모두 받고 v1alpha2로 저장한다 [근거: 4, 17] |
| 확인 날짜 | 2026-12-29 |

문서끼리 어긋나는 곳이 둘 있다.

- v0.21.0 README는 Standard 설치가 카나리를 지원하지 않는다고 적지만, 0.21 공식 문서는 `spec.canary`를 설명한다. 이 글은 더 구체적인 공식 문서를 따랐다. [근거: 1, 13]
- 이름을 바꾼 때를 CNCF 블로그는 2022년 9월로 적지만, 프로젝트가 낸 공지는 2021-09-27이다. 이 글은 프로젝트 공지를 따랐다. [근거: 2, 19]

## 출처

따로 적지 않은 것은 모두 2026-12-29에 확인했다.

1. KServe 리포 README와 라이선스, v0.21.0: <https://github.com/kserve/kserve/tree/v0.21.0>
2. CNCF 블로그, KServe becomes a CNCF incubating project: <https://www.cncf.io/blog/2025/11/11/kserve-becomes-a-cncf-incubating-project/>
3. Kubernetes Deployment 설치 안내(Standard): <https://kserve.github.io/website/docs/admin-guide/kubernetes-deployment>
4. Control Plane: <https://kserve.github.io/website/docs/concepts/architecture/control-plane>
5. Serving Runtime: <https://kserve.github.io/website/docs/concepts/resources/servingruntime>
6. Storage 개요: <https://kserve.github.io/website/docs/model-serving/storage/overview>
7. Knative 모드 설치 안내: <https://kserve.github.io/website/docs/admin-guide/serverless>
8. LLMInferenceService 개요: <https://kserve.github.io/website/docs/model-serving/generative-inference/llmisvc/llmisvc-overview>
9. 공식 차트 `kserve-resources`·`kserve-runtime-configs` v0.21.0 (`oci://ghcr.io/kserve/charts/`), helm으로 받아 렌더링
10. KServe 설치(Helm): <https://kserve.github.io/website/docs/install/kserve-install>
11. 첫 예측 모델 배포: <https://kserve.github.io/website/docs/getting-started/predictive-first-isvc>
12. Kubernetes Pod Security Standards: <https://kubernetes.io/docs/concepts/security/pod-security-standards/>
13. Canary Rollout Strategy: <https://kserve.github.io/website/docs/model-serving/predictive-inference/rollout-strategies/canary>
14. 첫 LLM 배포: <https://kserve.github.io/website/docs/getting-started/genai-first-isvc>
15. CNCF 프로젝트 페이지: <https://www.cncf.io/projects/kserve/>
16. 릴리스 목록: <https://github.com/kserve/kserve/releases>
17. LLMInferenceService CRD, v0.21.0: <https://github.com/kserve/kserve/blob/v0.21.0/config/crd/full/llmisvc/serving.kserve.io_llminferenceservices.yaml>
18. 설치 의존성: <https://kserve.github.io/website/docs/install/dependencies>
19. KServe: The next generation of KFServing (2021-09-27): <https://kserve.github.io/website/blog/kfserving-transition>
20. cert-manager 지원 판과 Kubernetes 범위: <https://cert-manager.io/docs/releases/>
21. 보안 공지 GHSA-9qqf-96g5-8234 (2026-10-07 공개, 2027-01-01 확인): <https://github.com/kserve/kserve/security/advisories/GHSA-9qqf-96g5-8234>
22. 수정 커밋 cf14d1f (2027-01-01 확인): <https://github.com/kserve/kserve/commit/cf14d1fa296f6b7c1bec25f3dbac58c2c16a68fe>
23. 모델 주소 검사 코드, v0.22.0-rc1 (2027-01-01 확인): <https://github.com/kserve/kserve/blob/v0.22.0-rc1/python/storage/kserve_storage/kserve_storage.py>, <https://github.com/kserve/kserve/blob/v0.22.0-rc1/pkg/utils/http_storage.go>
