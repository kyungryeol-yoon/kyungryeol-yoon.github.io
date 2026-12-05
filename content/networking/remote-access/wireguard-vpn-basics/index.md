---
title: "WireGuard란? — 가장 단순하고 빠른 오픈소스 VPN 기본기"
date: 2026-08-12
tags: [wireguard, vpn, networking, home-server, remote-access, udp, wg-quick, self-hosted]
description: "WireGuard는 공개키 한 쌍과 설정 파일 하나로 두 기기 사이에 암호화된 전용 복도를 만드는 오픈소스 VPN입니다. 핵심 개념(Peer·AllowedIPs·Endpoint), 양쪽 설정 예시, 키 만들기, 한계와 자주 묻는 질문까지 처음 쓰는 사람 눈높이로 정리합니다."
series: "원격 연결 도구"
---

WireGuard는 **기기마다 공개키·개인키 한 쌍과 짧은 설정 파일 하나로, 두 기기 사이에 암호화된 터널을 만드는 오픈소스 VPN**입니다. 설정이 단순하고 빠르며, 키가 맞지 않는 상대에게는 아예 응답하지 않아 조용합니다. 이 글에서는 WireGuard가 무엇이고 어디에 쓰는지, 핵심 개념과 양쪽 설정 예시, 그리고 한계까지 처음 쓰는 사람 눈높이로 정리합니다.

> 이 글은 「원격 연결 도구」 시리즈 1편입니다. 2편 [Tailscale — WireGuard 위의 메시 VPN](/networking/remote-access/tailscale-mesh-vpn-guide/)에서 "기기가 많아질 때" 이야기를 이어 가고, 4편 [frp 역방향 터널](/networking/remote-access/frp-reverse-tunnel-home-server/), 5편 [도구 비교](/networking/remote-access/vpn-tunnel-tools-comparison/)로 마무리합니다.

---

## 🔐 WireGuard란?

### VPN이란?

VPN은 **두 건물 사이에 만드는 전용 복도**입니다. 인터넷이라는 공용 도로를 지나가지만, 복도 안의 대화는 암호화돼 바깥에서 볼 수 없고, 양쪽은 마치 같은 건물 안에 있는 것처럼 내부 주소로 서로를 부릅니다.

WireGuard는 그 복도를 만드는 **가장 단순한 방법**입니다. 기기마다 설정 파일 하나씩만 있으면 됩니다.

### 특징

| 특징 | 내용 |
|---|---|
| 단순함 | 키 한 쌍 + 상대의 공개키·주소만 적으면 끝. 아주 적은 코드로 구현하도록 설계됨 |
| 빠름 | IPsec·OpenVPN보다 가볍고 빠른 것을 목표로 함(공식 소개) |
| 최신 암호 | Noise 프로토콜 프레임워크, Curve25519, ChaCha20-Poly1305, BLAKE2s, SipHash24, HKDF |
| 조용함 | **인증되지 않은 상대에게는 전혀 응답하지 않음** → 포트를 열어 둬도 스캔에 잘 드러나지 않음 |
| 어디서나 | 리눅스에서 시작해 Windows·macOS·BSD·iOS·Android 지원. 리눅스는 커널 5.6부터 기본 포함 |
| 라이선스 | 커널 부분은 GPLv2, 나머지 도구·앱은 MIT·BSD·Apache 2.0·GPL 등 |

---

## 🧩 핵심 개념

| 개념 | 뜻 |
|---|---|
| 인터페이스(`wg0`) | 기기에 생기는 **가상 네트워크 카드**. VPN 안의 주소(예: `10.8.0.1`)를 가짐 |
| 공개키·개인키 | 기기마다 한 쌍. **상대에게는 공개키만** 주고, 개인키는 기기 밖으로 내보내지 않음 |
| Peer | 연결할 상대 기기 |
| AllowedIPs | 이 상대에게 **보낼 주소 범위이자, 이 상대에게서 받을 수 있는 주소 범위**(라우팅 + 허용 목록) |
| Endpoint | 상대의 실제 주소:포트. **한쪽만 적어도 됨** — 접속을 받으면 상대 주소를 자동으로 알아냄 |
| PersistentKeepalive | NAT 뒤 기기가 길이 닫히지 않게 주기적으로 보내는 신호. 기본은 꺼짐, 보통 25초 |

![WireGuard — 공개키를 서로 적어 두고, UDP 포트 하나로 두 기기 사이에 전용 복도](wireguard-tunnel.svg)

---

## 🛠️ 설정 예시 — 집 서버 ↔ 다른 장소의 원격 PC

집 서버가 접속을 받고(포트포워드 1개), 원격 PC가 집으로 연결을 거는 구성입니다. 주소는 예시 값입니다.

### 1. 키 만들기 (양쪽 기기에서 각각)

```bash
umask 077
wg genkey | tee private.key | wg pubkey > public.key
```

- `private.key`(개인키)는 그 기기에만 두고, `public.key`(공개키)만 상대에게 알려 줍니다.

### 2. 집 서버 `/etc/wireguard/wg0.conf`

```ini
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
PrivateKey = <서버 개인키>

[Peer]
# 원격 PC
PublicKey = <원격 PC 공개키>
AllowedIPs = 10.8.0.2/32
```

### 3. 원격 PC `wg0.conf`

```ini
[Interface]
Address = 10.8.0.2/24
PrivateKey = <원격 PC 개인키>

[Peer]
# 집 서버
PublicKey = <서버 공개키>
Endpoint = example.duckdns.org:51820
AllowedIPs = 10.8.0.0/24
PersistentKeepalive = 25
```

| 줄 | 왜 이렇게 |
|---|---|
| 서버 `AllowedIPs = 10.8.0.2/32` | 이 상대에게서는 `10.8.0.2` 하나만 받음 |
| 원격 PC `AllowedIPs = 10.8.0.0/24` | VPN 주소 전체를 이 터널로 보냄 |
| 원격 PC `Endpoint` | 집 서버의 바깥 주소(동적 DNS) + 포트포워드한 포트 |
| 서버에는 `Endpoint` 없음 | 원격 PC가 먼저 접속해 오면 주소를 자동으로 알아냄 |
| `PersistentKeepalive = 25` | 원격 PC가 NAT 뒤에 있어서, 25초마다 신호를 보내 길을 열어 둠 |

> ⚠️ `51820`은 기본값이 아니라 예시에 흔히 쓰는 관례 포트입니다. `ListenPort`를 적지 않으면 켤 때마다 무작위 포트가 잡히니, 포트포워드를 할 쪽은 꼭 적어 두세요.

### 4. 켜고 확인하기

```bash
sudo wg-quick up wg0      # 켜기
sudo wg show              # 상태: 상대 공개키, 마지막 핸드셰이크, 주고받은 양
ping 10.8.0.1             # 원격 PC에서 집 서버의 VPN 주소로
sudo wg-quick down wg0    # 끄기
```

### macOS에 설치하기

| 방법 | 쓰임새 |
|---|---|
| App Store의 WireGuard 앱 | 설정 파일을 불러와 켜고 끄는 화면 |
| `brew install wireguard-tools` | 명령줄 도구(`wg`, `wg-quick`) |

---

## 🎯 어디에 쓰나?

- **집 서버에 밖에서 안전하게 접속** — 관리 화면·SSH를 인터넷에 열지 않고 VPN 안에서만
- **두 장소의 네트워크 잇기** — 집과 다른 장소의 기기를 같은 내부 주소 체계로
- **클라우드 서버 관리망** — 관리용 포트는 VPN 안에만 열기
- **다른 도구의 바탕 기술** — Tailscale·Headscale·NetBird 같은 도구가 WireGuard 위에서 동작합니다(다음 글들)

---

## ⚠️ 한계 — 솔직하게

| 한계 | 왜 문제인가 |
|---|---|
| **한쪽은 바깥에서 닿는 UDP 포트가 필요** | 공유기 포트포워드 1개(예: 51820/udp). **양쪽 다 NAT 뒤면 직접 연결할 수 없음** |
| UDP·VPN이 막힌 망 | 회사·학교·공공 와이파이가 UDP나 VPN을 막으면 연결 안 됨 |
| 기기가 늘면 키 관리가 힘듦 | 기기마다 모든 상대의 공개키·주소를 적어야 함 |
| 관리 화면·사용자 개념 없음 | 키가 곧 신원. 누가 어떤 기기를 쓰는지 따로 관리해야 함 |

특히 세 번째 한계 때문에, 키 교환과 주소 관리를 자동으로 해 주는 도구들이 나왔습니다. 그게 다음 편 [Tailscale](/networking/remote-access/tailscale-mesh-vpn-guide/)입니다.

---

## ❓ 자주 묻는 질문

### OpenVPN·IPsec과 무엇이 다른가요?

설정과 코드가 훨씬 단순합니다. OpenVPN·IPsec은 인증서·암호 방식 선택 같은 설정이 많지만, WireGuard는 정해진 최신 암호 하나만 쓰고 설정은 키와 주소뿐입니다. 공식 소개는 IPsec보다 빠르고 단순하며, OpenVPN보다 훨씬 성능이 좋은 것을 목표로 한다고 밝힙니다.

### 공유기에 포트를 열면 위험하지 않나요?

WireGuard는 키가 맞지 않는 상대에게 아무 응답도 하지 않아서, 포트를 열어 둬도 스캔에 잘 드러나지 않습니다. 그래도 포트포워드는 **WireGuard가 도는 그 기기의 그 UDP 포트 하나만** 열고, 개인키는 절대 밖으로 내보내지 마세요.

### 53이나 80 같은 포트를 써도 되나요?

다른 서비스와 겹치지만 않으면 어떤 포트든 됩니다. 다만 DNS(53)·웹(80) 같은 잘 알려진 포트는 다른 서비스와 헷갈리기 쉬우니, 보통은 관례인 51820을 씁니다.

### 양쪽 다 공유기(NAT) 뒤에 있으면요?

WireGuard만으로는 직접 연결할 수 없습니다. 한쪽에 포트를 열거나, 중계 서버를 두거나, NAT를 뚫어 주는 Tailscale 같은 도구를 써야 합니다. 포트를 전혀 열 수 없는 경우에는 [frp 같은 역방향 터널](/networking/remote-access/frp-reverse-tunnel-home-server/)도 선택지입니다.

### `PersistentKeepalive`는 꼭 필요한가요?

대부분은 필요 없습니다(기본은 꺼짐). **NAT 뒤에 있는 기기가 먼저 연결을 걸고, 반대쪽에서도 그 기기로 먼저 보낼 일이 있을 때**만 켜면 됩니다. 공식 문서는 25초를 무난한 값으로 듭니다.

---

## 📚 참고

- [WireGuard 공식 사이트](https://www.wireguard.com/)
- [WireGuard — Quick Start](https://www.wireguard.com/quickstart/)
- [WireGuard — Protocol & Cryptography](https://www.wireguard.com/protocol/)
- [WireGuard 백서(PDF)](https://www.wireguard.com/papers/wireguard.pdf)
- [WireGuard — Installation](https://www.wireguard.com/install/)
- [wg(8) man page](https://man7.org/linux/man-pages/man8/wg.8.html)
- [wg-quick(8) man page](https://man7.org/linux/man-pages/man8/wg-quick.8.html)
