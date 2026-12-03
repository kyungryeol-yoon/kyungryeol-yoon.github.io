---
title: "frp란? — 포트 추가 없이 HTTPS(443) 하나로 원격 PC를 집 서버에 잇는 역방향 터널"
date: 2026-12-03
tags: [frp, reverse-tunnel, home-server, kubernetes, caddy, websocket, ollama, self-hosted]
description: "frp는 원격 PC가 밖으로 연결을 걸어 정해 둔 포트만 서버 쪽에 열어 주는 오픈소스 역방향 터널입니다. 공유기 포트를 늘리지 않고 HTTPS(443) 하나로 원격 맥의 웹 채팅·ollama·SSH를 집 쿠버네티스에 이은 실제 구성, 시험 결과, 보안 정리를 담았습니다."
series: "원격 연결 도구"
---

frp는 **원격 PC가 밖으로 연결을 걸고, 그 연결로 원격 PC의 정해 둔 포트만 서버 쪽에 열어 주는 오픈소스 역방향 터널**입니다. 원격 PC 쪽에는 들어오는 포트가 필요 없고, 서버 쪽도 이미 열려 있는 **HTTPS(443) 하나**로 받을 수 있습니다. 이 글에서는 frp가 무엇인지 정리하고, 다른 장소에 있는 원격 PC(AI 모델을 돌리는 맥)의 웹 채팅·ollama API·SSH를 **공유기 포트를 하나도 늘리지 않고** 집 쿠버네티스에 이은 실제 구성과 시험 결과를 공유합니다.

> 이 글은 「원격 연결 도구」 시리즈 4편입니다. 3편 [Headscale — Tailscale 조정 서버 직접 운영](/networking/remote-access/headscale-self-hosted-tailscale/)에서 이어지고, 5편 [WireGuard vs Tailscale vs Headscale vs frp 비교](/networking/remote-access/vpn-tunnel-tools-comparison/)로 마무리합니다. 집 서버 입구(Caddy)와 로그인 구조는 [집 서버 통합 로그인 — Caddy forward_auth와 Authelia](/networking/home-server/home-server-authelia-caddy-sso/)에 정리했습니다.

---

## 🔌 frp란?

### 역방향 터널이란?

보통은 밖에서 서버로 들어가려면 서버 쪽 공유기에 포트를 열어야 합니다. 역방향 터널은 반대로, **안쪽(원격 PC)이 바깥 서버로 먼저 연결을 걸고**, 그 연결을 통해 바깥에서 안쪽 서비스로 들어오게 합니다. 원격 PC가 있는 곳의 방화벽·공유기를 건드릴 필요가 없습니다.

### VPN과는 무엇이 다른가?

| | VPN (WireGuard·Tailscale 등) | frp |
|---|---|---|
| 비유 | **건물끼리 복도망**을 잇는 것 | 원격 PC의 **방 몇 개에만 전화선**을 끌어오는 것 |
| 연결되는 범위 | 기기 전체(모든 포트) | 설정에 적은 포트만 |
| 원격 쪽 준비 | VPN 클라이언트 + 네트워크 권한 | `frpc` 실행 파일 하나 |
| 통과성 | UDP가 막힌 망에서는 어려울 수 있음 | **wss(443)** 로 HTTPS처럼 보여 대부분 통과 |

### 구성 요소와 기능

frp(fatedier/frp, Apache-2.0)는 서버 **frps**와 클라이언트 **frpc** 두 개로 이루어집니다.

| 항목 | 내용 |
|---|---|
| 프록시 종류 | tcp, udp, http, https, stcp·xtcp(비밀 터널·P2P), tcpmux 등 |
| 전송 방식 | tcp, kcp, quic, **websocket, wss** |
| 인증 | 토큰, OIDC |
| 그 밖 | 서버 대시보드, 플러그인, 상태 확인, Prometheus 지표 |

이번에는 **tcp 프록시 + wss 전송 + 토큰 인증**만 씁니다. 비슷한 도구(ngrok, Cloudflare Tunnel, chisel)와의 비교는 5편에서 다룹니다.

---

## 🗺️ 이번 구성 — 원격 맥의 서비스 3개를 집 안으로

**목표**: 원격 PC(맥)의 웹 채팅(Open WebUI `:3000`), ollama API(`:11434`), SSH(`:22`)를 집 쿠버네티스 안에서 쓰기. **공유기 포트는 원래 있던 443 하나만**.

![frp 역방향 터널 — 원격 PC frpc가 wss(443)로 집 Caddy를 거쳐 frps에 붙고, Service remote로 3000·11434·22를 집 안에 연다](frp-flow.svg)

| 구성 요소 | 버전·위치 |
|---|---|
| frp | v0.72.0 (2026-11-04) |
| 서버 frps | 집 쿠버네티스, 공식 이미지 `fatedier/frps:v0.72.0` |
| 클라이언트 frpc | 원격 맥, `brew install frpc` |
| 입구 | 집 Caddy(443) — `frp.example.duckdns.org` |

> 공식 문서에는 frps를 Caddy 같은 리버스 프록시 뒤에 두고 wss로 받는 방법이 따로 나와 있지 않습니다. 아래는 직접 구성해서 시험한 방법입니다.

---

## 🛠️ 서버(frps) — 쿠버네티스

```toml
bindAddr = "0.0.0.0"
bindPort = 7000
auth.method = "token"
auth.tokenSource.type = "file"
auth.tokenSource.file.path = "/etc/frp/token"
auth.additionalScopes = ["HeartBeats", "NewWorkConns"]
allowPorts = [
  { single = 3000 },
  { single = 11434 },
  { single = 2222 }
]
maxPortsPerClient = 3
log.to = "console"
```

| 설정 | 하는 일 |
|---|---|
| `auth.tokenSource.type = "file"` | 토큰을 설정 파일에 직접 적지 않고 **파일에서 읽음**(쿠버네티스 Secret을 파일로 마운트) |
| `auth.additionalScopes` | 로그인뿐 아니라 하트비트·새 작업 연결에도 토큰 확인 |
| `allowPorts` | 클라이언트가 열 수 있는 포트를 **이 목록으로만** 제한 |
| `maxPortsPerClient = 3` | 클라이언트 하나가 여는 포트 수 상한(기본 0 = 제한 없음) |
| `log.to = "console"` | pod 로그로 바로 보기 |

### Deployment와 Service

- **실행 권한 최소화**: nobody(65534)로 실행, 읽기 전용 루트 파일 시스템, capabilities 모두 제거, 서비스 계정 토큰 자동 마운트 끔, 메모리 한도 128Mi.
- **토큰**: `openssl rand -hex 32`로 만들고 화면에 출력하지 않은 채 Secret으로 저장, 파일로 마운트합니다.
- **SSH 포트**: 1024 아래 포트는 root가 필요해서 pod 안에서는 2222로 받고, Service에서 22 → 2222로 맞춥니다.
- **Service 두 개**:
  - `frps` (7000) — 터널 입구. Caddy만 부릅니다.
  - **`remote`** (3000·11434·22) — 원격 PC 서비스. 집 안 앱은 **이 이름만** 씁니다.

> **Tip**: 부르는 쪽이 `remote`라는 고정 이름만 알게 해 두면, 나중에 터널을 Headscale 같은 다른 방식으로 바꿔도 앱 설정은 그대로입니다.

- **NetworkPolicy**: 이 네임스페이스에 들어오는 건 Caddy만 허용합니다. 상태를 확인하는 관리 화면에는 ollama(11434)만 추가로 열었습니다. 허용 목록 방식은 [헤더 인증과 NetworkPolicy](/networking/home-server/home-server-header-auth-networkpolicy/)와 같습니다.

---

## 🚪 Caddy — 터널 입구와 웹 채팅

```caddyfile
frp.example.duckdns.org {
	reverse_proxy frps.ai-lab.svc.cluster.local:7000
}

ai.example.duckdns.org {
	route {
		import authelia
		reverse_proxy remote.ai-lab.svc.cluster.local:3000
	}
}
```

| 주소 | 무엇 | 지키는 방법 |
|---|---|---|
| `frp.example.duckdns.org` | frpc가 붙는 터널 입구 | 로그인 화면을 거칠 수 없으니 **토큰 + 허용 포트**로 |
| `ai.example.duckdns.org` | 원격 맥의 웹 채팅 | **Authelia 로그인 + Open WebUI 자체 로그인**(두 번) |
| ollama API·SSH | — | **바깥 주소 없음**(집 안에서만) |

- Caddy의 `reverse_proxy`는 WebSocket 업그레이드를 자동으로 넘겨서, wss 터널을 따로 설정할 필요가 없었습니다.
- 웹 채팅은 답이 조금씩 흘러나오는(스트리밍) 화면이라, 응답을 모았다 압축하는 `encode`는 넣지 않았습니다.

---

## 💻 원격 PC(frpc)

```toml
serverAddr = "frp.example.duckdns.org"
serverPort = 443
loginFailExit = false
auth.method = "token"
auth.tokenSource.type = "file"
auth.tokenSource.file.path = "/Users/me/.config/frp/token"
auth.additionalScopes = ["HeartBeats", "NewWorkConns"]
transport.protocol = "wss"

[[proxies]]
name = "remote-webui"
type = "tcp"
localIP = "127.0.0.1"
localPort = 3000
remotePort = 3000

[[proxies]]
name = "remote-ollama"
type = "tcp"
localIP = "127.0.0.1"
localPort = 11434
remotePort = 11434

[[proxies]]
name = "remote-ssh"
type = "tcp"
localIP = "127.0.0.1"
localPort = 22
remotePort = 2222
```

| 설정 | 하는 일 |
|---|---|
| `serverPort = 443` + `transport.protocol = "wss"` | HTTPS(443) 위의 WebSocket으로 접속 — 일반 웹 접속처럼 보임 |
| `loginFailExit = false` | 처음 접속에 실패해도 끝내지 않고 계속 재시도(기본은 종료) |
| `localIP = "127.0.0.1"` | 원격 PC 안에서만 열린 서비스를 frpc가 안에서 받아 넘김 |

```bash
brew install frpc
brew services start frpc
# 설정: /opt/homebrew/etc/frp/frpc.toml
# 로그: /opt/homebrew/var/log/frpc.log
```

> ⚠️ 원격 PC의 ollama·Open WebUI는 **127.0.0.1에만** 열어 둡니다. 그러면 그 PC가 있는 와이파이의 다른 기기에서는 보이지 않고, frpc만 안에서 연결해 집으로 넘깁니다.

---

## 🧪 시험 결과

| 시험 | 결과 |
|---|---|
| frpc 로그인 | `login to server success`, 프록시 3개 `start proxy success` — wss로 Caddy 뒤 frps에 한 번에 붙음 |
| 터널 → ollama `/api/tags` | 모델 목록 응답 |
| 터널 → 웹 채팅 | HTTP 200 |
| 터널 → SSH | `SSH-2.0-OpenSSH_10.2` 배너 |
| **허용 안 된 포트(4444)** | 임시 클라이언트로 시도 → **`port not allowed`** 거절(토큰이 맞아도) |
| 웹 채팅 주소, 로그인 전 | 302 → 로그인 화면. 가짜 `Remote-User` 헤더를 보내도 302 |
| NetworkPolicy | Caddy → frps 열림, 다른 앱 → frps 거절 |

---

## 👀 겪은 것

### 인증서를 받자마자 스캐너가 왔다

새 주소의 인증서가 발급되고 **몇 초 만에** `/.git/HEAD`, `/.ssh/id_rsa`, `/docker-compose.yml` 같은 요청이 들어왔습니다. 인증서 투명성(Certificate Transparency) 로그는 발급된 모든 인증서를 누구나 볼 수 있게 공개하는 기록이라, **새 주소는 만들자마자 공개된다**고 봐야 합니다.

frps는 웹 서버가 아니어서 이런 요청은 모두 502로 끝났습니다. 그래도 **새 주소는 만들자마자 공격 대상이 된다는 전제**로 토큰·허용 포트·로그인을 미리 갖춰 두는 게 맞습니다.

### 토큰이 중간에 바뀌어 있었다

원격 데스크톱으로 토큰을 옮기다가 클립보드 동기화가 중간에 덮어써서 다른 값이 들어간 적이 있습니다. 토큰은 화면에 띄우지 않고, **길이와 지문(sha256 앞 몇 글자)으로 비교**해 같은지 확인하는 습관을 들였습니다.

```bash
# 토큰 자체는 출력하지 않고 길이와 지문만 비교
wc -c < ~/.config/frp/token
shasum -a 256 ~/.config/frp/token | cut -c1-12
```

### 브라우저로 frp 주소를 열면 502

정상입니다. 터널 입구는 웹사이트가 아니라 frpc만 붙는 곳입니다.

---

## 🔐 보안 체크리스트

| 항목 | 방법 |
|---|---|
| 토큰 | 파일로 보관(설정 파일·화면·채팅·AI 도구에 노출하지 않음) |
| 열 수 있는 포트 | `allowPorts`로 제한, `maxPortsPerClient`로 개수 상한 |
| 터널 끝(서버 쪽) | 클러스터 안(ClusterIP)에만. 바깥에는 로그인 있는 웹만 |
| 원격 PC 서비스 | 127.0.0.1에만 바인딩 |
| ollama API | 인증이 없어 모델 삭제도 가능 → **바깥에 직접 열지 않기** |
| 들어오는 연결 | NetworkPolicy로 Caddy만 |

> ⚠️ 회사·학교 같은 관리되는 망에서는 "방화벽을 통과하는 터널" 자체가 정책 위반일 수 있습니다. 쓰기 전에 그 망의 정책을 확인하세요.

---

## ❓ 자주 묻는 질문

### frp와 VPN은 무엇이 다른가요?

VPN은 기기끼리 네트워크 전체를 잇고, frp는 정해 둔 포트만 잇습니다. 원격 PC의 서비스 몇 개만 집에서 쓰면 되는 경우라면 frp가 범위가 좁아 관리하기 쉽습니다.

### ngrok이나 Cloudflare Tunnel 대신 frp를 쓰는 이유는?

서버를 직접 운영할 수 있는 오픈소스라 무료이고, 트래픽이 외부 서비스를 거치지 않습니다. 이미 집 서버와 HTTPS 입구가 있다면 추가 비용 없이 붙일 수 있습니다.

### 터널이 끊기면 어떻게 되나요?

frpc는 끊기면 다시 접속합니다. `loginFailExit = false`로 두면 처음 접속에 실패해도 끝내지 않고 계속 시도하고, `brew services`가 프로세스 자체도 다시 띄워 줍니다.

### 부하는 얼마나 되나요?

텍스트 위주의 웹 채팅과 API 요청이라 frps·frpc 부하는 거의 없습니다. 무거운 모델 실행은 원격 PC가 맡습니다.

### 웹 브라우저로 frp 주소를 열었더니 502가 나와요.

정상입니다. 터널 입구는 웹사이트가 아니라 frpc만 연결하는 곳이라, 브라우저 요청에는 응답할 내용이 없습니다.

---

## 📚 참고

- [frp — GitHub](https://github.com/fatedier/frp)
- [frps 전체 설정 예시](https://github.com/fatedier/frp/blob/dev/conf/frps_full_example.toml)
- [frpc 전체 설정 예시](https://github.com/fatedier/frp/blob/dev/conf/frpc_full_example.toml)
- [frp 문서](https://gofrp.org/en/docs/)
- [Docker Hub — fatedier/frps](https://hub.docker.com/r/fatedier/frps)
- [Homebrew — frpc](https://formulae.brew.sh/formula/frpc)
- [Caddy — reverse_proxy](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy)
- [Certificate Transparency](https://certificate.transparency.dev/)
