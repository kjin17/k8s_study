# 05. Istio 설치 가이드

## 사전 요구사항

| 항목 | 최소 사양 |
|------|---------|
| Kubernetes | ~~v1.27+~~ → ~~Istio 1.31 기준 v1.32~1.37 지원 (2026-10-16 확인, istio.io Supported Releases)~~ → Istio 1.32 기준 v1.33~1.37 지원, 1.31 은 v1.32~1.37 (2026-11-24 확인, istio.io Supported Releases) |
| kubectl | 클러스터와 동일 버전 |
| CPU | 4코어 이상 (권장) |
| RAM | 8GB 이상 |
| istioctl | Istio 릴리즈와 동일 버전 |

---

## 1단계: istioctl 설치

```bash
# 최신 버전 설치 (Mac)
curl -L https://istio.io/downloadIstio | sh -
cd istio-1.20.x   # ~~1.20.x~~ → ~~2026-10-16 현재 최신 1.31.2, 지원 중 1.31·1.30~~ → 2026-11-24 현재 최신 1.32.0, 지원 중 1.32·1.31·1.30(1.30 은 2026-12-16 종료), 알려진 CVE 없는 판은 1.32.0+·1.31.4+·1.30.8+ (istio.io Supported Releases)
export PATH=$PWD/bin:$PATH

# 또는 Homebrew
brew install istioctl

# 버전 확인
istioctl version
```

---

## 2단계: Kind 클러스터 생성 (로컬 개발)

```bash
# Kind 설정 파일 작성
cat <<EOF > kind-istio.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    kubeadmConfigPatches:
      - |
        kind: InitConfiguration
        nodeRegistration:
          kubeletExtraArgs:
            node-labels: "ingress-ready=true"
    extraPortMappings:
      - containerPort: 80
        hostPort: 80
        protocol: TCP
      - containerPort: 443
        hostPort: 443
        protocol: TCP
  - role: worker
  - role: worker
EOF

kind create cluster --name istio --config kind-istio.yaml
kubectl cluster-info --context kind-istio
```

---

## 3단계: Istio 설치

### 방법 A: istioctl (권장)

```bash
# 사전 검사
istioctl x precheck

# demo 프로필 설치 (학습/개발용 — 모든 기능 포함)
istioctl install --set profile=demo -y

# 설치 확인
kubectl get pods -n istio-system
kubectl get svc -n istio-system
```

**설치 프로필 비교:**

| 프로필 | 용도 | 컴포넌트 |
|--------|------|---------|
| `minimal` | 최소 설치 | istiod만 |
| `default` | 운영 환경 | istiod + ingress gateway |
| `demo` | 학습/개발 | 전체 기능 포함 |
| `preview` | 실험적 기능 | 최신 기능 포함 |
| `ambient` | 사이드카 없는 ambient 모드 | istiod + istio-cni + ztunnel (2026-10-16 추가, 공식 Config Profiles) |
| `remote` / `empty` | 멀티클러스터 원격 / 빈 베이스 | (2026-10-16 추가) |

> 공식 권장은 deployment profile 과 platform profile(`global.platform=gke` 등)을 함께 쓰는 것 (2026-10-16 확인).

### 방법 B: Helm

```bash
helm repo add istio https://blob.istio.io/istio-release/charts
# ~~https://istio-release.storage.googleapis.com/charts~~ → 2026-12-16 에 닫혔다.
#   2026-12-30 에 옛 주소로 helm repo add 를 해 보니 403 으로 실패했고, 위 새 주소는 성공했다.
#   옛 주소를 이미 등록해 둔 PC 는 helm repo add istio <새 주소> --force-update 로 바꾼다.
# (OCI: oci://ghcr.io/istio/release/charts)  — 출처: istio.io/latest/blog/2026/retirement-of-gcp/
helm repo update

# istio-base (CRD)
helm install istio-base istio/base -n istio-system --create-namespace

# istiod
helm install istiod istio/istiod -n istio-system --wait

# Ingress Gateway
helm install istio-ingress istio/gateway -n istio-ingress --create-namespace
```

---

## 4단계: 사이드카 자동 주입 활성화

```bash
# default 네임스페이스에 자동 주입 설정
kubectl label namespace default istio-injection=enabled

# 확인
kubectl get namespace default --show-labels
```

---

## 5단계: 관찰 가능성 애드온 설치

```bash
ISTIO_HOME=~/istio-1.20.x  # 설치 경로

# 전체 애드온 한번에 설치
kubectl apply -f $ISTIO_HOME/samples/addons/

# 개별 설치
kubectl apply -f $ISTIO_HOME/samples/addons/kiali.yaml
kubectl apply -f $ISTIO_HOME/samples/addons/prometheus.yaml
kubectl apply -f $ISTIO_HOME/samples/addons/grafana.yaml
kubectl apply -f $ISTIO_HOME/samples/addons/jaeger.yaml

# 설치 확인
kubectl get pods -n istio-system
```

---

## 설치 확인

```bash
# istiod 상태 확인
kubectl get pods -n istio-system

# 메시 상태 전체 확인
istioctl proxy-status

# 설정 오류 분석
istioctl analyze --all-namespaces
```

---

## 업그레이드

```bash
# 새 버전 istioctl로 업그레이드
istioctl upgrade -y

# 카나리 방식 업그레이드 (운영 환경 권장)
istioctl install --set revision=1-20 -y
kubectl label namespace default istio.io/rev=1-20 --overwrite
```

---

## 삭제

```bash
# Istio 삭제
istioctl uninstall --purge -y

# 네임스페이스 삭제
kubectl delete namespace istio-system

# Kind 클러스터 삭제
kind delete cluster --name istio
```
