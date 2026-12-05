---
title: "Headscale이란? — Tailscale 조정 서버를 직접 운영하는 오픈소스"
date: 2026-11-26
tags: [headscale, tailscale, vpn, wireguard, self-hosted, mesh-vpn, home-server, remote-access]
description: "Headscale은 Tailscale의 조정 서버를 내 서버에서 돌리는 오픈소스 구현입니다. 기기 프로그램은 Tailscale 그대로 쓰고 조정 서버만 바꾸는 구조, Tailscale과의 차이, 구성 방법, 고려할 점을 v0.29.8 공식 문서와 예시 설정 기준으로 정리합니다."
series: "원격 연결 도구"
---

Headscale은 **Tailscale의 조정 서버(control server)를 내 서버에서 돌리는 오픈소스 구현**입니다. 기기 프로그램은 Tailscale 클라이언트를 그대로 쓰고, **조정 서버만 내 것**으로 바꿉니다. 이 글에서는 Headscale이 무엇이고 Tailscale과 무엇이 같고 다른지, 어디에 쓰는지, 어떻게 구성하는지를 공식 문서(v0.29.8, 2026년 11월 릴리스) 기준으로 정리합니다.

> 이 글은 「원격 연결 도구」 시리즈 3편입니다. 2편 [Tailscale이란?](/networking/remote-access/tailscale-mesh-vpn-guide/)에서 이어지고, 4편 [frp 역방향 터널](/networking/remote-access/frp-reverse-tunnel-home-server/)로 이어집니다.
>
> 이 글은 직접 운영한 기록이 아니라 **소개와 공식 문서 기준 구성 방법**입니다.

---

## 🧭 Headscale이란?

2편에서 본 것처럼 Tailscale은 세 부분으로 이루어집니다. 기기마다 도는 클라이언트, 공개키·주소·접근 규칙을 나눠 주는 **조정 서버**, 그리고 직접 연결이 안 될 때 쓰는 **DERP 중계 서버**입니다. 이 중 클라이언트와 DERP 코드는 공개돼 있지만, 조정 서버는 Tailscale 회사의 비공개 서비스입니다.

Headscale은 그 **조정 서버 부분을 오픈소스로 다시 만든 것**입니다.

| 항목 | 내용 |
|---|---|
| 하는 일 | 기기 등록, 공개키·주소 배분, 접근 규칙(ACL) 전달 |
| 기기 쪽 | **Tailscale 클라이언트 그대로**, 로그인 서버 주소만 내 Headscale로 |
| 계정 | Tailscale 가입 없음. 사용자·기기를 내 서버에서 관리 |
| 라이선스 | BSD-3-Clause |
| 최신 버전 | v0.29.8(2026-11-26). Tailscale 클라이언트 **v1.80.0 이상** 필요 |

### 누구를 위한 도구인가?

공식 FAQ는 범위를 분명히 밝힙니다.

- 목표는 **셀프호스팅하는 사람과 취미로 실험하는 사람**에게 프로젝트·실습용 오픈소스 서버를 주는 것
- **하나의 tailnet**만 다루는 좁은 범위로, 개인이나 작은 오픈소스 단체에 맞음
- "기업용 소프트웨어가 아니다"라고 직접 적어 둠

---

## 🆚 Tailscale과 무엇이 같고 다른가?

| | Tailscale | Headscale |
|---|---|---|
| 조정 서버 | Tailscale 회사가 운영 | **내 서버** |
| 기기 프로그램 | Tailscale 클라이언트 | **같음**(로그인 서버 주소만 바꿈) |
| 관리 화면 | 웹 관리 화면 | **명령줄**(`headscale users`·`nodes`·`preauthkeys`). 공식 웹 화면 없음 — Headplane·headscale-ui 같은 **제3자 UI**가 있음(공식 아님) |
| 중계(DERP) | 회사가 전 세계에 운영 | 기본은 **Tailscale 공개 DERP**를 그대로 사용. 내장 DERP는 기본 꺼짐 |
| 기능 | 전부 | 기본 기능 대부분. **Funnel·Serve·네트워크 흐름 로그는 아직** |
| 비용 | 무료 플랜 한도(사용자 6명), 넘으면 유료 | 한도 없음. 대신 서버 비용과 관리 시간 |

### 지원하는 기능 (공식 features 페이지)

| 분류 | 기능 |
|---|---|
| 기기 등록 | 웹 인증, 사전 인증 키(pre-auth key), OIDC 로그인 |
| 이름·DNS | MagicDNS, split DNS |
| 접근 규칙 | ACL, Grants, 태그 |
| 경로 | 서브넷 라우터, 출구 노드(exit node) |
| 그 밖 | Tailscale SSH, Taildrop, Taildrive, 임시(ephemeral) 노드, IPv4·IPv6 동시, 내장 DERP 서버, Peer relay |
| **아직 없음** | Funnel, Serve, 네트워크 흐름 로그(각각 GitHub 이슈로 추적 중) |

---

## 🎯 어디에 쓰나?

- **기기 목록을 외부 서비스에 맡기기 싫을 때** — 사용자·기기·접근 규칙이 전부 내 서버에 있음
- **무료 플랜 한도를 넘을 때** — 사용자 수 제한이 없음
- **학습용** — Tailscale이 내부에서 어떻게 동작하는지 조정 서버 쪽에서 볼 수 있음
- **연구실·동아리 같은 소규모 망** — 공식 문서가 말하는 "작은 단체" 범위

---

## 🛠️ 구성 개요 (공식 문서 기준)

### 1. 설치 방법

| 방법 | 비고 |
|---|---|
| **공식 .deb 패키지** | 권장. Ubuntu 22.04 이상, Debian 12 이상. GitHub 릴리스에서 받아 `sudo apt install ./headscale.deb` |
| 단일 바이너리 | GitHub 릴리스에서 받음(고급 사용자용) |
| 컨테이너 이미지 | `docker.io/headscale/headscale:<버전>`, `ghcr.io/juanfont/headscale:<버전>`. ⚠️ 공식 FAQ는 **Docker 배포를 공식 지원하지 않는다**고 밝힘 |

### 2. 설정 파일 `config.yaml`

설정 파일은 `/etc/headscale`, `~/.headscale`, 현재 폴더 순서로 찾습니다. 아래는 v0.29.8 예시 설정(`config-example.yaml`)에서 꼭 볼 항목만 추린 것입니다.

```yaml
server_url: https://hs.example.duckdns.org   # 기기가 접속할 주소 (예시 기본값은 http://127.0.0.1:8080)
listen_addr: 127.0.0.1:8080                  # 리버스 프록시 뒤라면 로컬에서만
metrics_listen_addr: 127.0.0.1:9090
grpc_listen_addr: 127.0.0.1:50443

prefixes:
  v4: 100.64.0.0/10                          # Tailscale이 지원하는 범위(또는 그 안의 더 작은 범위)
  v6: fd7a:115c:a1e0::/48

database:
  type: sqlite                               # 공식 권장. PostgreSQL은 "유지보수 모드"
  sqlite:
    path: /var/lib/headscale/db.sqlite

dns:
  magic_dns: true
  base_domain: ts.example.internal           # server_url의 도메인과 달라야 함

derp:
  server:
    enabled: false                           # 내장 DERP는 기본 꺼짐
  urls:
    - https://controlplane.tailscale.com/derpmap/default   # Tailscale 공개 DERP 사용
```

- 고친 뒤에는 `headscale configtest`로 설정을 검사할 수 있습니다.
- `base_domain`은 MagicDNS 이름의 뒷부분(`laptop.ts.example.internal`)이고, **`server_url`의 도메인과 같으면 안 됩니다.**

### 3. HTTPS와 리버스 프록시

기기는 `server_url`로 접속하므로 바깥에서 닿는 **HTTPS 주소**가 필요합니다. 보통 Caddy·nginx 같은 리버스 프록시 뒤에 둡니다. 리버스 프록시 문서는 커뮤니티가 관리하는 페이지이고, 주의점은 이렇습니다.

- 리버스 프록시는 **WebSocket(HTTP 업그레이드)을 반드시 통과**시켜야 합니다. Tailscale 클라이언트는 POST 요청으로 `tailscale-control-protocol` 업그레이드를 합니다.
- **Cloudflare 프록시·Cloudflare Tunnel 뒤에서는 지원하지 않습니다.**
- gRPC(원격 관리용)는 프록시를 통과하지 못할 수 있습니다.

Caddy 예시(공식 문서 예시를 바탕으로 주소를 바꾸고 헤더 한 줄을 줄임):

```caddyfile
http://hs.example.duckdns.org {
    handle /generate_204 {
        respond 204
    }
    handle * {
        redir https://{host}{uri}
    }
}

hs.example.duckdns.org {
    reverse_proxy 127.0.0.1:8080 {
        header_up X-Real-IP {remote_host}
    }
}
```

Caddy는 인증서를 자동으로 발급하고, WebSocket도 별도 설정 없이 통과시킵니다. Caddy를 집 서버 입구로 쓰는 구성은 [Caddy vs Gateway API](/networking/home-server/home-server-caddy-vs-gateway-api/)에 정리해 두었습니다.

### 4. 사용자와 기기 등록

```bash
# 서버에서
headscale users create alice
headscale users list                              # 사용자 ID 확인
headscale preauthkeys create --user <USER_ID>     # 기본: 1시간 유효, 한 번만 사용
```

```bash
# 기기에서 (사전 인증 키로)
tailscale up --login-server https://hs.example.duckdns.org --authkey <사전 인증 키>
```

사전 인증 키 없이 웹 인증으로 붙일 수도 있습니다.

```bash
# 기기에서
tailscale up --login-server https://hs.example.duckdns.org
# 출력된 인증 ID를 서버에서 승인
headscale auth register --user alice --auth-id <AUTH_ID>
```

- 등록한 기기 목록은 `headscale nodes list`로 봅니다.
- ⚠️ 사전 인증 키는 비밀번호와 같습니다. 글·채팅·저장소에 남기지 마세요.

### 5. 쿠버네티스에 올린다면

공식 문서에 쿠버네티스 매니페스트는 없지만, 구조는 단순합니다.

| 리소스 | 역할 |
|---|---|
| Deployment(복제 1개) | headscale 컨테이너. `config.yaml`은 ConfigMap으로 |
| PersistentVolumeClaim | SQLite 파일(`/var/lib/headscale`) 보존 |
| Service | 리버스 프록시가 8080으로 연결 |
| 리버스 프록시 | `hs.` 주소를 Service로 넘김(WebSocket 허용) |

- SQLite를 쓰므로 **복제는 1개**로 둡니다.
- 내장 DERP를 켜면 UDP 3478(STUN)을 바깥에 열어야 해서, 리버스 프록시만으로는 부족합니다(아래 DERP 참고).

### 6. 기기 쪽 지원

| OS | 지원 |
|---|---|
| Linux·OpenBSD·FreeBSD | `--login-server` 옵션으로 바로 |
| Windows·macOS·iOS·tvOS·Android | 지원하지만 **로그인 서버를 바꾸는 추가 설정 필요** — [Windows](https://headscale.net/stable/usage/connect/windows/), [Apple](https://headscale.net/stable/usage/connect/apple/), [Android](https://headscale.net/stable/usage/connect/android/) 안내 참고 |

- Headscale은 **최근 10개 Tailscale 클라이언트 버전**을 지원하는 것을 목표로 합니다.
- v0.29.x는 클라이언트 v1.80.0 이상이 필요하고, v0.29.7 보안 릴리스는 클라이언트 v1.104.4 이상을 권장합니다.

---

## 🛰️ DERP 중계까지 직접 운영하려면

기본 설정은 조정 서버만 내 것이고, 중계는 **Tailscale의 공개 DERP 서버**를 씁니다. 중계될 때도 데이터는 WireGuard로 암호화돼 있어 DERP 서버는 내용을 볼 수 없습니다. 중계까지 내 서버로 하려면 내장 DERP를 켭니다.

```yaml
derp:
  server:
    enabled: true
    region_id: 999
    stun_listen_addr: "0.0.0.0:3478"
    ipv4: 198.51.100.1      # 서버의 공인 IPv4(예시)
    ipv6: 2001:db8::1       # 서버의 공인 IPv6(예시)
```

| 필요한 것 | 이유 |
|---|---|
| TCP 443 | DERP 중계(HTTPS). 그래서 `server_url`이 반드시 https여야 함(예시 설정 주석) |
| **UDP 3478** | STUN — 기기가 자기 바깥 주소를 알아내는 데 씀. **리버스 프록시로는 넘길 수 없고 바깥에 직접 열어야 함** |

- 내장 DERP는 TCP 80의 캡티브 포털 확인(`/generate_204`)을 지원하지 않습니다. 그래서 위 Caddy 예시에서 `/generate_204`에 204를 돌려주는 것입니다.
- Tailscale DERP를 목록에서 빼고 내 DERP 하나만 두면, 공식 문서 표현 그대로 **단일 장애점(single point of failure)**이 됩니다.

---

## ⚠️ 고려할 점

- **서버가 꺼지면**: Tailscale 문서 기준으로, 이미 붙어 있던 기기끼리의 연결은 기기에 저장된 키·규칙으로 계속 동작합니다. 하지만 새 기기 추가, 키 교체, 접근 규칙 변경, 키 폐기는 조정 서버가 돌아올 때까지 안 됩니다. Headscale도 조정 서버 역할이므로 **붙어 있던 연결은 유지되고, 나머지는 서버가 필요하다**고 보면 됩니다.
- **업데이트·백업·보안 패치는 내 몫**입니다. v0.29.7처럼 보안 릴리스가 나오면 서버와 클라이언트를 함께 올려야 할 수 있습니다. SQLite 파일 백업도 챙겨야 합니다.
- **"완전 자체 운영"이려면 DERP까지 직접** 돌려야 하고, 그러면 UDP 3478을 열어야 합니다. 포트를 전혀 열 수 없는 환경이라면 4편 [frp](/networking/remote-access/frp-reverse-tunnel-home-server/) 같은 역방향 터널이 맞을 수 있습니다.
- **기업용이 아닙니다.** 여러 tailnet, 세밀한 관리 화면, 지원 계약이 필요하면 Tailscale 유료 플랜이 맞습니다.

---

## ❓ 자주 묻는 질문

### Tailscale 계정이 필요한가요?

아니요. 기기에는 Tailscale 클라이언트 프로그램만 있으면 되고, 로그인은 Tailscale이 아니라 내 Headscale 서버로 합니다. 사용자와 기기는 `headscale users`·`headscale nodes` 명령으로 내 서버에서 관리합니다.

### Tailscale에서 Headscale로 옮겨 올 수 있나요?

기기 쪽 프로그램은 그대로 두고, 기기마다 Tailscale에서 로그아웃한 뒤 `--login-server`로 내 Headscale에 다시 로그인하면 됩니다. 기기 목록·접근 규칙을 자동으로 옮겨 주는 기능은 없으므로, 접근 규칙(ACL)은 Headscale 쪽에 다시 적어야 합니다.

### 웹 관리 화면은 없나요?

공식 웹 화면은 없고 명령줄로 관리합니다. Headplane·headscale-ui 같은 커뮤니티 웹 UI가 있지만 Headscale 개발자들이 관리하는 것은 아니므로, 쓸 때는 각 프로젝트의 버전 호환성을 확인하세요.

### Docker로 띄워도 되나요?

공식 컨테이너 이미지는 있지만, 공식 FAQ는 Docker 배포를 공식 지원하지 않는다고 밝힙니다. 권장 방법은 .deb 패키지나 바이너리입니다. 컨테이너로 쓴다면 설정 파일과 SQLite 파일을 볼륨으로 보존하세요.

### NetBird 같은 다른 도구와는 어떻게 다른가요?

시리즈 5편 [원격 연결 도구 비교](/networking/remote-access/vpn-tunnel-tools-comparison/)에서 WireGuard·Tailscale·Headscale·frp 등을 한 표로 비교합니다.

---

## 📚 참고

- [Headscale 공식 문서](https://headscale.net/stable/)
- [Headscale — FAQ](https://headscale.net/stable/about/faq/)
- [Headscale — Features](https://headscale.net/stable/about/features/)
- [Headscale — Clients](https://headscale.net/stable/about/clients/)
- [Headscale — Getting started](https://headscale.net/stable/usage/getting-started/)
- [Headscale — Reverse proxy](https://headscale.net/stable/ref/integration/reverse-proxy/)
- [Headscale — DERP](https://headscale.net/stable/ref/derp/)
- [Headscale — Web UI](https://headscale.net/stable/ref/integration/web-ui/)
- [juanfont/headscale — GitHub](https://github.com/juanfont/headscale)
- [juanfont/headscale — Releases](https://github.com/juanfont/headscale/releases)
- [Tailscale — DERP servers](https://tailscale.com/kb/1232/derp-servers)
- [Tailscale — What happens if the coordination server is down?](https://tailscale.com/kb/1091/what-happens-if-the-coordination-server-is-down)
