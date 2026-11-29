---
title: "[Networking] 🔁 집 안에서 내 도메인이 느린 이유 — 헤어핀 NAT와 CoreDNS split DNS"
date: 2026-11-29
tags: [hairpin-nat, split-dns, coredns, dns, home-server, iptime, orbstack, kubernetes]
description: "집 안에서 내 도메인으로 접속하면 20MB/s로 느려지는 원인은 공유기 헤어핀 NAT입니다. 집 안 전용 CoreDNS로 split DNS를 구성하고 iptime 공유기 DHCP DNS 한 칸만 바꿔 기기 설정 없이 1Gbps로 직행하는 방법과 겪은 오류까지 정리합니다."
series: "집 서버 네트워크"
---

이 글에서는 집 안에서 내 도메인으로 접속할 때 속도가 약 20MB/s에 막히는 원인인 **헤어핀 NAT**를 설명하고, 집 안 전용 **CoreDNS로 split DNS**를 구성해 해결하는 방법을 다룹니다. 같은 도메인을 바깥에선 공인 IP로, 집 안에선 내부 IP로 답하게 하고 공유기 DHCP의 DNS 한 칸만 바꾸면 **기기마다 설정하지 않아도** 유선 1Gbps(약 110MB/s)로 바로 연결됩니다.

> 이 글은 「집 서버 네트워크」 시리즈 1편입니다. 2편 [NodePort 대신 LoadBalancer로 443 열기](/networking/home-server/home-server-orbstack-nodeport-to-loadbalancer/), 3편 [Caddy vs Gateway API](/networking/home-server/home-server-caddy-vs-gateway-api/), 4편 [iCloud 비공개 릴레이와 집 서버](/networking/home-server/icloud-private-relay-home-server/)로 이어집니다.

---

## 🏠 환경과 증상

헤어핀 NAT 문제는 **집 안 기기가 집 안 서버에 공인 도메인으로 접속할 때** 생깁니다. 이번 환경은 아래와 같습니다.

| 항목 | 구성 |
|---|---|
| 서버 | 맥 미니 + OrbStack Kubernetes, 내부 IP `192.168.0.12` |
| 입구 | Caddy(80·443) — 앱마다 하위 도메인으로 분배, Authelia로 로그인 |
| 도메인 | DuckDNS (`example.duckdns.org`, `admin.duckdns.org`, `public.duckdns.org`와 하위 주소) |
| 공유기 | 단종된 구형 iptime — 펌웨어에 "내부 DNS 등록·DNS 리다이렉트" 기능 없음 |
| 회선 | 유선 1Gbps (맥 미니도 1GbE 기본형) |

증상은 단순했습니다.

- 집 안에서 `drive.example.duckdns.org`로 파일을 받으면 **약 20MB/s**
- 같은 파일을 맥 미니 IP(`192.168.0.12`)로 직접 받으면 **1Gbps 한계(약 110MB/s)**
- 인터넷 속도 측정은 정상으로 빠름

임시 우회책으로 데스크탑 `hosts` 파일에 도메인을 등록했지만, 기기마다 해야 하고(아이폰은 불가) 하위 주소가 늘 때마다 한 줄씩 추가해야 해서 오래 쓸 방법이 아니었습니다.

---

## 🐢 왜 느렸나 — 헤어핀 NAT

### 헤어핀 NAT란?

헤어핀 NAT(NAT loopback)는 **집 안 기기가 공유기의 공인 IP로 보낸 요청을 공유기가 포트포워드 규칙대로 다시 집 안으로 되돌려 보내는 동작**입니다. 머리핀처럼 나갔다가 U턴한다고 해서 붙은 이름입니다.

![헤어핀 NAT(전)과 집 안 DNS(후)의 접속 경로 비교](hairpin-before-after.svg)

1. 기기가 통신사 DNS에 `drive.example.duckdns.org`를 물음 → **공인 IP**를 받음
2. 기기가 공유기의 공인 IP:443으로 요청
3. 공유기가 "내 공인 IP로 온 443은 맥 미니로"라는 포트포워드 규칙에 따라 **집 안으로 되돌림**

### 왜 하필 20MB/s인가?

오래된 공유기는 이 되돌림을 **가속 칩(하드웨어 NAT)이 아니라 CPU로** 처리하기 때문입니다. 일반 인터넷 트래픽(집 안 ↔ 바깥)은 가속 칩을 타서 빠르지만, 헤어핀 경로는 예외 처리라 CPU가 패킷을 하나하나 만지며 약 160Mbps(= 20MB/s)에서 막힙니다. 인터넷 속도 측정이 멀쩡한 것도 이 때문입니다.

> **Tip**: 헤어핀 트래픽은 공유기 안에서 되돌아오므로 **통신사 회선까지 나가지 않습니다**. 데이터 사용량에도 잡히지 않고, 인터넷 요금제를 올려도 빨라지지 않습니다(회선과 무관).

### 1Gbps인데 왜 110MB/s인가?

| 계산 | 값 |
|---|---|
| 1Gbps ÷ 8 (비트 → 바이트) | 125MB/s (이론) |
| TCP/IP·이더넷 헤더 제외 | 실제 약 110~118MB/s |
| 헤어핀 상태 20MB/s | = 160Mbps |

---

## 🧭 해결 — split DNS란?

### split DNS(split-horizon DNS)란?

split DNS는 **같은 도메인 이름에 대해 묻는 위치(집 안/바깥)에 따라 다른 IP를 답하는 DNS 구성**입니다. 바깥에서는 공인 IP를, 집 안에서는 `192.168.0.12`를 받으니 **주소도 같고 인증서도 같은데** 집 안 접속만 공유기를 U턴하지 않고 바로 맥 미니로 갑니다.

DNS를 **번호부**로 비유하면 이해가 쉽습니다.

- 번호부는 전화번호만 알려 줄 뿐, **통화(데이터)를 나르지 않습니다**. 질문·답은 1KB 남짓이고 기기가 잠시 기억(캐시)합니다.
- 집 안 번호부는 **우리 도메인만 직접 답**하고, 나머지 주소는 통신사 DNS에 물어 그대로 전달합니다.
- **번호부를 펼치는 건 전화를 거는 쪽뿐입니다.** 효과는 *접속하는 기기*의 DNS가 바뀐 순간부터 나타나며, 서버 쪽 DNS 설정과는 무관합니다. 가장 헷갈리기 쉬운 지점입니다.

### 공유기 기능 대신 CoreDNS를 쓰는 이유는?

최근 공유기에는 "내부 DNS 등록"이나 "DNS 리다이렉트"가 있지만 구형 iptime에는 없습니다. 그래서 이미 돌고 있는 맥 미니 k8s에 **집 안 전용 CoreDNS를 하나 더** 띄웠습니다.

> ⚠️ k8s에 원래 있는 CoreDNS(`kube-system`)는 클러스터 내부 이름풀이용이라 건드리지 않고, 별도 네임스페이스(`infra`)에 따로 둡니다.

### 53번 포트는 왜 고정인가?

DNS 표준 포트는 53번(RFC 1035)이고, 기기 DNS 설정에는 **IP 칸만 있고 포트 칸이 없습니다**. 그래서 집 안 DNS는 반드시 53번에서 받아야 합니다(예외: DoT 853, DoH 443).

> ⚠️ 53번은 **맥 미니 내부 IP에서만** 엽니다. **공유기 포트포워드에 53을 절대 넣지 마세요.** 인터넷에 열린 재귀 리졸버(open resolver)는 DNS 증폭 DDoS 공격의 반사기로 악용됩니다.

---

## 🗺️ 전체 구조

![집 서버 접속 흐름 — 공유기 포트포워드, OrbStack LoadBalancer, Caddy, 집 안 CoreDNS](flow.svg)

| 경로 | DNS 답 | 실제 길 |
|---|---|---|
| 바깥 기기(LTE·다른 집 Wi-Fi) | 통신사 DNS → 공인 IP | 공유기 포트포워드 80·443 → 맥 미니 → Caddy |
| 집 안 기기(데스크탑·안드로이드·크롬) | 집 안 CoreDNS → `192.168.0.12` | 공유기는 스위치처럼 통과 → 맥 미니 443 직행 |
| 아이폰·아이패드 사파리(비공개 릴레이 켜짐) | 집 DNS를 안 거침 | 애플 릴레이 경유 → 공인 IP로 되돌아옴 (4편) |

입구 포트는 OrbStack LoadBalancer로 맥 미니의 80·443·53을 직접 열어 하나로 통일했습니다(NodePort 없음 — 2편 참고).

---

## 🛠️ CoreDNS split DNS 매니페스트

아래 매니페스트 하나로 ConfigMap(Corefile)·Deployment·Service를 만듭니다.

```yaml
apiVersion: v1
kind: ConfigMap
metadata: {name: home-dns, namespace: infra}
data:
  Corefile: |
    .:1053 {
        errors
        health :8080
        ready :8181
        reload
        template IN A example.duckdns.org admin.duckdns.org public.duckdns.org {
            answer "{{ .Name }} 60 IN A 192.168.0.12"
        }
        template IN AAAA example.duckdns.org admin.duckdns.org public.duckdns.org {
            rcode NOERROR
            authority "{{ .Zone }} 60 IN SOA ns.{{ .Zone }} hostmaster.{{ .Zone }} 1 60 60 60 60"
        }
        # 통신사 DNS 주소로 바꾸기 (아래는 문서용 예시 IP)
        forward . 203.0.113.53 203.0.113.54
        cache 300
    }
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: home-dns, namespace: infra}
spec:
  replicas: 1
  selector: {matchLabels: {app: home-dns}}
  template:
    metadata: {labels: {app: home-dns}}
    spec:
      containers:
      - name: coredns
        image: coredns/coredns:1.14.7
        args: ["-conf", "/etc/coredns/Corefile"]
        ports:
        - {name: dns, containerPort: 1053, protocol: UDP}
        - {name: dns-tcp, containerPort: 1053, protocol: TCP}
        securityContext:
          runAsNonRoot: true
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities: {drop: [ALL], add: [NET_BIND_SERVICE]}
        readinessProbe: {httpGet: {path: /ready, port: 8181}}
        livenessProbe: {httpGet: {path: /health, port: 8080}}
        volumeMounts: [{name: config, mountPath: /etc/coredns, readOnly: true}]
      volumes: [{name: config, configMap: {name: home-dns}}]
---
apiVersion: v1
kind: Service
metadata: {name: home-dns, namespace: infra}
spec:
  type: LoadBalancer                     # OrbStack이 맥 미니 53번(UDP·TCP)을 직접 엶
  allocateLoadBalancerNodePorts: false
  selector: {app: home-dns}
  ports:
  - {name: dns, port: 53, targetPort: 1053, protocol: UDP}
  - {name: dns-tcp, port: 53, targetPort: 1053, protocol: TCP}
```

```bash
kubectl create namespace infra --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f home-dns.yaml
kubectl -n infra rollout status deploy/home-dns
```

### Corefile 각 줄은 무엇을 하나?

| 플러그인 | 역할 |
|---|---|
| `template IN A <존...>` | 지정한 존과 **그 하위 주소 전부**(`drive.example.duckdns.org` 등)에 A `192.168.0.12`를 답함 → 하위 주소를 추가해도 설정 변경 없음 |
| `template IN AAAA ...` | IPv6는 **빈 답(NOERROR + 답 0개, NODATA)**. SOA를 authority에 넣어 기기가 "IPv6 주소는 없다"를 캐시하고 IPv4로 바로 넘어가게 함 |
| `forward . <통신사 DNS>` | 우리 도메인이 아닌 질문은 통신사 DNS로 전달 |
| `cache 300` | 전달한 답을 최대 5분 캐시 |
| `health`·`ready` | liveness·readiness probe용 |
| `reload` | ConfigMap 변경을 재시작 없이 반영 |
| (`log` 없음) | **질문 기록을 남기지 않음** — 가족 기기의 접속 기록이 쌓이지 않게 |

> ⚠️ `forward`는 반드시 **통신사 DNS 주소로 직접** 적습니다. `forward . /etc/resolv.conf`처럼 시스템 DNS로 넘기면, 공유기 DNS를 맥 미니로 바꾼 뒤 맥 미니 자신도 맥 미니에 묻게 되어 질문이 돌고 돕니다(포워딩 루프).

### 겪은 오류: `exec /coredns: operation not permitted`

처음에는 `capabilities: {drop: [ALL]}`만 줬더니 Pod가 `exec /coredns: operation not permitted`로 CrashLoopBackOff에 빠졌습니다.

- 원인: 공식 이미지의 `/coredns` 바이너리에는 `setcap cap_net_bind_service=+ep`(파일 capability)가 붙어 있습니다. 컨테이너에 그 권한이 없으면 커널이 **실행 자체를 거부**합니다.
- 해결: `add: [NET_BIND_SERVICE]` — k8s 공식 CoreDNS 매니페스트와 같은 설정입니다. 컨테이너 안 포트를 1053(비특권 포트)으로 써도 필요합니다.

> **Tip**: OrbStack 문서에는 LoadBalancer의 UDP 지원이 따로 언급되어 있지 않지만, 시험해 보니 UDP 53도 문제없이 열렸습니다.

---

## 🧪 집 안 DNS 동작 확인하기

공유기 설정을 바꾸기 전에, 맥 미니 DNS에 **직접 물어서** 먼저 확인합니다.

```bash
dig @192.168.0.12 drive.example.duckdns.org +short      # → 192.168.0.12
dig @192.168.0.12 AAAA drive.example.duckdns.org        # → status: NOERROR, ANSWER: 0
dig +tcp @192.168.0.12 drive.example.duckdns.org +short # TCP도 응답
dig @192.168.0.12 www.google.com +short                 # 그 밖의 주소는 원래 답
lsof -nP -iUDP:53 -iTCP:53                              # OrbStack이 UDP *:53, TCP *:53을 열었는지
```

윈도우에서는 설정을 바꾸지 않고 서버를 지정해 미리 볼 수 있습니다.

```powershell
nslookup drive.example.duckdns.org 192.168.0.12
```

- `nslookup` 출력 윗부분은 **물어본 서버**, 아랫부분은 **받은 답**입니다. 서버 IP를 빼면 지금 기본 DNS(통신사)에 물어서 위쪽에 통신사 DNS 주소가 보이는데, 이를 "공인 IP가 나왔다"로 착각하기 쉽습니다.
- `nslookup`은 **`hosts` 파일을 보지 않습니다.** `hosts`를 지운 뒤 브라우저와 같은 경로로 확인하려면 아래처럼 합니다.

```powershell
ipconfig /flushdns
ping -n 1 drive.example.duckdns.org
```

---

## 📡 공유기 DHCP의 DNS 한 칸 바꾸기 (iptime)

공유기 DHCP가 기기들에 나눠 주는 DNS를 맥 미니로 바꾸면 **기기마다 설정할 필요가 없습니다**.

1. **고급 설정 → 네트워크 관리 → DHCP 서버 설정**
2. 「수동 지정」 체크
3. 기본 DNS `192.168.0.12`, 보조 DNS는 **통신사 DNS 그대로**
4. 적용

| 포인트 | 설명 |
|---|---|
| 바뀌는 범위 | 기기들에 나눠 주는 DNS만 바뀜 — 공유기 자체 인터넷 연결은 그대로, 끊김 없음 |
| 보조 DNS = 통신사 | 맥 미니가 꺼져도 인터넷은 됨(그동안 우리 사이트만 헤어핀 길로 느려짐) |
| 반영 시점 | 기기는 **DHCP 대여 시간의 절반**(2시간이면 1시간 안)에 저절로 새 DNS를 받음. Wi-Fi 재연결이나 `ipconfig /renew`면 즉시 |

> ⚠️ 「내부 네트워크 설정」의 「내부 기본/보조 DNS」는 **허브/AP 모드용**입니다. 여기를 체크하면 공유기 역할을 멈추니 건드리지 마세요.

> **Tip**: 반영 시점이 기기마다 달라서, 확인할 때는 **새 DNS를 받은 기기와 아직 안 받은 기기를 구분**해서 봐야 합니다.

---

## 📊 결과

| 기기 | 전 | 후 |
|---|---|---|
| 데스크탑(유선) | `hosts` + 포트 입력, 아니면 20MB/s | `hosts` 삭제, 직행(1Gbps, 약 110MB/s) |
| 안드로이드·크롬 | 헤어핀 20MB/s | 직행 — 기기 설정 없음(안드로이드 「비공개 DNS: 자동」 기본값은 DHCP DNS를 따름) |
| 아이폰·아이패드 사파리 | 애플 릴레이 경유 | 그대로 → [4편: iCloud 비공개 릴레이](/networking/home-server/icloud-private-relay-home-server/) |

### 남은 것과 한계는?

- **로그인은 그대로 필요합니다(Authelia).** OrbStack을 지나면 모든 접속의 출발 IP가 같아져 집 안/밖을 IP로 구분할 수 없고, 어차피 사용자 식별도 필요하기 때문입니다. 대신 「로그인 유지」를 1년으로 두었습니다.
- **맥 미니가 단일 장애점이 되지 않게** 보조 DNS(통신사)는 꼭 남겨 둡니다.

---

## ❓ 자주 묻는 질문

### 집 안에서 파일을 주고받으면 통신사 데이터를 쓰나요?

아니요. split DNS 적용 후에는 집 안끼리 직행하고, 적용 전 헤어핀 경로도 공유기 안에서 되돌아오므로 통신사 회선까지 나가지 않습니다.

### 인터넷 요금제를 올리면 집 안 접속이 빨라지나요?

아니요. 헤어핀 NAT의 병목은 공유기 CPU이지 통신사 회선이 아니라서 요금제와 무관합니다.

### 1기가 회선인데 왜 최대 110MB/s인가요?

1Gbps는 비트 단위라 8로 나누면 125MB/s이고, 여기서 TCP/IP·이더넷 헤더를 빼면 실제로 약 110~118MB/s가 나옵니다.

### 맥 미니가 꺼지면 집 인터넷이 끊기나요?

아니요. 공유기 DHCP의 보조 DNS를 통신사 DNS로 두면 기기가 그쪽으로 넘어가 인터넷은 계속 됩니다. 그동안 우리 사이트만 헤어핀 경로로 느려집니다.

### hosts 파일로 충분하지 않나요?

`hosts`는 기기마다, 하위 주소마다 한 줄씩 등록해야 하고 아이폰·안드로이드에서는 쓰기 어렵습니다. split DNS는 공유기 한 곳만 바꾸면 모든 기기와 모든 하위 주소에 적용됩니다.

### 공유기에 53번 포트포워드를 열면 바깥에서도 쓸 수 있지 않나요?

절대 열면 안 됩니다. 인터넷에 열린 DNS 리졸버는 DNS 증폭 공격에 악용되고, 바깥에서는 어차피 통신사 DNS가 공인 IP를 답하므로 필요도 없습니다.

---

## 📚 참고

- [CoreDNS template 플러그인](https://coredns.io/plugins/template/)
- [CoreDNS forward 플러그인](https://coredns.io/plugins/forward/)
- [CoreDNS 공식 이미지 (Docker Hub)](https://hub.docker.com/r/coredns/coredns)
- [k8s 공식 CoreDNS 매니페스트 — securityContext NET_BIND_SERVICE](https://github.com/coredns/deployment/blob/master/kubernetes/coredns.yaml.sed)
- [RFC 1035 — Domain Names: Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
- [CISA — DNS Amplification Attacks](https://www.cisa.gov/news-events/alerts/2013/03/29/dns-amplification-attacks)
- [Wikipedia — NAT hairpinning](https://en.wikipedia.org/wiki/Network_address_translation#NAT_hairpinning)
- [Wikipedia — Split-horizon DNS](https://en.wikipedia.org/wiki/Split-horizon_DNS)
- [OrbStack Kubernetes 문서](https://docs.orbstack.dev/kubernetes/)
- 관련 글: [도메인 서버(DNS) 구축과 관리](/networking/dns-server-setup/) — DNS 레코드·권한/재귀 DNS 기초
