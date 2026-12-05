---
title: "WireGuard vs Tailscale vs Headscale vs frp — 집 서버 원격 연결, 무엇을 고를까"
date: 2026-12-04
tags: [wireguard, tailscale, headscale, frp, vpn, reverse-tunnel, netbird, home-server, remote-access]
description: "WireGuard·Tailscale·Headscale·frp를 방식, 공유기 포트, 막힌 망 통과, 관리 화면, 완전 자체 운영 여부로 한 표에 비교하고 상황별로 무엇을 고를지 정리합니다. NetBird·Nebula·ZeroTier·Cloudflare Tunnel도 짧게 함께 봅니다."
series: "원격 연결 도구"
---

집 서버에 밖에서 닿는 방법은 크게 **VPN(WireGuard)**, **메시 VPN(Tailscale·Headscale)**, **역방향 터널(frp)** 세 가지입니다. 기준은 "누가 키와 주소를 나눠 주나"와 "어디까지 열리나"입니다. 이 글에서는 시리즈 1~4편의 도구를 한 표로 묶어 비교하고, 상황별로 무엇을 고르면 되는지 정리합니다. NetBird·Nebula·ZeroTier·Cloudflare Tunnel 같은 다른 선택지도 짧게 함께 봅니다.

> 이 글은 「원격 연결 도구」 시리즈 5편(마지막)입니다.
> 1편 [WireGuard](/networking/remote-access/wireguard-vpn-basics/) · 2편 [Tailscale](/networking/remote-access/tailscale-mesh-vpn-guide/) · 3편 [Headscale](/networking/remote-access/headscale-self-hosted-tailscale/) · 4편 [frp](/networking/remote-access/frp-reverse-tunnel-home-server/)

---

## 🧭 한눈에 보는 차이

| | 방식 | 누가 키·주소를 나눠 주나 | 연결 범위 |
|---|---|---|---|
| WireGuard | VPN(점 대 점) | 내가 직접 설정 파일에 | 두 기기가 서로의 모든 포트 |
| Tailscale | 메시 VPN | Tailscale 회사의 조정 서버 | 등록한 기기 전부 |
| Headscale | 메시 VPN | **내가 운영하는** 조정 서버 | 등록한 기기 전부 |
| frp | 역방향 터널 | 내 frps 서버 | **정해 둔 포트만** |

- **VPN·메시 VPN**은 기기를 같은 내부 네트워크에 넣습니다. 그 뒤로는 어떤 포트든 쓸 수 있고, 막을 것은 접근 규칙으로 막습니다.
- **역방향 터널**은 원격 PC가 밖으로 연결을 걸고, 그 연결로 **정해 둔 포트만** 서버 쪽에 열어 줍니다. 네트워크를 합치지 않습니다.
- Tailscale과 Headscale은 기기 프로그램이 같고, **조정 서버가 회사 것이냐 내 것이냐**만 다릅니다.

---

## 📊 자세한 비교표

| 항목 | WireGuard | Tailscale | Headscale | frp |
|---|---|---|---|---|
| 방식 | VPN | 메시 VPN | 메시 VPN | 역방향 터널 |
| 라이선스 | 커널 GPLv2, 도구 MIT 등 | 클라이언트 BSD-3, 조정 서버 비공개 | BSD-3 | Apache-2.0 |
| 서버 필요 | 없음(한쪽이 받는 역할) | 없음(회사 서비스) | 조정 서버 1대 | frps 서버 1대 |
| 공유기 포트 | **UDP 1개**(받는 쪽) | **없음** | 조정 서버 HTTPS(443 재사용 가능). DERP까지 직접이면 UDP 3478 추가 | **서버 쪽 1개**(기존 443 재사용 가능) |
| 양쪽 다 NAT 뒤 | ❌ 직접 연결 불가 | ✅ NAT 뚫기 + 중계 | ✅ NAT 뚫기 + 중계 | ✅ 원격 PC가 밖으로 연결 |
| UDP가 막힌 망 | ❌ | ✅ DERP(HTTPS)로 중계 | ✅ DERP(HTTPS)로 중계 | ✅ wss(443)로 통과 |
| 중계 서버 | 없음 | 회사가 전 세계에 운영 | 기본은 Tailscale 공개 DERP, 직접 운영 가능 | frps가 곧 중계 |
| 기기 추가 | 모든 상대의 설정 수정 | 로그인만 | 로그인 서버 지정 + 키 | 기기마다 frpc 설정 |
| 관리 화면 | 없음 | 웹 | 명령줄(제3자 웹 UI 있음) | 간단한 대시보드(선택) |
| 완전 자체 운영 | ✅ | ❌ | ✅(DERP까지 직접이면) | ✅ |
| 난이도 | 쉬움(기기 2대) → 기기가 늘면 힘듦 | 가장 쉬움 | 중간(서버·HTTPS·백업) | 중간(서버·인증·포트 제한) |

GitHub 별 수(2026-12-04 확인): frp 약 11.1만, Headscale 약 4.6만, Tailscale 약 4만. WireGuard는 커널에 들어 있고 별도 저장소들로 나뉘어 있어 별 수로 비교하기 어렵습니다.

### 직접 운영한 frp 구성

4편에서 직접 운영한 구성은 이 정도 규모입니다.

- 서버 frps는 집 쿠버네티스에 **pod 1개**
- 원격 PC에서 **포트 3개만** 허용(웹 채팅·ollama API·SSH)
- 공유기 포트는 **원래 있던 443 하나**를 그대로 재사용

---

## 🧩 다른 선택지

| 도구 | 한 줄 정리 | 라이선스(2026-12-04 확인) |
|---|---|---|
| **NetBird** | WireGuard 메시 VPN + 웹 관리 화면. 클라우드(무료: 사용자 5명·기기 100대)와 자체 운영 둘 다 가능. 구성 요소가 많아 Headscale보다 무거움 | 클라이언트 BSD-3. 서버(management·signal·relay)와 대시보드는 **v0.53.0부터 AGPLv3** |
| **Nebula** | Slack에서 만든 메시 VPN. 자체 CA로 발급한 **인증서**가 기기의 주소·이름·그룹을 증명. lighthouse 노드가 서로를 찾게 해 줌 | MIT |
| **ZeroTier** | 가상 이더넷 방식의 메시 네트워크. 회사 클라우드 컨트롤러가 기본 | v1.16.0(2025)부터 **에이전트는 MPL 2.0, 컨트롤러 등 `nonfree/`는 비상업 용도만 허용하는 소스 공개 라이선스** — 완전한 오픈소스는 아님 |
| **Cloudflare Tunnel** | `cloudflared`가 Cloudflare로 **밖으로만** 연결을 걸어 웹사이트를 공개. 들어오는 포트 없음. 웹 공개에는 도메인을 Cloudflare에 등록해야 함 | 서비스(`cloudflared`는 Apache-2.0) |
| **ngrok** | 로컬 서비스를 바로 인터넷 주소로 꺼내는 서비스. 무료는 개발용 도메인 1개·데이터 1GB 등 한도 | 서비스 |
| **chisel** | HTTP(WebSocket) 위에 SSH로 암호화한 TCP/UDP 터널. 바이너리 하나로 단순 | MIT |

---

## 🎯 상황별 추천

| 상황 | 추천 | 이유 |
|---|---|---|
| 기기 2대, 가장 단순하고 표준적인 방법, 공유기 포트를 열 수 있음 | **WireGuard** | 설정 파일 하나씩, 서버·외부 서비스 없음 |
| 빨리 쓰고 싶고 외부 서비스를 써도 괜찮음 | **Tailscale**(무료 플랜) | 로그인만 하면 끝, 포트 없음. 개인 용도면 사용자 6명·기기 무제한 |
| 외부 서비스 없이, 기기가 여러 대로 늘어날 예정 | **Headscale**(또는 NetBird) | Tailscale의 편의는 그대로, 기기 목록은 내 서버에 |
| 포트를 늘리지 않고 특정 서비스 몇 개만, 방화벽 뒤 원격 PC | **frp** | 정해 둔 포트만 열려서 범위가 좁음. 443 재사용 |
| 웹사이트 하나만 인터넷에 공개 | **Cloudflare Tunnel** 등 | 들어오는 포트 없이 공개. 대신 Cloudflare를 거침 |
| 가족 기기 여러 대를 한 네트워크로 | **Tailscale** 또는 **Headscale** | 기기마다 앱 로그인만, 기기 이름으로 접속 |
| 회사·학교 망 안에서 | 먼저 **정책 확인** | VPN·터널 자체가 금지일 수 있음 |

### 고르는 순서

1. **열 범위**가 "서비스 몇 개"면 역방향 터널(frp), "기기 전체"면 VPN 계열
2. VPN 계열이면 **기기 수**: 2대면 WireGuard, 늘어날 예정이면 메시 VPN
3. 메시 VPN이면 **외부 서비스를 써도 되나**: 된다면 Tailscale, 아니면 Headscale·NetBird

---

## 💡 설계 팁

### 부르는 쪽은 고정 이름만 쓰게

집 안 앱이 원격 PC를 **쿠버네티스 Service 하나(예: `remote`)의 이름**으로만 부르게 해 두면, 나중에 터널 방식을 바꿔도 앱 설정은 그대로입니다. frp에서 Headscale로 바꾸면 그 Service가 가리키는 곳만 바꾸면 됩니다. 4편 [frp 글의 Service 구성](/networking/remote-access/frp-reverse-tunnel-home-server/)에 예시가 있습니다.

### 새 주소는 만들자마자 스캐너가 온다

인증서를 발급받으면 그 주소가 공개 기록(인증서 투명성 로그)에 남아서, 곧바로 스캐너가 찾아옵니다. 어떤 도구를 쓰든 **인증과 포트 제한을 먼저** 걸고 주소를 여세요.

| 도구 | 먼저 할 것 |
|---|---|
| WireGuard | 포트포워드는 그 기기의 그 UDP 포트 하나만, 개인키는 기기 밖으로 내보내지 않기 |
| Tailscale·Headscale | 접근 규칙(ACL)으로 필요한 기기·포트만 허용 |
| frp | 토큰 인증, `allowPorts`로 허용 포트 제한, wss(TLS) |

---

## ❓ 자주 묻는 질문

### 여러 도구를 같이 써도 되나요?

됩니다. 예를 들어 기기끼리는 Tailscale로 묶고, 특정 서비스 하나는 frp로 여는 식입니다. 다만 VPN끼리 같은 주소 범위를 쓰면 경로가 엉키니, WireGuard(`10.8.0.0/24` 같은 범위)와 Tailscale(`100.64.0.0/10`)처럼 겹치지 않게 두세요.

### 무료로 어디까지 되나요?

WireGuard·Headscale·frp는 소프트웨어 자체가 무료이고, 서버 비용과 관리 시간만 듭니다. Tailscale은 개인 용도 무료 플랜(사용자 6명, 기기 무제한)이 있고, NetBird 클라우드는 사용자 5명·기기 100대까지 무료입니다(2026-12-04 확인). 요금은 자주 바뀌니 쓰기 전에 공식 가격 페이지를 확인하세요.

### 가장 안전한 것은 무엇인가요?

도구보다 **운영 습관**이 더 중요합니다. 범위만 보면 정해 둔 포트만 여는 frp가 가장 좁고, WireGuard는 키가 맞지 않으면 응답하지 않아 조용합니다. 어느 쪽이든 인증, 포트·접근 규칙 제한, 업데이트를 챙기면 충분히 안전하게 쓸 수 있습니다.

### Tailscale에서 Headscale로 나중에 옮길 수 있나요?

기기 프로그램은 그대로 두고, 기기마다 로그아웃한 뒤 Headscale 주소로 다시 로그인하면 됩니다. 접근 규칙은 Headscale 쪽에 다시 적어야 합니다. 자세한 내용은 3편 [Headscale](/networking/remote-access/headscale-self-hosted-tailscale/)에 있습니다.

### 웹사이트만 공개하려면 VPN이 필요한가요?

아니요. 다른 사람이 보는 웹사이트라면 VPN보다 리버스 프록시 + HTTPS, 또는 Cloudflare Tunnel 같은 역방향 터널이 맞습니다. VPN은 "나와 내 기기만" 들어가는 길입니다.

---

## 📚 참고

- [WireGuard 공식 사이트](https://www.wireguard.com/)
- [Tailscale — Pricing](https://tailscale.com/pricing)
- [Headscale 공식 문서](https://headscale.net/)
- [fatedier/frp — GitHub](https://github.com/fatedier/frp)
- [NetBird](https://netbird.io/) · [netbirdio/netbird — GitHub](https://github.com/netbirdio/netbird)
- [NetBird — AGPL 라이선스 변경 안내](https://netbird.io/knowledge-hub/netbird-agpl-announcement)
- [slackhq/nebula — GitHub](https://github.com/slackhq/nebula)
- [ZeroTier](https://www.zerotier.com/) · [ZeroTierOne LICENSE](https://github.com/zerotier/ZeroTierOne/blob/dev/LICENSE.txt)
- [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/)
- [ngrok — Pricing](https://ngrok.com/pricing)
- [jpillora/chisel — GitHub](https://github.com/jpillora/chisel)
