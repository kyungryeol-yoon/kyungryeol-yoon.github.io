---
title: "집 서버 통합 로그인 — Caddy forward_auth와 Authelia로 앱마다 로그인 없애기"
date: 2026-10-15
tags: [authelia, caddy, forward-auth, sso, home-server, kubernetes, reverse-proxy, authentication]
description: "집 서버 앱마다 로그인을 만들지 않고 입구(Caddy) 한 곳에서 Authelia로 확인하는 통합 로그인(SSO)을 쉽게 정리합니다. forward_auth 설정, route 순서 함정, 431 오류, enableServiceLinks 충돌, 그룹별 접근 제어와 확인 방법까지 다룹니다."
series: "집 서버 로그인"
---

이 글에서는 집 서버의 앱(앨범·드라이브·가계부 등)마다 로그인을 따로 만들지 않고, **입구인 Caddy 한 곳에서 Authelia로 로그인을 확인**하는 통합 로그인(SSO)을 처음 하는 분도 따라 할 수 있게 정리합니다. 설정 자체보다 직접 겪은 네 가지 함정(`route` 순서, 431 오류, Authelia가 바로 죽는 문제, 깨지는 아이콘)을 "증상 → 원인 → 해결"로 풀어 두었습니다.

> 이 글은 「집 서버 로그인」 시리즈 1편입니다. 2편 [Authelia 세션 유지(Valkey)](/networking/home-server/home-server-authelia-session-valkey/), 3편 [헤더 인증과 NetworkPolicy](/networking/home-server/home-server-header-auth-networkpolicy/)로 이어집니다. 입구 프록시로 Caddy를 고른 이유는 [Caddy vs Ingress vs Gateway API](/networking/home-server/home-server-caddy-vs-gateway-api/)에 있습니다.

---

## 🏠 왜 입구에서 로그인을 확인하나?

맥 미니 한 대(OrbStack Kubernetes)에 앱이 여러 개 있으면, 앱마다 로그인을 만들 때 문제가 생깁니다.

| 앱마다 로그인 | 입구 한 곳에서 로그인 |
|---|---|
| 비밀번호가 앱마다 다름 | 계정 하나로 모든 앱 |
| 어떤 앱은 로그인이 허술함 | 확인하는 곳이 한 곳이라 관리가 쉬움 |
| 가족이 앱마다 다시 로그인 | 한 번 로그인하면 끝 |
| 앱마다 로그인 코드가 필요 | **앱에는 로그인 코드가 없음** — "누가 들어왔는지"만 받음 |

그래서 **입구(Caddy)가 로그인을 확인하고, 통과한 요청에만 "이 사람은 alice" 같은 이름표를 붙여 앱에 넘기는** 구조로 만들었습니다.

### 등장하는 것들은 무엇인가?

- **Caddy**: 집 서버의 입구(리버스 프록시)입니다. 도메인별로 앱에 나눠 주고, HTTPS 인증서도 자동으로 받습니다.
- **Authelia**: 로그인 화면과 "이 사람 들어가도 되나?"를 판단하는 인증 서버입니다. 계정 몇 개짜리 집 서버라면 파일 하나로 계정을 관리할 수 있어 가볍습니다.
- **forward_auth**: **건물 입구 경비원(Caddy)이 들어오는 사람마다 안내데스크(Authelia)에 전화해 "이 사람 출입증 있어요?" 하고 묻는 방식**입니다.
- **세션 쿠키**: **출입증 번호표**입니다. 번호만 적힌 종이라 이름이나 비밀번호는 적혀 있지 않습니다. 번호가 누구 것인지는 Authelia만 압니다.

---

## 🗺️ 요청 하나가 지나가는 길

![요청 하나가 지나가는 길 — 입구(Caddy)에서 로그인 확인, 앱은 이름표만 받음](sso-flow.svg)

```text
브라우저 → Caddy(:443, 인증서 자동)
             ├─ ① 손님이 직접 보낸 Remote-* 헤더를 지움 (가짜 이름표 방지)
             ├─ ② forward_auth: Authelia에 "이 요청 통과?" 물음
             │     ├─ 로그인 안 됨 → 302로 auth.family-example.duckdns.org 로그인 화면
             │     └─ 통과 → Remote-User·Remote-Groups·Remote-Name·Remote-Email 이름표를 붙임
             └─ ③ reverse_proxy → 앱 (ClusterIP — 바깥에 직접 안 열림)
```

앱은 `Remote-User: alice`, `Remote-Groups: admin,album` 같은 헤더만 읽으면 됩니다. 이번 구성은 Authelia 4.39.28과 Caddy(Let's Encrypt 자동)입니다.

> ⚠️ 앱이 이 헤더를 그대로 믿는 구조라서, **헤더를 붙일 수 있는 곳이 Caddy뿐이어야** 안전합니다. 바깥에서 오는 가짜 헤더는 ①에서 지우지만, 쿠버네티스 안쪽에서 앱에 바로 접속하는 길은 따로 막아야 합니다(3편 NetworkPolicy).

---

## 🛠️ Caddyfile — 로그인 확인을 블록 하나로

```caddyfile
(authelia) {
	# ① 손님이 직접 보낸 Remote-* 헤더는 먼저 지움(가짜 이름표 방지)
	request_header -Remote-User
	request_header -Remote-Groups
	request_header -Remote-Name
	request_header -Remote-Email
	# ② Authelia에 물어보고, 통과하면 이름표를 원래 요청에 붙임
	forward_auth authelia.infra.svc.cluster.local:9091 {
		uri /api/authz/forward-auth
		copy_headers Remote-User Remote-Groups Remote-Name Remote-Email
	}
}

album.family-example.duckdns.org {
	route {
		import authelia
		reverse_proxy album.family.svc.cluster.local:8080
	}
}
```

| 줄 | 하는 일 |
|---|---|
| `(authelia) { … }` | 여러 사이트에서 다시 쓰는 조각(스니펫) |
| `request_header -Remote-User` | 요청에서 그 헤더를 지움 |
| `uri /api/authz/forward-auth` | Authelia가 Caddy용으로 제공하는 확인 주소 |
| `copy_headers …` | Authelia가 **통과(2xx)** 를 주면 응답의 이 헤더들을 원래 요청에 복사 |
| `route { … }` | 안에 적은 순서 그대로 실행 — **반드시 필요**(아래 함정 1) |

새 서비스를 추가할 때는 사이트 블록 하나만 더하면 됩니다. DuckDNS는 하위 주소도 같은 IP로 답하므로 따로 등록할 필요가 없고, 인증서는 Caddy가 알아서 받습니다.

---

## 🔐 Authelia 설정 요점 — 누구에게 무엇을 열까

```yaml
access_control:
  default_policy: deny          # 규칙에 없는 주소는 모두 막음
  rules:                        # 위에서부터 처음 맞는 규칙 하나만 적용
    - domain: 'album.family-example.duckdns.org'
      resources: ['^/icons/.*$']
      policy: bypass            # 아이콘 그림만 로그인 없이(함정 4)
    - domain: 'album.family-example.duckdns.org'
      subject: ['group:album']
      policy: one_factor
    - domain: ['admin-example.duckdns.org', '*.admin-example.duckdns.org']
      subject: ['group:admin']
      policy: one_factor
session:
  cookies:
    - domain: 'family-example.duckdns.org'
      authelia_url: 'https://auth.family-example.duckdns.org'
    - domain: 'admin-example.duckdns.org'
      authelia_url: 'https://auth.admin-example.duckdns.org'
regulation:                     # 비밀번호 무차별 대입 막기
  max_retries: 5
  find_time: 10m
  ban_time: 30m
authentication_backend:
  file: {path: /data/users.yml, watch: true}   # 계정 파일을 고치면 재시작 없이 반영
notifier:
  filesystem: {filename: /data/notification.txt}   # 메일 서버 없이 시작(재설정 링크는 파일에 적힘)
```

### 접근 규칙은 어떻게 읽히나?

**위에서부터 차례로 보고, 처음 맞는 규칙 하나만 적용**합니다. 아무 규칙도 맞지 않으면 `default_policy`(여기서는 `deny`)가 적용됩니다. 그래서 좁은 규칙(아이콘 경로)을 넓은 규칙(앨범 전체)보다 위에 둡니다.

| 정책 | 뜻 |
|---|---|
| `deny` | 막음 |
| `bypass` | 로그인 없이 통과 |
| `one_factor` | 비밀번호 로그인 |
| `two_factor` | 비밀번호 + 2단계 인증(TOTP 등) |

`resources`는 **주소의 경로와 쿼리**에 정규식을 맞춰 보며, 대소문자를 구분합니다.

### 이렇게 나눈 이유는?

- **그룹은 서비스별로**(album·drive·finance) 만들고, 역할은 admin 하나만 둡니다. "가족이면 다 보기"가 아니라 앱마다 누구에게 열지 고를 수 있습니다. 예를 들어 사진 액자 기기 계정(`photo-frame`)은 `album` 그룹에만 넣습니다.
- **쿠키 도메인이 다르면 로그인도 따로**입니다. 가족용 도메인에서 로그인해도 관리용 도메인에서는 다시 로그인해야 합니다. 가족 기기에 관리 화면 출입증(쿠키)이 생기지 않게 일부러 나눴습니다.
- **로그인 시도 제한**(`regulation`)은 10분 안에 5번 틀리면 30분 잠그도록 했습니다. Authelia 기본값(2분 안에 3번, 5분 잠금)보다 가족이 덜 잠기게 조금 느슨하게 잡은 값입니다.
- **계정 파일과 DB는 맥 내장 디스크**(hostPath, 예: `/Users/me/homeserver/authelia`)에 둡니다. 외장 SSD가 끊겨도 로그인은 살아 있게 하려는 것입니다.
- **비밀값**(세션 서명 키·DB 암호화 키)은 쿠버네티스 Secret 파일로 넣고 `*_FILE` 환경변수로 읽게 합니다. 설정 파일에는 비밀값을 적지 않습니다.

---

## 🪤 직접 겪은 함정 4가지

### 1️⃣ 로그인은 되는데 앱이 "누구세요?" — `route`로 감싸지 않아서

- **증상**: 로그인 화면을 통과했는데, 앱이 사용자를 모릅니다(`Remote-User`가 비어 있음).
- **원인**: Caddy는 사이트 블록 안의 지시어를 **적은 순서가 아니라 자기가 정한 순서**로 실행합니다. 기본 순서에서 `forward_auth`가 `request_header`보다 **앞**이라, `route` 밖에 두면 이렇게 됩니다.
  1. `forward_auth`가 통과시키며 `Remote-User: alice`를 붙임
  2. 그다음 `request_header -Remote-User`가 실행돼 **방금 붙인 이름표까지 지움**
- **해결**: `route { }` 안에 넣습니다. Caddy 문서에 따르면 `route` 안의 지시어는 다시 정렬되지 않고 **적은 순서 그대로** 실행됩니다. 그래서 "가짜 지우기 → 확인하고 붙이기 → 앱으로" 순서가 지켜집니다.

```caddyfile
# ❌ route 밖: 실제로는 forward_auth → request_header 순서로 돌아 이름표가 지워짐
album.family-example.duckdns.org {
	import authelia
	reverse_proxy album.family.svc.cluster.local:8080
}

# ✅ route 안: 적은 순서대로
album.family-example.duckdns.org {
	route {
		import authelia
		reverse_proxy album.family.svc.cluster.local:8080
	}
}
```

### 2️⃣ 431 Request Header Fields Too Large

- **증상**: 특정 서비스의 승인 화면으로 갈 때만 431 오류가 납니다.
- **원인**: 그 화면의 주소가 아주 길었고, 쿠키까지 더해지니 Authelia가 요청을 읽는 공간(기본 4KB)을 넘었습니다.
- **해결**: 읽기·쓰기 버퍼를 16KB로 늘립니다. 문서는 두 값을 같게 두라고 권합니다.

```yaml
server:
  buffers:
    read: 16384
    write: 16384
```

### 3️⃣ Authelia pod가 설정 오류로 바로 죽음

- **증상**: 설정 파일은 멀쩡한데 pod가 "알 수 없는 설정"으로 바로 종료됩니다.
- **원인**: 쿠버네티스는 같은 네임스페이스의 Service 이름을 보고 `AUTHELIA_PORT=tcp://…` 같은 환경변수를 pod에 **자동으로** 넣습니다(service links). 그런데 Authelia는 `AUTHELIA_`로 시작하는 환경변수를 **모두 설정으로** 읽기 때문에, 이걸 모르는 설정으로 보고 죽습니다.
- **해결**: pod에 `enableServiceLinks: false`를 둡니다. Authelia의 쿠버네티스 문서도 이렇게 하라고 안내합니다.

```yaml
spec:
  template:
    spec:
      enableServiceLinks: false
```

### 4️⃣ 아이콘이 물음표로 깨짐

- **증상**: 홈 화면에 추가한 앱 아이콘이 물음표로 나옵니다.
- **원인**: 일부 요청(예: 홈 화면 아이콘 그림)은 **쿠키 없이** 옵니다. 그래서 로그인 화면으로 튕기고, 그림 대신 HTML이 와서 깨집니다.
- **해결**: 그 경로만 `policy: bypass`로 엽니다(위 설정의 첫 규칙). **공개돼도 괜찮은 그림만** 열고, 사진 같은 내용은 절대 bypass하지 않습니다.

---

## 🧪 제대로 막히는지 확인하기

```bash
# 로그인 안 한 상태 → 302로 로그인 화면
curl -sI https://album.family-example.duckdns.org | grep -i '^location'

# 가짜 이름표를 보내도 지워지는지 → 여전히 302 (통과하면 안 됨)
curl -sI -H 'Remote-User: alice' https://album.family-example.duckdns.org | head -1

# 아이콘은 로그인 없이 200
curl -sI https://album.family-example.duckdns.org/icons/icon-192.png | head -1
```

| 확인 | 기대 결과 |
|---|---|
| 로그인 안 한 요청 | `302` + `location: https://auth.family-example.duckdns.org/…` |
| 가짜 `Remote-User` 헤더 | 여전히 `302` |
| bypass 경로(아이콘) | `200` |

---

## ❓ 자주 묻는 질문

### 앱에 로그인 코드가 하나도 없어도 안전한가요?

바깥에서 오는 요청은 Caddy가 가짜 `Remote-*` 헤더를 지우고 Authelia가 확인하므로 안전합니다. 다만 쿠버네티스 **안쪽**에서 앱에 바로 접속해 헤더를 꾸미는 길은 따로 막아야 합니다. 이 내용은 3편 [헤더 인증과 NetworkPolicy](/networking/home-server/home-server-header-auth-networkpolicy/)에서 다룹니다.

### 2단계 인증(TOTP)은 어떻게 켜나요?

규칙의 `policy`를 `one_factor`에서 `two_factor`로 바꾸면 됩니다. 관리 화면은 `two_factor`, 사진 액자 같은 가족 기기는 `one_factor`로 시작하는 식으로 규칙마다 다르게 둘 수 있습니다.

### 「날 기억해」를 누르면 무엇이 저장되나요?

세션을 오래 유지하는 쿠키가 생기고, 그 세션 정보가 어디에 남는지에 따라 Authelia를 재시작했을 때 로그아웃되기도 합니다. 2편 [Authelia 세션 유지(Valkey)](/networking/home-server/home-server-authelia-session-valkey/)에서 자세히 다룹니다.

### Authelia 대신 oauth2-proxy나 Authentik은요?

계정이 몇 개뿐인 집 서버라면 계정 파일 하나로 시작할 수 있는 Authelia가 가볍습니다(메모리 요청 32Mi로 운영 중). 외부 로그인(구글 등)이 꼭 필요하면 oauth2-proxy, 사용자 관리 화면까지 갖춘 도구가 필요하면 Authentik이 맞습니다.

### 새 앱을 추가하면 무엇을 해야 하나요?

Caddyfile에 `route { import authelia … }` 사이트 블록 하나, Authelia `access_control`에 그 도메인 규칙 하나만 추가하면 됩니다. 규칙을 빠뜨리면 `default_policy: deny`라서 아무도 못 들어가니, 실수로 열리는 일은 없습니다.

---

## 📚 참고

- [Authelia — Caddy 연동](https://www.authelia.com/integration/proxies/caddy/)
- [Authelia — Access Control](https://www.authelia.com/configuration/security/access-control/)
- [Authelia — Session](https://www.authelia.com/configuration/session/introduction/)
- [Authelia — Regulation](https://www.authelia.com/configuration/security/regulation/)
- [Authelia — Server(buffers)](https://www.authelia.com/configuration/miscellaneous/server/)
- [Authelia — Kubernetes: Enable Service Links](https://www.authelia.com/integration/kubernetes/introduction/)
- [Caddy — forward_auth](https://caddyserver.com/docs/caddyfile/directives/forward_auth)
- [Caddy — route](https://caddyserver.com/docs/caddyfile/directives/route)
- [Caddy — Directive order](https://caddyserver.com/docs/caddyfile/directives#directive-order)
- [Kubernetes — 서비스 환경변수(enableServiceLinks)](https://kubernetes.io/docs/tutorials/services/connect-applications-service/#environment-variables)
- 관련 글: [Caddy vs Ingress vs Gateway API — 집 서버엔 무엇이 맞을까](/networking/home-server/home-server-caddy-vs-gateway-api/)
