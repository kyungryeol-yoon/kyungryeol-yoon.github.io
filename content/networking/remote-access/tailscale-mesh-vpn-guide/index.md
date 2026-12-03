---
title: "Tailscale이란? — WireGuard 위의 메시 VPN, 무료·유료 플랜과 주요 기능"
date: 2026-11-28
tags: [tailscale, vpn, wireguard, mesh-vpn, magicdns, home-server, remote-access, derp]
description: "Tailscale은 기기마다 로그인만 하면 WireGuard로 서로 연결해 주는 메시 VPN입니다. 조정 서버·DERP 중계의 구조, 무료 플랜(6명·기기 무제한) 한도와 유료 플랜 차이, MagicDNS·SSH·Exit Node 같은 기능을 2026년 12월 기준으로 정리합니다."
series: "원격 연결 도구"
---

Tailscale은 **WireGuard를 바탕으로, 기기마다 로그인만 하면 서로 자동으로 연결되는 메시(mesh) VPN 서비스**입니다. WireGuard에서 직접 하던 키 교환·주소 관리를 Tailscale의 조정 서버가 대신해 주고, 공유기 포트를 열지 않아도 대부분 기기끼리 바로 연결됩니다. 이 글에서는 Tailscale이 어떻게 동작하는지, 무료로 어디까지 되고 유료는 무엇이 다른지, 주요 기능과 고려할 점을 2026년 12월 기준으로 정리합니다.

> 이 글은 「원격 연결 도구」 시리즈 2편입니다. 1편 [WireGuard란?](/networking/remote-access/wireguard-vpn-basics/)에서 이어지고, 3편 [Headscale — 조정 서버를 직접 운영](/networking/remote-access/headscale-self-hosted-tailscale/)으로 이어집니다.

---

## 🕸️ Tailscale이란?

### WireGuard와 무엇이 다른가?

| | WireGuard (1편) | Tailscale |
|---|---|---|
| 비유 | 복도를 **하나씩 직접** 놓기 | 복도망 + **관리실(조정 서버)** 이 기기끼리 서로 찾아 연결해 줌 |
| 키 교환 | 기기마다 상대 공개키를 직접 적음 | 로그인하면 자동 |
| 주소 관리 | 직접 정함(`10.8.0.x`) | 자동 배정 + 기기 이름으로 접속(MagicDNS) |
| NAT 뒤 기기 | 한쪽은 포트포워드 필요 | 대부분 자동으로 뚫음, 안 되면 중계 |
| 기기 추가 | 모든 상대 설정 파일 수정 | 새 기기에서 로그인만 |

### 어떻게 동작하나?

Tailscale은 세 부분으로 이루어집니다.

| 구성 요소 | 하는 일 |
|---|---|
| 클라이언트(`tailscaled`) | 각 기기에서 WireGuard 터널을 만들고 유지 |
| **조정 서버**(Tailscale 회사가 운영) | 기기들의 공개키·주소·접근 규칙을 나눠 주는 "공개키 보관함". 데이터는 거의 지나가지 않음 |
| **DERP 중계 서버** | 기기끼리 직접 연결이 안 될 때 마지막 수단으로 중계 |

- **데이터는 가능하면 기기끼리 직접** 오갑니다. NAT 뒤에 있어도 STUN·ICE 같은 표준 기법으로 구멍을 뚫어 연결합니다.
- 직접 연결이 끝내 안 되면 **DERP 서버를 거쳐** HTTPS로 중계합니다. 그래서 대부분의 방화벽을 통과합니다.
- 중계될 때도 데이터는 WireGuard로 암호화돼 있어서, **DERP 서버는 내용을 풀어 볼 수 없습니다**(공식 문서).

### 어디까지 오픈소스인가?

| 부분 | 공개 여부 |
|---|---|
| `tailscaled`, `tailscale` 명령줄 도구 | ✅ BSD-3-Clause |
| DERP 중계 서버 코드 | ✅ 공개 |
| macOS·Windows·iOS 등 화면 있는 앱 | ❌ 비공개 |
| **조정 서버** | ❌ 비공개(Tailscale 회사 서비스) |

조정 서버가 비공개라서, 이를 직접 운영하려는 오픈소스 구현이 나왔습니다. 그게 3편의 [Headscale](/networking/remote-access/headscale-self-hosted-tailscale/)입니다.

---

## 🧰 주요 기능

| 기능 | 하는 일 | 플랜 |
|---|---|---|
| MagicDNS | `home-server`, `laptop`처럼 **기기 이름으로 접속** | 모든 플랜 |
| ACL·Grants(접근 규칙) | 누가 어느 기기·포트에 닿을 수 있는지 정함 | 모든 플랜(그룹 수는 플랜별 한도) |
| Tailscale SSH | SSH 키 관리 없이 tailnet 계정으로 SSH. 서버 쪽은 리눅스·macOS 오픈소스판에서 동작 | 모든 플랜(고급 기능은 Premium 이상) |
| Exit Node | 다른 기기를 거쳐 인터넷 사용 — 공용 와이파이에서 집 회선으로 나가기 | 모든 플랜 |
| Subnet Router | Tailscale을 깔 수 없는 기기(프린터·NAS)까지 닿게 | 모든 플랜 |
| Serve | 내 서비스를 **tailnet 안에서만** 공개 | — |
| Funnel | 내 서비스를 **인터넷에** 공개(443·8443·10000 포트만, 베타) | 모든 플랜 |
| Taildrop | 내 기기끼리 파일 보내기(알파, 관리 화면에서 켜야 함) | 모든 플랜 |

> **Tip**: tailnet은 내 계정에 묶인 Tailscale 네트워크(기기 모음)를 부르는 이름입니다.

---

## 💰 플랜과 요금 (2026년 12월 기준)

| 플랜 | 가격 | 핵심 |
|---|---|---|
| **Personal** | **무료** | **사용자 6명까지, 기기 수 무제한**, ACL 그룹 3개, 비상업 용도 |
| Standard | 사용자당 월 $8 | 사용자 무제한, SCIM, ACL 그룹 10개, 기기 상태 확인 연동 |
| Premium | 사용자당 월 $18 | 고급 Tailscale SSH, 네트워크 흐름 로그·로그 스트리밍, 일시 접근 권한 |
| Enterprise | 별도 견적 | 기기 한도·하위 도메인 조정, 청구서 결제 |

- 설정 변경 기록(감사 로그)과 Webhook은 **모든 플랜**에서 됩니다.
- 예전의 "Personal Plus" 플랜은 지금은 새로 가입할 수 없는 이전 플랜입니다.
- 요금과 한도는 자주 바뀌니, 쓰기 전에 [공식 가격 페이지](https://tailscale.com/pricing)를 확인하세요.

**개인·가족의 집 서버 용도라면 무료 플랜으로 충분합니다.** 사용자 6명에 기기 수 제한이 없고, 위 주요 기능 대부분이 무료 플랜에 들어 있습니다.

---

## 🛠️ 설치하고 시작하기

### macOS

| 방법 | 특징 |
|---|---|
| **독립 실행판(Standalone)** — 공식 권장 | Tailscale 서버에서 직접 받음, Apple ID 불필요, 앱 안에서 업데이트. Homebrew로는 `brew install --cask tailscale-app` |
| Mac App Store | 샌드박스 앱, App Store로 업데이트 |
| 오픈소스 명령줄판 | 화면 없이 `tailscale`·`tailscaled`만. Homebrew로는 `brew install tailscale`. 맥을 Tailscale SSH 서버로 쓰려면 이 판이 필요 |

- 요구 사항: macOS 13(Ventura) 이상
- ⚠️ App Store판과 독립 실행판을 **한 맥에 같이 설치하지 마세요**(공식 안내).

### 리눅스

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

- `tailscale up`을 실행하면 로그인 주소가 나옵니다. 브라우저에서 로그인하면 이 기기가 tailnet에 들어갑니다.

### 확인

```bash
tailscale status          # tailnet의 기기 목록과 연결 상태
tailscale ping home-server # 직접 연결인지 DERP 중계인지 확인
```

- 기기 승인·이름 변경·접근 규칙은 웹 관리 화면(admin console)에서 합니다.

---

## 🎯 어디에 쓰나?

- **집 서버·NAS에 밖에서 접속** — 공유기 포트를 거의 열 필요가 없음
- **여러 장소의 기기 묶기** — 집·다른 장소의 PC·노트북·휴대폰을 한 네트워크로
- **개발 서버 접근** — 관리 포트를 인터넷에 열지 않고 tailnet 안에만
- **가족 기기 원격 지원** — 기기 이름으로 바로 접속

---

## ⚠️ 고려할 점

- **조정 서버가 회사 서비스**입니다. 계정과 기기 목록, 접근 규칙이 Tailscale에 있습니다. 서비스 정책이나 요금이 바뀌면 영향을 받습니다.
- **회사·학교 망**에서는 VPN 사용 자체가 정책상 허용되는지 먼저 확인하세요.
- 조정 서버까지 **완전히 직접 운영**하고 싶다면 → 3편 [Headscale](/networking/remote-access/headscale-self-hosted-tailscale/)

---

## ❓ 자주 묻는 질문

### 내 트래픽이 Tailscale 회사를 지나가나요?

기기끼리 직접 연결되면 지나가지 않습니다. 직접 연결이 안 돼 DERP 중계를 거칠 때만 Tailscale의 중계 서버를 지나가는데, 이때도 WireGuard로 암호화된 채라 중계 서버는 내용을 풀어 볼 수 없습니다. 조정 서버에는 데이터가 아니라 공개키·기기 목록 같은 정보만 오갑니다.

### 무료 플랜으로 충분한가요?

개인·가족 용도라면 대부분 충분합니다. 무료 플랜은 사용자 6명까지, 기기 수 제한이 없고, MagicDNS·Tailscale SSH·Exit Node·Subnet Router 등 주요 기능이 들어 있습니다. 상업 용도나 사용자가 더 많으면 유료 플랜이 필요합니다.

### 공유기 포트포워드가 필요한가요?

대부분 필요 없습니다. NAT를 뚫어 기기끼리 직접 연결하고, 안 되면 DERP 중계로 연결합니다. 다만 직접 연결이 더 빠르니, 속도가 중요하면 `tailscale ping`으로 연결 방식을 확인해 보세요.

### WireGuard와 같이 쓸 수 있나요?

같은 기기에서 둘 다 쓸 수는 있지만, 주소 범위가 겹치지 않게 주의해야 합니다. 보통은 Tailscale로 옮기면 따로 WireGuard를 둘 이유가 줄어듭니다.

### 어떤 macOS판을 깔아야 하나요?

대부분은 공식 권장인 **독립 실행판**이면 됩니다. 이 맥을 Tailscale SSH 서버로 쓰거나 화면 없이 관리하려면 오픈소스 명령줄판(`brew install tailscale`)을 고려하세요.

---

## 📚 참고

- [Tailscale — Pricing](https://tailscale.com/pricing)
- [Tailscale — What is Tailscale?](https://tailscale.com/kb/1151/what-is-tailscale)
- [Tailscale — How Tailscale works](https://tailscale.com/blog/how-tailscale-works)
- [Tailscale — DERP servers](https://tailscale.com/kb/1232/derp-servers)
- [Tailscale — MagicDNS](https://tailscale.com/kb/1081/magicdns)
- [Tailscale — ACLs](https://tailscale.com/kb/1018/acls)
- [Tailscale — Tailscale SSH](https://tailscale.com/kb/1193/tailscale-ssh)
- [Tailscale — Exit nodes](https://tailscale.com/kb/1103/exit-nodes)
- [Tailscale — Serve](https://tailscale.com/kb/1312/serve)
- [Tailscale — macOS variants](https://tailscale.com/kb/1065/macos-variants)
- [tailscale/tailscale — GitHub](https://github.com/tailscale/tailscale)
