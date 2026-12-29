# 03. Istio 보안

## 보안 아키텍처

Istio는 **Zero Trust** 보안 모델을 기반으로 합니다.
모든 서비스 간 통신을 기본적으로 암호화하고 인증/인가를 강제합니다.

```
[Service A] ──mTLS──> [Envoy] ──암호화──> [Envoy] ──mTLS──> [Service B]
                인증서 자동 발급/갱신 (istiod/Citadel)
```

---

## 1. mTLS (Mutual TLS)

서비스 간 양방향 인증 및 암호화입니다. Istio가 인증서를 자동으로 발급/갱신합니다.

### PeerAuthentication — mTLS 모드 설정

```yaml
# 특정 네임스페이스 전체 STRICT mTLS 적용
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT      # DISABLE, PERMISSIVE, STRICT
```

| 모드 | 설명 |
|------|------|
| `DISABLE` | mTLS 비활성화 (평문 통신) |
| `PERMISSIVE` | mTLS와 평문 모두 허용 (마이그레이션 시 유용) |
| `STRICT` | mTLS만 허용 (권장) |

```yaml
# 특정 포트만 PERMISSIVE 설정
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: payments-peer-auth
  namespace: default
spec:
  selector:
    matchLabels:
      app: payments
  mtls:
    mode: STRICT
  portLevelMtls:
    8080:
      mode: PERMISSIVE    # 레거시 클라이언트 호환용
```

---

## 2. AuthorizationPolicy — 접근 제어

서비스 간 접근 권한을 세밀하게 제어합니다.

```yaml
# productpage 서비스에 GET만 허용
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: productpage-viewer
  namespace: default
spec:
  selector:
    matchLabels:
      app: productpage
  action: ALLOW
  rules:
    - to:
        - operation:
            methods: ["GET"]
```

```yaml
# 특정 서비스 계정(SA)에서만 접근 허용
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: reviews-policy
  namespace: default
spec:
  selector:
    matchLabels:
      app: reviews
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - "cluster.local/ns/default/sa/bookinfo-productpage"
      to:
        - operation:
            methods: ["GET"]
            paths: ["/reviews/*"]
```

```yaml
# 특정 네임스페이스에서만 접근 허용
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: allow-from-frontend
spec:
  selector:
    matchLabels:
      app: backend
  action: ALLOW
  rules:
    - from:
        - source:
            namespaces: ["frontend"]
```

```yaml
# 전체 거부 후 화이트리스트 방식
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: deny-all
  namespace: default
spec:
  {}    # 모든 트래픽 거부 (아무 규칙도 없으면 전체 거부)
```

---

## 3. RequestAuthentication — JWT 인증

외부 사용자 요청의 JWT 토큰을 검증합니다.

```yaml
apiVersion: security.istio.io/v1beta1
kind: RequestAuthentication
metadata:
  name: jwt-auth
  namespace: default
spec:
  selector:
    matchLabels:
      app: productpage
  jwtRules:
    - issuer: "https://accounts.google.com"
      jwksUri: "https://www.googleapis.com/oauth2/v3/certs"
    - issuer: "https://auth.example.com"
      jwksUri: "https://auth.example.com/.well-known/jwks.json"
```

```yaml
# JWT 검증 + 인가 정책 연동
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: require-jwt
spec:
  selector:
    matchLabels:
      app: productpage
  action: ALLOW
  rules:
    - from:
        - source:
            requestPrincipals: ["*"]     # 유효한 JWT 필수
      when:
        - key: request.auth.claims[role]
          values: ["admin", "user"]      # role 클레임 조건
```

---

## 보안 설정 확인 명령어

```bash
# mTLS 상태 확인 ("Workload mTLS mode: STRICT" 처럼 파드에 실제로 적용되는 모드가 나온다)
# ~~istioctl authn tls-check <pod-name>.<namespace>~~ → 지금 istioctl 에는 없는 명령 (2026-12-30 확인, istio.io istioctl 명령 문서)
istioctl x describe pod <pod-name>.<namespace>

# 사이드카 주입 여부 확인 (mTLS 확인이 아니다)
# ~~istioctl x check-inject -n default~~ → 대상을 지정해야 한다
istioctl x check-inject deployment/<name> -n default

# 인증서 확인
kubectl exec <pod> -c istio-proxy -- openssl s_client -connect <service>:80

# 정책 확인
kubectl get peerauthentication -A
kubectl get authorizationpolicy -A
kubectl get requestauthentication -A

# 트래픽 흐름 디버깅
istioctl proxy-status
istioctl analyze
```

---

## 보안 Best Practice

1. **STRICT mTLS 적용** — PERMISSIVE는 마이그레이션 기간에만 사용
2. **최소 권한 원칙** — deny-all 후 필요한 것만 ALLOW
3. **네임스페이스 단위 격리** — 마이크로서비스별 네임스페이스 분리
4. **JWT + AuthorizationPolicy 연동** — 외부 사용자 인증과 내부 인가 분리
5. **정기적 인증서 갱신** — istiod가 자동으로 처리(기본 24시간)
6. **(2026-11-24 덧붙임) 보안 공지에서 나온 정책 작성 주의** [근거: ISTIO-SECURITY-2026-007·009, istio.io/latest/news/security/]
   - ambient waypoint·HBONE 을 받는 사이드카에서 `ipBlocks`·`notIpBlocks`·`source.ip` 는 클라이언트 IP 가 아니라 Envoy 내부 리스너 주소와 비교됐다(GHSA-9gqj-583v-mpqp). 클라이언트 IP 로 막으려면 `remoteIpBlocks`·`notRemoteIpBlocks`·`remote.ip` 를 쓴다
   - `when` 조건의 `request.headers[:authority]`·`request.headers[host]` 는 1.31.4·1.30.8 전에는 대소문자 구분 비교라 우회됐다(GHSA-7m6f-j3gp-2r53). 메서드 대소문자 우회(2026-007)와 같은 계열이라, DENY 로 막기보다 ALLOW 허용 목록을 기본으로 둔다
   - ambient 에서 메시 전체 STRICT 아래 워크로드를 PERMISSIVE 로 두고 포트만 STRICT 로 걸면 그 포트 STRICT 가 건너뛰어졌다(GHSA-rr2c-p22p-6r9r, 8.2). 위 「특정 포트만 PERMISSIVE」 예시와 반대 방향 조합이니 패치 판(1.31.4+·1.30.8+) 확인 뒤 쓴다
   - 1.32 부터 RequestAuthentication `jwtRules` 에 `REQUIRED` 표시가 생겨, 다른 규칙을 만족해도 그 토큰이 없으면 거부할 수 있다 (Announcing Istio 1.32)
