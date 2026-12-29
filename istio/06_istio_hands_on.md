# 06. Istio 실습 예제

## 실습 환경 준비

```bash
# 네임스페이스 자동 주입 활성화 확인
kubectl get namespace default --show-labels | grep istio-injection

# 없으면 활성화
kubectl label namespace default istio-injection=enabled
```

---

## 실습 1: Bookinfo 샘플 앱 배포

Istio 공식 샘플 앱입니다. 4개 마이크로서비스로 구성됩니다.

```
[사용자] → [productpage] → [details]
                        → [reviews v1/v2/v3] → [ratings]
```

### 1-1. 배포

```bash
ISTIO_HOME=~/istio-1.20.x

kubectl apply -f $ISTIO_HOME/samples/bookinfo/platform/kube/bookinfo.yaml

# 파드 상태 확인 (각 파드에 2개 컨테이너: app + istio-proxy)
kubectl get pods
kubectl get services
```

### 1-2. Gateway 설정

```bash
kubectl apply -f $ISTIO_HOME/samples/bookinfo/networking/bookinfo-gateway.yaml

# Ingress Gateway IP 확인
kubectl get svc istio-ingressgateway -n istio-system

# 접속 URL 설정
export INGRESS_HOST=$(kubectl get svc istio-ingressgateway -n istio-system -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
export INGRESS_PORT=$(kubectl get svc istio-ingressgateway -n istio-system -o jsonpath='{.spec.ports[?(@.name=="http2")].port}')
export GATEWAY_URL=$INGRESS_HOST:$INGRESS_PORT

# 접속 테스트
curl -s "http://$GATEWAY_URL/productpage" | grep -o "<title>.*</title>"
```

### 1-3. DestinationRule 적용

```bash
# 서브셋(v1/v2/v3) 정의
kubectl apply -f $ISTIO_HOME/samples/bookinfo/networking/destination-rule-all.yaml

# 확인
kubectl get destinationrules
```

---

## 실습 2: 트래픽 라우팅

### 2-1. 모든 트래픽을 v1으로 고정

```bash
kubectl apply -f $ISTIO_HOME/samples/bookinfo/networking/virtual-service-all-v1.yaml

# 브라우저에서 새로고침 → reviews에 별점 없음 (v1)
curl -s "http://$GATEWAY_URL/productpage" | grep -o "glyphicon.*"
```

### 2-2. 특정 사용자(jason)에게만 v2 제공

```bash
kubectl apply -f $ISTIO_HOME/samples/bookinfo/networking/virtual-service-reviews-test-v2.yaml

# jason으로 로그인 → 별점 보임 (v2)
# 다른 사용자 → 별점 없음 (v1)
```

### 2-3. 가중치 기반 트래픽 분할 (카나리)

```bash
# reviews: v1 50% / v3 50%
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts:
    - reviews
  http:
    - route:
        - destination:
            host: reviews
            subset: v1
          weight: 50
        - destination:
            host: reviews
            subset: v3
          weight: 50
EOF

# 반복 요청으로 v1(별점 없음) / v3(빨간 별점) 교차 확인
for i in {1..10}; do curl -s "http://$GATEWAY_URL/productpage" | grep -c "glyphicon-star"; done
```

---

## 실습 3: 장애 주입 (Fault Injection)

### 3-1. 지연 주입 (Delay)

```bash
# jason 사용자 요청에 ratings 서비스 7초 지연 주입
kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: ratings
spec:
  hosts:
    - ratings
  http:
    - match:
        - headers:
            end-user:
              exact: jason
      fault:
        delay:
          percentage:
            value: 100.0
          fixedDelay: 7s
      route:
        - destination:
            host: ratings
            subset: v1
    - route:
        - destination:
            host: ratings
            subset: v1
EOF

# jason으로 로그인 후 productpage 접속 → 7초 지연 또는 타임아웃 오류 확인
```

### 3-2. HTTP 에러 주입

```bash
# jason 사용자 요청에 ratings 500 에러 주입
kubectl apply -f $ISTIO_HOME/samples/bookinfo/networking/virtual-service-ratings-test-abort.yaml
```

---

## 실습 4: mTLS 확인

```bash
# 네임스페이스 STRICT mTLS 적용
kubectl apply -f - <<EOF
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: default
spec:
  mtls:
    mode: STRICT
EOF

# mTLS 상태 확인: "Workload mTLS mode: STRICT" 가 나오면 적용된 것
# ~~istioctl x check-inject -n default~~ → 사이드카 주입을 보는 명령이라 mTLS 는 알 수 없다 (2026-12-30 정정)
export RATINGS_POD=$(kubectl get pod -l app=ratings -o jsonpath='{.items[0].metadata.name}')
istioctl x describe pod $RATINGS_POD

# Kiali에서 자물쇠 아이콘으로 mTLS 암호화 상태 확인
istioctl dashboard kiali
```

---

## 실습 5: 관찰 가능성 확인

```bash
# 트래픽 생성
for i in {1..100}; do
  curl -s "http://$GATEWAY_URL/productpage" > /dev/null
  sleep 0.1
done

# 각 대시보드 오픈
istioctl dashboard kiali      # 서비스 토폴로지
istioctl dashboard grafana    # 메트릭 대시보드
istioctl dashboard jaeger     # 분산 추적
istioctl dashboard prometheus # 쿼리 인터페이스
```

---

## 정리

```bash
# Bookinfo 앱 삭제
kubectl delete -f $ISTIO_HOME/samples/bookinfo/platform/kube/bookinfo.yaml
kubectl delete -f $ISTIO_HOME/samples/bookinfo/networking/

# VirtualService / DestinationRule 삭제
# ⚠️ --all 은 현재 네임스페이스의 것을 모두 지웁니다. 실습 전용 클러스터에서만 쓰고,
#    여럿이 쓰는 클러스터에서는 실습에서 만든 이름을 하나씩 적어 지우세요.
kubectl delete virtualservice --all
kubectl delete destinationrule --all
kubectl delete peerauthentication --all
```
