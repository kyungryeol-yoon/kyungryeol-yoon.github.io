---
title: "헤더 인증(Remote-User)을 믿으려면 NetworkPolicy가 필요한 이유 — 집 서버 쿠버네티스 안쪽 구멍 막기"
date: 2026-10-30
tags: [networkpolicy, kubernetes, authelia, trusted-header, remote-user, home-server, security, orbstack]
description: "Caddy가 붙인 Remote-User 헤더를 앱이 그대로 믿는 집 서버에서, 쿠버네티스 안쪽 pod가 가짜 헤더로 앱을 직접 부를 수 있던 구멍을 NetworkPolicy 허용 목록으로 막고 실제로 막혔는지 확인하는 방법을 정리합니다. AND/OR 실수와 Egress 판단도 다룹니다."
series: "집 서버 로그인"
---

이 글에서는 앱이 입구(Caddy)가 붙여 준 `Remote-User` 헤더를 그대로 믿는 구조에서, **쿠버네티스 안쪽의 다른 pod가 가짜 헤더로 앱을 직접 부를 수 있던 구멍**을 정리합니다. 네임스페이스마다 "어디서 들어올 수 있는지"를 NetworkPolicy 허용 목록으로 정해 막았고, 정말 막혔는지 시험하는 방법까지 다룹니다. "구멍이 어디 있었고, 어떻게 막았고, 어떻게 확인했나" 순서로 읽으시면 됩니다.

> 이 글은 「집 서버 로그인」 시리즈 3편입니다. 1편 [Caddy forward_auth와 Authelia 통합 로그인](/networking/home-server/home-server-authelia-caddy-sso/)의 구조를 전제로 하고, 2편 [Authelia 세션 유지(Valkey)](/networking/home-server/home-server-authelia-session-valkey/)에서 이어집니다.

---

## 🕳️ 구멍은 어디에 있었나?

### 헤더 인증이란?

헤더 인증(trusted header SSO)은 **입구 프록시가 로그인을 확인한 뒤 붙여 준 헤더(`Remote-User`, `Remote-Groups`)를 앱이 그대로 믿고 사용자를 정하는 방식**입니다. 1편의 구조가 바로 이것이라, 앱에는 로그인 코드가 없습니다.

비유하면 앱은 **경비원(Caddy)이 붙여 준 이름표를 보고 문을 여는 사무실**입니다.

| 들어오는 길 | 무슨 일이 생기나 | 안전? |
|---|---|---|
| 바깥 → Caddy → 앱 (정문) | 경비원이 손님이 직접 단 가짜 이름표를 **먼저 떼고**, Authelia 확인 후 진짜 이름표를 붙임 | ✅ |
| 쿠버네티스 안 다른 pod → 앱 (복도) | **경비원을 거치지 않음** — 가짜 이름표를 달고 와도 그대로 믿음 | ❌ |

### 왜 안쪽 길이 열려 있었나?

쿠버네티스는 기본적으로 **모든 pod가 모든 pod에 닿을 수 있습니다.** 앱을 ClusterIP로만 두면 바깥에서는 안 보이지만, 안쪽에서는 그대로 열려 있습니다.

예를 들어 로그인 없이 누구나 보는 공개 사이트 pod가 뚫렸다고 해 봅시다. 공격자는 그 pod 안에서 이렇게 할 수 있었습니다.

```bash
# 공개 사이트 pod 안에서 — 가족 앱에 관리자인 척 직접 요청
curl -H 'Remote-User: alice' -H 'Remote-Groups: admin' \
  http://album.family.svc.cluster.local:8080/
```

![정문은 막혀도 안쪽 복도는 열려 있었다 — 가짜 이름표와 NetworkPolicy 전후](header-spoof.svg)

이 구조를 쓰고 한참 뒤 점검하다가 알게 됐습니다. 핵심은 **"ClusterIP니까 안전하다"는 착각**이었습니다. ClusterIP는 바깥에 안 보일 뿐, 안쪽 접근을 막아 주지는 않습니다.

> Authelia 문서도 헤더 인증을 쓸 때는 **앱이 프록시를 거친 요청만 받도록** 해야 한다고 강조합니다. 이 글은 그 조건을 쿠버네티스에서 지키는 방법입니다.

---

## 🔒 해결 — 네임스페이스마다 "들어오는 것" 허용 목록

### NetworkPolicy란?

NetworkPolicy는 **pod에 들어오고(Ingress) 나가는(Egress) 연결을 라벨 기준으로 허용하는 쿠버네티스 방화벽 규칙**입니다. 앞의 비유로는 **복도 문에 다는 출입 명단**입니다.

가장 중요한 규칙은 하나입니다. **NetworkPolicy가 하나라도 걸린 pod는 "명단에 없으면 막힘"으로 바뀝니다.** 아무 정책도 없는 pod는 지금처럼 다 열려 있습니다.

### 가족 앱 상자 ← Caddy만

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: from-caddy, namespace: family}
spec:
  podSelector: {}              # 이 네임스페이스의 모든 pod에 적용
  policyTypes: [Ingress]       # 들어오는 것만 제한
  ingress:
  - from:
    - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: infra}}
      podSelector: {matchLabels: {app: caddy}}   # 한 항목 안에 둘 = "infra 네임스페이스의 caddy" (AND)
```

| 줄 | 뜻 |
|---|---|
| `podSelector: {}` | 이 네임스페이스의 **모든 pod**에 적용 |
| `policyTypes: [Ingress]` | 들어오는 연결만 제한(나가는 건 그대로) |
| `namespaceSelector` | 어느 네임스페이스에서 오는지 |
| `kubernetes.io/metadata.name` | 쿠버네티스가 **모든 네임스페이스에 자동으로** 붙이는 이름 라벨 — 따로 라벨을 달 필요 없음 |
| `podSelector`(from 안) | 그 네임스페이스의 어떤 pod에서 오는지 |

### 가장 흔한 실수 — AND와 OR

`namespaceSelector`와 `podSelector`를 **한 항목(`-` 하나)** 에 쓰면 AND, **두 항목**으로 나누면 OR입니다. 들여쓰기 한 칸 차이로 뜻이 완전히 바뀝니다.

```yaml
# ✅ AND — "infra 네임스페이스에 있는 caddy pod"만
- from:
  - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: infra}}
    podSelector: {matchLabels: {app: caddy}}

# ❌ OR — "infra 네임스페이스의 모든 pod" 또는 "이 네임스페이스의 caddy 라벨 pod"
- from:
  - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: infra}}
  - podSelector: {matchLabels: {app: caddy}}
```

OR로 쓰면 Authelia·Valkey 같은 infra의 다른 pod도 가족 앱에 닿을 수 있어서, 막으려던 구멍이 일부 남습니다.

### 상자별 방침

네임스페이스는 역할별로 나눠 두었습니다(`family` 가족 앱, `public` 공개 사이트, `admin` 관리 화면, `infra` Caddy·Authelia).

| 상자 | 들어올 수 있는 곳 |
|---|---|
| family (가족 앱) | Caddy |
| public (공개 사이트) | Caddy |
| admin (관리 화면) | Caddy |
| 자동화 도구(n8n) | Caddy + 관리 화면(목록 조회용) |
| 내부 API (바깥 주소 없음) | 그 API를 부르는 앱들만 |
| Authelia | Caddy |
| 세션 저장소(Valkey) | Authelia |
| Caddy 자신 | 제한 없음(바깥 입구) |

### 나가는 것(Egress)은 왜 막지 않았나?

Egress까지 막으면 인터넷·DNS·쿠버네티스 API로 나가는 길을 하나하나 열어 줘야 해서, 집 서버 규모에서는 관리가 너무 번거롭습니다. **이번 구멍은 들어오는 쪽만 막아도 닫힙니다.** 공개 사이트 pod가 뚫려도 가족 앱으로 들어가는 문이 잠겨 있기 때문입니다.

### 문제가 생기면?

규칙은 상자마다 따로라서, 문제가 생기면 그 상자 규칙만 지우면 바로 원래대로 돌아갑니다.

```bash
kubectl -n family get networkpolicy
kubectl -n family delete networkpolicy from-caddy   # 이 상자만 원래대로(다 열림)
```

새 길이 필요하면 허용 줄을 추가합니다. 예를 들어 자동화 도구가 가족 앱을 부르게 되면 `family`의 `from`에 그 pod를 한 항목 더 넣습니다.

---

## 🧪 정말 막혔는지 확인하기

### 왜 꼭 시험해야 하나?

**NetworkPolicy는 CNI(네트워크 플러그인)가 지켜야 동작합니다.** 지원하지 않는 환경에서는 yaml을 적용해도 **오류 없이 아무 일도 일어나지 않습니다.** 그래서 "적용했다"가 아니라 "막혔다"를 직접 봐야 합니다. OrbStack 쿠버네티스에서는 아래 시험으로 실제로 지키는 것을 확인했습니다.

실제 정책은 건드리지 않고, **정책이 없는 임시 네임스페이스**를 만들어 세 길을 비교했습니다.

```bash
kubectl create ns np-test

# ① 기준: 정책 없는 상자끼리는 열려 있는지 (임시 웹 pod를 띄워 부름)
kubectl -n np-test run web --image=busybox:1.36 --restart=Never --labels=app=web -- \
  sh -c 'mkdir -p /w && echo ok > /w/index.html && httpd -f -p 8080 -h /w'
kubectl -n np-test expose pod web --port=8080
kubectl -n np-test run t1 --rm -i --image=curlimages/curl --restart=Never -- \
  curl -m 5 -s -o /dev/null -w '%{http_code}\n' http://web.np-test.svc.cluster.local:8080/

# ② 막혀야 하는 길: 임시 상자 → 가족 앱 (가짜 이름표)
kubectl -n np-test run t2 --rm -i --image=curlimages/curl --restart=Never -- \
  curl -m 5 -s -o /dev/null -w '%{http_code}\n' \
  -H 'Remote-User: alice' http://album.family.svc.cluster.local:8080/

# ③ 열려야 하는 길: Caddy → 가족 앱 (가짜 헤더 없이)
kubectl -n infra exec deploy/caddy -- \
  wget -T 5 -q -S -O /dev/null http://album.family.svc.cluster.local:8080/

kubectl delete ns np-test   # 시험이 끝나면 바로 지움
```

OrbStack 쿠버네티스에서 실제로 돌린 결과입니다.

| 길 | 결과 | 뜻 |
|---|---|---|
| ① 정책 없는 상자끼리 | `200` | 쿠버네티스 기본값 — 정책이 없으면 다 열려 있음 |
| ② 임시 상자 → 가족 앱 (가짜 이름표) | `000` — 0초 만에 연결 실패(curl 종료 코드 7) | **복도 문이 잠김** — 앱까지 닿지도 못함 |
| ③ Caddy → 가족 앱 | `HTTP/1.1 401 Unauthorized` | 연결은 됨(허용 목록). 이름표 없이 부르니 앱이 거절 — 앱의 이중 안전도 동작 |

정책 적용 **전**에는 ②도 ①처럼 앱이 응답했을 것입니다. 실제 정책을 잠깐 풀어 구멍을 다시 여는 대신, ①로 "정책이 없으면 열린다"를 보였습니다.

> **Tip**: 막힌 연결이 **즉시 실패**로 나올지 **시간 초과**로 나올지는 CNI마다 다릅니다. 패킷을 버리는 CNI는 `-m 5`만큼 기다린 뒤 `000`(curl 종료 코드 28)이 나오고, OrbStack은 바로 거절해서 0초 만에 `000`(종료 코드 7)이 나왔습니다. 둘 다 "막힘"입니다. 반대로 ②에서 `200`이나 `401`처럼 **앱의 응답 코드**가 나오면 정책이 지켜지지 않는 것입니다.

### 바깥 접속은 그대로인가?

바깥에서 Caddy를 거쳐 들어오는 길은 허용 목록에 있으니 그대로여야 합니다. 브라우저로 가족 앱을 열거나 아래처럼 확인합니다.

```bash
curl -sI https://album.family-example.duckdns.org | head -1   # 로그인 전이면 302(로그인 화면)
```

---

## 🧱 함께 쓰면 좋은 것

- **앱에서도 한 번 더**: `Remote-User` 헤더 없이 온 요청은 앱이 거절하게 합니다. 정책이 빠졌을 때를 대비한 이중 안전입니다.
- **Caddy의 `request_header -Remote-*`는 그대로 유지**합니다. 바깥 쪽 방어는 여전히 이 줄이 맡습니다(1편).
- **예외는 최소로**: 외부 서비스가 직접 부르는 API처럼 Authelia를 건너뛰어야 하는 경로는, 그 경로만 앱 자체 토큰(OAuth 등)으로 지킵니다.

---

## ❓ 자주 묻는 질문

### ClusterIP면 바깥에서 못 들어오는데 왜 필요한가요?

바깥이 아니라 **안쪽 pod 하나가 뚫렸을 때**를 대비하는 것입니다. 헤더를 믿는 앱은 안쪽에서 가짜 헤더로 부르면 그대로 통과시키기 때문에, 안쪽 길을 막아야 헤더 인증을 믿을 수 있습니다.

### Egress(나가는 것)도 막아야 하나요?

집 서버라면 이 문제는 Ingress만으로 해결됩니다. 더 조이고 싶다면 한 상자씩 단계적으로 추가하는 게 안전합니다. DNS(kube-dns 53번)를 먼저 열어 두지 않으면 모든 연결이 깨지니 주의하세요.

### 내 클러스터가 NetworkPolicy를 지원하는지 어떻게 아나요?

위의 임시 네임스페이스 시험이 가장 확실합니다. 문서나 CNI 이름보다, 실제로 막히는지 보는 것이 정확합니다.

### 서비스 메시(mTLS)까지 필요한가요?

집 서버 규모에서는 과합니다. 서비스 메시는 pod 사이 통신을 서로 인증·암호화하지만, 이 구멍은 NetworkPolicy 허용 목록만으로 닫힙니다.

### 정책을 넣었더니 Caddy가 앱에 못 붙어요.

`from`의 라벨이 실제 Caddy pod 라벨과 맞는지 확인하세요(`kubectl -n infra get pod --show-labels`). AND/OR를 잘못 쓴 경우도 흔합니다.

---

## 📚 참고

- [Kubernetes — Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Kubernetes — to/from 셀렉터 동작(AND vs OR)](https://kubernetes.io/docs/concepts/services-networking/network-policies/#behavior-of-to-and-from-selectors)
- [Kubernetes — Well-Known Labels (kubernetes.io/metadata.name)](https://kubernetes.io/docs/concepts/overview/working-with-objects/common-labels/)
- [Authelia — Trusted Header SSO](https://www.authelia.com/integration/trusted-header-sso/introduction/)
- [Caddy — request_header](https://caddyserver.com/docs/caddyfile/directives/request_header)
- [OrbStack — Kubernetes](https://docs.orbstack.dev/kubernetes/)
- 관련 글: [Kubernetes Network Security 정리 (NetworkPolicy, Pod Network)](/kubernetes/networking/kubernetes-network-security-guide/)
