---
title: "[Kubernetes] 🆚 Caddy vs Ingress vs Gateway API — 집 서버엔 무엇이 맞을까"
date: 2026-09-30
tags: [caddy, gateway-api, ingress, ingress-nginx, cert-manager, envoy-gateway, home-server, kubernetes]
description: "Ingress는 기능이 동결됐고 ingress-nginx는 2026년 3월 지원이 끝났습니다. 후속인 Gateway API와 Caddy를 보안·부하·인증서 자동 갱신 기준으로 비교하고, 혼자 운영하는 쿠버네티스 집 서버에 무엇이 맞는지 예제 yaml과 함께 정리합니다."
series: "집 서버 네트워크"
---

이 글에서는 쿠버네티스 집 서버의 입구(리버스 프록시)로 **Caddy, Ingress, Gateway API** 중 무엇을 쓸지 **보안·부하·인증서 자동 갱신** 기준으로 비교합니다. 결론부터 말하면 **혼자 운영하고 서버 1대·앱 10여 개 규모면 Caddy**, **여러 팀이 큰 클러스터를 나눠 쓰면 Gateway API + cert-manager**가 맞습니다. Ingress API는 기능이 동결됐으니 새로 고를 이유가 없습니다.

> 이 글은 「집 서버 네트워크」 시리즈 3편입니다. 1편 [헤어핀 NAT와 CoreDNS split DNS](/networking/home-server/home-server-hairpin-split-dns/), 2편 [NodePort 대신 LoadBalancer로 443 열기](/networking/home-server/home-server-orbstack-nodeport-to-loadbalancer/)에서 이어집니다.

---

## 🏠 지금 구성 — Ingress 없이 Caddy가 입구

이 집 서버(맥 미니 + OrbStack Kubernetes)에는 **Ingress 리소스가 하나도 없고 Gateway API CRD도 없습니다**. Caddy 하나가 Caddyfile(ConfigMap)을 읽어 Ingress 역할을 전부 합니다.

```bash
kubectl get ingress -A
# No resources found
kubectl get crd | grep gateway.networking.k8s.io
# (출력 없음)
```

| 역할 | Caddy가 하는 방법 |
|---|---|
| 도메인별 분배 | 도메인 블록마다 `reverse_proxy` |
| HTTPS 인증서 | 자동 HTTPS — Let's Encrypt 발급·갱신 내장 |
| 로그인 | `forward_auth`로 Authelia에 확인 |
| 새 서비스 추가 | 블록 하나 추가 → 인증서 자동 발급 |

```caddyfile
(authelia) {
	forward_auth authelia.auth.svc.cluster.local:9091 {
		uri /api/authz/forward-auth
		copy_headers Remote-User Remote-Groups Remote-Email Remote-Name
	}
}

drive.example.duckdns.org {
	route {
		import authelia
		reverse_proxy drive.family.svc.cluster.local:8080
	}
}
```

`(authelia)`는 재사용 스니펫이고, 각 도메인 블록에서 `import authelia` 한 줄로 로그인을 붙입니다. 이 로그인 구성(Authelia 설정, `route`가 꼭 필요한 이유 등)은 [집 서버 통합 로그인 — Caddy forward_auth와 Authelia](/networking/home-server/home-server-authelia-caddy-sso/)에서 자세히 다룹니다.

---

## 📉 Ingress는 한물갔나? — 2026년 현재 상태

### Ingress API의 상태는?

Ingress API는 **동작은 하지만 기능 추가가 멈춘(frozen) API**입니다. 쿠버네티스 공식 문서는 새 기능은 Gateway API에서 개발한다며 Gateway API 사용을 권장합니다. 헤더 기반 라우팅, 가중치(카나리) 분배, TCP/UDP 같은 기능은 Ingress 규격에 없어서 컨트롤러마다 어노테이션으로 따로 구현해 왔고, 이 어노테이션 난립이 Gateway API가 나온 이유입니다.

### ingress-nginx는 어떻게 됐나?

가장 널리 쓰이던 컨트롤러 **ingress-nginx는 2026년 3월에 은퇴(retired)했습니다**. 2025년 11월 SIG Network와 Security Response Committee가 발표했고, 은퇴 후에는 **새 릴리스·버그 수정·보안 패치가 없습니다**. 설치된 것은 계속 동작하지만, 2026년 1월 Steering·보안 위원회 성명은 "은퇴 후에도 계속 쓰면 공격에 노출된다"고 경고했습니다.

```bash
# 클러스터에 ingress-nginx가 남아 있는지 확인
kubectl get pods -A --selector app.kubernetes.io/name=ingress-nginx
```

> ⚠️ F5의 NGINX Ingress Controller(`nginxinc/kubernetes-ingress`)는 이름이 비슷하지만 별개 프로젝트로, 이번 은퇴 대상이 아닙니다.

### Gateway API란?

Gateway API는 **Ingress의 후속으로 만든 쿠버네티스 표준 트래픽 라우팅 API**입니다. 2023년 v1.0 GA 이후 꾸준히 기능이 Standard 채널로 올라왔고, 현재 최신은 **v1.6(2026년 6월, TCPRoute·UDPRoute가 Standard로 승격)** 입니다. v1.5에서는 ListenerSet·TLSRoute 등이 Stable이 됐고, v1.4에서는 외부 인증 서비스를 부르는 HTTPRoute 필터가 Experimental로 들어왔습니다.

핵심은 **역할 분리**입니다.

| 리소스 | 담당 | 하는 일 |
|---|---|---|
| `GatewayClass` | 클러스터 운영자 | 어떤 구현체(Envoy Gateway, Cilium, Istio 등)를 쓸지 |
| `Gateway` | 인프라 담당 | 리스너(포트·호스트명·TLS 인증서) |
| `HTTPRoute` | 앱 담당 | "이 주소는 이 Service로" — 앱마다 yaml 하나 |

Ingress에서 Gateway API로 옮기는 구체적인 매핑은 [Ingress에서 Gateway API로: HTTPProxy vs HTTPRoute 비교](/kubernetes/networking/gateway-api/kubernetes-ingress-to-gateway-api-httproute/)에 정리했습니다.

---

## 🆚 Caddy vs Gateway API 비교

![같은 일을 하는 두 구성 — Caddy 하나 vs Gateway API 스택](stack-compare.svg)

| 항목 | Caddy (Caddyfile) | Gateway API (Envoy Gateway 등) |
|---|---|---|
| 주소 등록 | Caddyfile 블록 하나 | 앱마다 `HTTPRoute` yaml |
| k8s 권한 | **없음** (설정 파일만 읽음) | 컨트롤러가 k8s API를 감시 — 인증서 Secret 읽기 권한 필요 |
| 구성 요소 | Caddy 1개 | 컨트롤러 + 프록시(Envoy) + 보통 cert-manager |
| 인증서 자동 갱신 | **내장** — 블록만 추가하면 발급·갱신 | **규격 자체엔 없음** — cert-manager가 발급해 Secret에 넣고 Gateway가 참조 |
| 로그인(forward auth) | `forward_auth` 한 줄 | 구현체별 (Envoy Gateway `SecurityPolicy` extAuth, Traefik ForwardAuth 미들웨어 등) |
| 메모리 | 수십 MB | 컨트롤러 + Envoy 수백 MB |
| 성능 | 집 서버엔 충분 | 대규모 트래픽에 강함 |
| 강점 | 단순 → 실수할 곳이 적음 | 권한 분리·표준화 — 여러 팀일 때 |

### 🔐 보안 — 어느 쪽 공격면이 작은가?

**혼자 운영하는 환경에서는 Caddy의 공격면이 더 작습니다.**

- Caddy는 k8s API 권한이 없습니다. 털려도 Caddy 자신의 인증서와 설정만 위험합니다.
- Gateway API 컨트롤러는 클러스터 전체의 Route·Secret을 감시하는 권한을 가집니다. 컨트롤러가 뚫리면 **다른 네임스페이스의 TLS 비밀키까지** 피해 범위가 넓어집니다.
- Gateway API의 보안 장점(앱 팀은 `HTTPRoute`만 만들고 리스너·인증서는 못 건드림)은 **여러 사람이 권한을 나눠 관리할 때** 의미가 있습니다. 운영자가 한 명이면 나눌 권한이 없습니다.

### ⚡ 부하 — 성능 차이가 체감될까?

**이 규모에서는 체감되지 않습니다.** 집 서버의 병목은 프록시가 아니라 공유기·1Gbps 랜·디스크가 먼저입니다([1편](/networking/home-server/home-server-hairpin-split-dns/)에서 본 헤어핀 NAT가 대표적입니다).

오히려 메모리가 문제입니다. 16GB 맥 미니처럼 k8s와 로컬 AI가 메모리를 나눠 쓰는 환경에서는 컨트롤러 + Envoy + cert-manager 스택의 수백 MB가 부담이 됩니다.

### 🔏 인증서 — 자동 갱신은 누가 하나?

**Caddy는 직접 하고, Gateway API는 하지 않습니다.**

| | Caddy | Gateway API |
|---|---|---|
| 발급 주체 | Caddy 내장 ACME 클라이언트 | cert-manager (별도 설치) |
| 챌린지 | HTTP-01 / TLS-ALPN-01 자동 선택 | HTTP-01(Gateway용 HTTPRoute solver) 또는 DNS-01 |
| 저장 위치 | Caddy 데이터 디렉터리 (PVC에 두면 재시작해도 유지) | k8s Secret |
| 연결 방법 | 도메인 블록만 쓰면 끝 | `Gateway` 어노테이션 또는 `Certificate` → Secret → listener `certificateRefs` |

> ⚠️ Caddy의 `/data`를 PVC에 두지 않으면 Pod가 재시작될 때마다 인증서를 새로 받습니다. Let's Encrypt 발급 한도(rate limit)에 걸릴 수 있으니 꼭 영속 볼륨에 둡니다.

cert-manager와 PKI 전반은 [인증서와 cert-manager: 두 갈래 PKI와 TLS 자동화](/kubernetes/networking/gateway-api/kubernetes-cert-manager-pki-tls/)에서 다뤘습니다.

---

## 🧩 같은 일을 Gateway API로 하면

위 Caddyfile 한 블록(도메인 분배 + 자동 HTTPS + 로그인)을 Envoy Gateway 기준 Gateway API로 옮기면 아래처럼 리소스 네 종류가 필요합니다. 비교를 위한 예시이며, cert-manager는 Gateway API 지원을 켜고(`enableGatewayAPI: true`) 설치해야 합니다.

```yaml
# 1) 인프라 담당: 리스너 + 인증서 (cert-manager가 Secret을 채움)
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: home
  namespace: infra
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt
spec:
  gatewayClassName: envoy-gateway
  listeners:
  - name: drive-https
    protocol: HTTPS
    port: 443
    hostname: drive.example.duckdns.org
    tls:
      mode: Terminate
      certificateRefs:
      - name: drive-tls
    allowedRoutes:
      namespaces: {from: All}
---
# 2) 앱 담당: 주소 → Service
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: drive
  namespace: family
spec:
  parentRefs:
  - {name: home, namespace: infra}
  hostnames: [drive.example.duckdns.org]
  rules:
  - backendRefs:
    - {name: drive, port: 8080}
---
# 3) 구현체별: 로그인 (Envoy Gateway의 extAuth → Authelia)
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: SecurityPolicy
metadata:
  name: drive-auth
  namespace: family
spec:
  targetRefs:
  - {group: gateway.networking.k8s.io, kind: HTTPRoute, name: drive}
  extAuth:
    http:
      backendRefs:
      - {name: authelia, namespace: auth, port: 9091}
      path: /api/authz/ext-authz/
      headersToBackend: [Remote-User, Remote-Groups, Remote-Email, Remote-Name]
---
# 4) 다른 네임스페이스(auth)의 Service를 참조하려면 허락이 필요
apiVersion: gateway.networking.k8s.io/v1beta1
kind: ReferenceGrant
metadata:
  name: allow-family-to-authelia
  namespace: auth
spec:
  from:
  - {group: gateway.envoyproxy.io, kind: SecurityPolicy, namespace: family}
  to:
  - {group: "", kind: Service, name: authelia}
```

여기에 HTTP → HTTPS 리다이렉트용 리스너와 Route도 따로 필요합니다([Gateway API로 HTTP→HTTPS 리다이렉트](/kubernetes/networking/gateway-api/kubernetes-gateway-api-http-to-https-redirect/)). Caddy는 이 리다이렉트도 기본으로 해 줍니다.

> **Tip**: 리소스가 많다는 건 단점만은 아닙니다. 앱 팀은 2)만, 인프라 팀은 1)만 고칠 수 있게 RBAC을 나눌 수 있다는 뜻이고, 이것이 Gateway API의 존재 이유입니다.

---

## 🤔 언제 무엇을 쓸까

| 상황 | 추천 |
|---|---|
| 서버 1대 · 앱 십수 개 · 운영자 1명 (집 서버·개인 프로젝트) | **Caddy** (또는 Traefik 단독) |
| 여러 팀 · 네임스페이스별 권한 분리 · 카나리/가중치 라우팅 필요 | **Gateway API + cert-manager** |
| 이미 ingress-nginx를 쓰는 중 | **Gateway API로 이전 계획** — 은퇴해서 보안 패치가 없음 |
| 기존 Ingress 리소스가 많고 당장 못 옮김 | Ingress를 지원하는 다른 유지보수 중인 컨트롤러로 교체 후 단계적 이전 |
| Ingress를 새로 도입 | 권장하지 않음 — 동결된 API |

Ingress 자체의 개념이 궁금하면 [Ingress 완벽 가이드](/kubernetes/networking/gateway-api/kubernetes-ingress-complete-guide/)를 참고하세요.

---

## ❓ 자주 묻는 질문

### Ingress는 이제 못 쓰나요?

씁니다. Ingress API는 제거되지 않고 계속 동작하지만, 기능 추가가 멈췄습니다. 다만 컨트롤러가 ingress-nginx라면 2026년 3월 은퇴로 보안 패치가 없으니 교체해야 합니다.

### Gateway API도 인증서를 자동 갱신하나요?

규격 자체는 하지 않습니다. Gateway API는 "주소를 어디로 보낼지"를 적는 규격이고, Let's Encrypt 발급·갱신은 보통 cert-manager가 맡아 Secret에 넣으면 Gateway 리스너가 참조합니다. 구현체 내장 기능은 제각각입니다.

### Caddy를 Gateway API 구현체로 쓸 수 있나요?

`caddyserver/gateway`라는 Gateway API 컨트롤러 프로젝트가 있지만 아직 WIP(알파) 단계라 실사용엔 이릅니다. Gateway API를 쓰려면 Envoy Gateway·Cilium·Istio·Traefik 같은 성숙한 구현체를 고르는 편이 낫습니다.

### Caddy는 성능이 부족하지 않나요?

집 서버 규모에서는 충분합니다. 병목은 공유기·1Gbps 랜·디스크가 먼저 오고, Caddy 자체의 처리량이 문제가 되는 일은 드뭅니다.

### Caddy에서 나중에 Gateway API로 옮기기 어렵나요?

어렵지 않습니다. Caddyfile 도메인 블록 하나가 `HTTPRoute` 하나에 대응하고, 앱 Service는 그대로 둔 채 입구만 바꾸면 됩니다. 팀이 늘어 권한 분리가 필요해질 때 옮겨도 늦지 않습니다.

---

## 📚 참고

- [Gateway API 공식 문서](https://gateway-api.sigs.k8s.io/)
- [Gateway API 구현체 목록](https://gateway-api.sigs.k8s.io/implementations/)
- [Gateway API v1.6: TCPRoute and UDPRoute Graduate to Standard](https://kubernetes.io/blog/2026/08/03/gateway-api-v1-6-release/)
- [Gateway API v1.5: Moving features to Stable](https://kubernetes.io/blog/2026/04/21/gateway-api-v1-5/)
- [Kubernetes 문서 — Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Ingress NGINX Retirement: What You Need to Know](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/)
- [Ingress NGINX: Statement from the Kubernetes Steering and Security Response Committees](https://kubernetes.io/blog/2026/01/29/ingress-nginx-statement/)
- [cert-manager — Gateway API 연동](https://cert-manager.io/docs/usage/gateway/)
- [Envoy Gateway — External Authorization](https://gateway.envoyproxy.io/docs/tasks/security/ext-auth/)
- [Caddy — Automatic HTTPS](https://caddyserver.com/docs/automatic-https)
- [Caddy — forward_auth](https://caddyserver.com/docs/caddyfile/directives/forward_auth)
- [Authelia — Caddy 연동](https://www.authelia.com/integration/proxies/caddy/)
- [caddyserver/gateway (WIP)](https://pkg.go.dev/github.com/caddyserver/gateway)
