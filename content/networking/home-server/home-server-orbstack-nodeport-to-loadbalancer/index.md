---
title: "[Kubernetes] 🚪 NodePort 30443 대신 LoadBalancer로 443 열기 — OrbStack 집 서버"
date: 2026-11-29T01:00:00Z
tags: [kubernetes, nodeport, loadbalancer, orbstack, service, caddy, port-forwarding, home-server]
description: "NodePort는 30000~32767만 쓸 수 있어 집 안에서 :30443을 입력해야 했습니다. OrbStack에서 Service를 LoadBalancer로 바꿔 맥 미니 443을 직접 열고, 공유기 포트포워드를 끊김 없이 옮긴 4단계 순서와 확인 명령을 함께 정리합니다."
series: "집 서버 네트워크"
---

이 글에서는 집 서버 입구(Caddy)가 **NodePort 30443**에만 열려 있어 집 안에서 `:30443`을 입력해야 하던 문제를, Service를 **`type: LoadBalancer`** 로 바꿔 해결한 과정을 다룹니다. OrbStack은 LoadBalancer 요청을 받으면 **맥의 해당 포트(80·443)를 직접 열어 주므로** 설치할 것이 없습니다. 공유기 포트포워드를 옮기는 동안에도 끊기지 않게 4단계로 바꾸고, 마지막에 NodePort를 닫아 입구를 80·443 하나로 통일했습니다.

> 이 글은 「집 서버 네트워크」 시리즈 2편입니다. 1편 [헤어핀 NAT와 CoreDNS split DNS](/networking/home-server/home-server-hairpin-split-dns/)에서 이어지고, 3편 [Caddy vs Ingress vs Gateway API](/networking/home-server/home-server-caddy-vs-gateway-api/)로 이어집니다.

---

## 🚪 문제 — 집 안에서는 `:30443`을 쳐야 했다

포트는 **서버의 문 번호**입니다. 브라우저는 `https://도메인`만 치면 항상 **정문(443)** 만 두드립니다.

| 누가 | 어떻게 들어왔나 | 결과 |
|---|---|---|
| 바깥 기기 | 공유기(경비실)가 443으로 온 손님을 맥 미니 **30443**으로 안내(포트포워드) | 문제없음 |
| 집 안 기기 (맥 미니로 직행) | 경비실을 거치지 않으니 안내가 없음 → 맥 미니 443은 비어 있음 | 주소에 `:30443` 직접 입력 |

1편에서 집 안 DNS가 도메인을 맥 미니 내부 IP로 답하게 만들었으니, 이제 **맥 미니 443에서 Caddy가 받아야** 같은 주소로 직행할 수 있습니다.

### NodePort를 443으로 바꾸면 안 되나?

**안 됩니다.** NodePort는 기본 **30000~32767 범위만** 쓸 수 있고, 관례가 아니라 API 서버가 범위 밖 값을 거절합니다(범위는 `--service-node-port-range`로 정하며, 관리형·데스크톱 k8s에서는 보통 바꿀 수 없습니다).

```bash
kubectl -n infra patch svc caddy --type=json \
  -p='[{"op":"replace","path":"/spec/ports/1/nodePort","value":443}]'
# The Service "caddy" is invalid: spec.ports[1].nodePort: Invalid value: 443:
#   provided port is not in the valid range. The range of valid ports is 30000-32767
```

---

## ⚖️ LoadBalancer란? — 장비가 아니라 "요청"

`type: LoadBalancer`는 **"이 Service에 바깥 입구를 만들어 달라"는 요청**입니다. k8s 자체는 입구를 만들지 않고, 환경마다 이 요청을 들어주는 쪽이 따로 있습니다.

| 환경 | 요청을 들어주는 것 |
|---|---|
| 클라우드 (EKS·GKE·AKS) | 클라우드 LB(ELB·NLB 등)를 생성 |
| 사내 서버실 (베어메탈) | F5 같은 장비 연동, 또는 MetalLB |
| k3s | 내장 ServiceLB(klipper-lb) — 노드 포트를 직접 엶 |
| **OrbStack** | **맥에 그 포트를 직접 엶** — 설치할 것 없음 |

OrbStack 문서는 LoadBalancer Service가 별도 설정 없이 동작하며, 설정의 「Expose services to local network devices」를 켜면 **랜의 다른 기기**에서도 접근할 수 있다고 안내합니다.

> **Tip**: 여기서는 이름만 로드밸런서입니다. 서버 1대·Caddy 1개라 실제로 트래픽을 나눠 주지는 않고, "맥 미니에 80·443 문을 열어 주는 장치"로 쓰는 것입니다.

### 회사 구조와는 어떻게 대응되나?

| 역할 | 회사 (클라우드) | 집 서버 |
|---|---|---|
| 바깥 입구 | 클라우드 LB | 공유기 포트포워드 |
| 서버에 문 열기 | LoadBalancer → 노드 | OrbStack LoadBalancer (맥 미니 80·443) |
| 도메인별로 앱에 분배 | Ingress / Gateway API | Caddy |
| NodePort (3xxxx) | LB 뒤에 숨어 손님은 안 봄 | 이제 안 씀 |

Service 종류(ClusterIP·NodePort·LoadBalancer) 자체는 [쿠버네티스 네트워킹 이해하기 (2) - Service와 kube-proxy](/kubernetes/concepts/kubernetes-networking-02-service/)와 [(3) - 외부로 서비스 노출하기](/kubernetes/concepts/kubernetes-networking-03-external/)에 정리했습니다.

---

## 🛠️ 바꾼 뒤의 Service yaml

```yaml
apiVersion: v1
kind: Service
metadata: {name: caddy, namespace: infra}
spec:
  type: LoadBalancer                     # 전: NodePort
  allocateLoadBalancerNodePorts: false   # 3xxxx NodePort를 만들지 않음
  selector: {app: caddy}
  ports:
  - {name: http, port: 80, targetPort: 80}
  - {name: https, port: 443, targetPort: 443}
```

| 필드 | 의미 |
|---|---|
| `type: LoadBalancer` | OrbStack이 맥 미니의 `port`(80·443)를 직접 엶 |
| `allocateLoadBalancerNodePorts: false` | LoadBalancer는 기본으로 NodePort도 함께 만드는데, 이를 끔(k8s 1.24부터 GA) |
| `port` / `targetPort` | 맥 미니 443 → Caddy 컨테이너 443 |

![NodePort(전)와 LoadBalancer(후)의 맥 미니 포트 비교](ports-before-after.svg)

> ⚠️ `allocateLoadBalancerNodePorts: false`로 바꿔도 **이미 할당된 nodePort는 저절로 사라지지 않습니다.** yaml에서 `nodePort:` 줄을 지우고 apply해야 닫힙니다(아래 4단계).

---

## 🔄 끊김 없이 바꾼 4단계

핵심은 **어느 단계에서도 들어오는 길이 하나는 살아 있게** 하는 것입니다. 각 단계 apply 전에는 `kubectl diff -f`로 파일과 실제 상태가 같은지 먼저 확인합니다.

```bash
kubectl diff -f caddy-svc.yaml
```

### 1단계: LoadBalancer로 바꾸되 NodePort는 유지

`type: LoadBalancer`로 바꾸고 `nodePort: 30080`·`nodePort: 30443`은 **그대로 둔 채** apply합니다. 맥 미니에 80·443·30080·30443이 모두 열립니다.

```yaml
spec:
  type: LoadBalancer
  selector: {app: caddy}
  ports:
  - {name: http, port: 80, targetPort: 80, nodePort: 30080}
  - {name: https, port: 443, targetPort: 443, nodePort: 30443}
```

```bash
kubectl apply -f caddy-svc.yaml
kubectl -n infra get svc caddy
# TYPE: LoadBalancer   PORT(S): 80:30080/TCP,443:30443/TCP

lsof -nP -iTCP -sTCP:LISTEN | grep -E ':(80|443|30080|30443) '
# OrbStack ... *:443 (LISTEN) 등 네 개

# 집 안 직행 경로 시험 (DNS를 바꾸지 않고 IP를 지정)
curl -sS -o /dev/null -w '%{http_code}\n' \
  --resolve drive.example.duckdns.org:443:192.168.0.12 \
  https://drive.example.duckdns.org/
```

> **Tip**: 1024 아래 포트(80·443)도 OrbStack이 루트 권한 없이 문제없이 열었습니다.

### 2단계: 공유기 포트포워드의 내부 포트 변경

포트포워드 규칙을 **지우지 않고 내부 포트만** 바꿉니다.

| 외부 포트 | 내부 IP | 내부 포트 (전 → 후) |
|---|---|---|
| 443 | 192.168.0.12 | 30443 → **443** |
| 80 | 192.168.0.12 | 30080 → **80** |

1단계에서 두 포트가 모두 열려 있으니, 규칙을 바꾸는 순간에도 바깥 접속이 끊기지 않습니다.

### 3단계: 바깥 길 확인

휴대폰 데이터(LTE)처럼 **집 밖 네트워크**에서 각 도메인을 확인합니다.

```bash
curl -sS -o /dev/null -w '%{http_code}\n' https://drive.example.duckdns.org/   # 302 (로그인으로)
curl -sS -o /dev/null -w '%{http_code}\n' http://drive.example.duckdns.org/    # 308 (HTTPS로)
```

### 4단계: NodePort 닫기

`nodePort:` 줄을 지우고 `allocateLoadBalancerNodePorts: false`를 넣은 최종 yaml(위)을 apply합니다.

```bash
kubectl apply -f caddy-svc.yaml
kubectl -n infra get svc caddy
# PORT(S): 80/TCP,443/TCP   ← 3xxxx가 사라짐

curl -sS --max-time 3 https://192.168.0.12:30443/ -k
# curl: (7) Failed to connect ... Couldn't connect to server
```

| 단계 | 맥 미니에 열린 포트 | 바깥 길 | 집 안 직행 |
|---|---|---|---|
| 시작 | 30080·30443 | ✅ (→30443) | `:30443` 입력 |
| 1단계 | 80·443·30080·30443 | ✅ (→30443) | ✅ |
| 2·3단계 | 80·443·30080·30443 | ✅ (→443) | ✅ |
| 4단계 | 80·443 | ✅ (→443) | ✅ |

---

## 🔐 보안과 단점 — 무엇이 달라지나?

**보안은 그대로입니다.** 같은 Caddy·같은 로그인(Authelia)을 거치고, 인터넷에서 들어오는 길은 여전히 공유기 포트포워드 하나입니다. 오히려 3xxxx 포트가 닫혀 열린 문이 줄었습니다.

> ⚠️ 맥 미니에 **글로벌 IPv6 주소가 없는지** 확인하세요. 글로벌 IPv6가 있으면 공유기 NAT를 거치지 않고 바깥에서 맥 미니 443에 바로 닿을 수 있습니다.
>
> ```bash
> ifconfig en0 | grep inet6
> # fe80::… (링크 로컬)만 보이면 OK
> ```

| 단점 | 영향 |
|---|---|
| 맥 미니 443은 하나의 Service만 쓸 수 있음 | 웹 입구를 Caddy 하나로 모으는 구조라 문제없음 |
| OrbStack 자체 구현에 기댐 | 업데이트로 동작이 바뀔 가능성 — 걱정되면 NodePort를 예비로 남겨 둬도 됨 |

---

## ❓ 자주 묻는 질문

### LoadBalancer를 쓰려면 로드밸런서 장비가 필요하지 않나요?

아니요. `type: LoadBalancer`는 "바깥 입구를 만들어 달라"는 요청일 뿐이고, 환경이 들어줍니다. 클라우드는 LB를 만들고, OrbStack은 맥의 포트를 직접 엽니다.

### NodePort를 443으로 지정하면 안 되나요?

API 서버가 거절합니다. NodePort는 기본 30000~32767 범위만 허용합니다.

### 공유기 포트포워드는 지워야 하나요?

아니요. 바깥 손님을 안내하는 규칙은 그대로 필요하고, 내부 포트만 30443 → 443, 30080 → 80으로 바꾸면 됩니다.

### 바꾸기 전에는 바깥 접속도 NodePort를 탔나요?

네. 전에는 공유기가 443을 맥 미니 30443(NodePort)으로 보냈고, 4단계 후에는 LoadBalancer가 연 443으로 들어옵니다.

### 다른 앱도 LoadBalancer로 열어야 하나요?

아니요. 앱 Pod는 ClusterIP만 두고 Caddy가 도메인별로 나눠 줍니다. 맥 미니에 문을 여는 것은 입구(Caddy 80·443)와 집 안 DNS(53, 1편) 둘뿐입니다.

---

## 📚 참고

- [Kubernetes 문서 — Service (NodePort 범위, LoadBalancer, allocateLoadBalancerNodePorts)](https://kubernetes.io/docs/concepts/services-networking/service/)
- [OrbStack — Kubernetes](https://docs.orbstack.dev/kubernetes/)
- [k3s — Networking Services (ServiceLB)](https://docs.k3s.io/networking/networking-services)
- [MetalLB](https://metallb.io/)
- 관련 글: [쿠버네티스 네트워킹 이해하기 (2) - Service와 kube-proxy](/kubernetes/concepts/kubernetes-networking-02-service/) · [(3) - 외부로 서비스 노출하기](/kubernetes/concepts/kubernetes-networking-03-external/)
- 시리즈: [1편 헤어핀 NAT와 CoreDNS split DNS](/networking/home-server/home-server-hairpin-split-dns/) · [3편 Caddy vs Ingress vs Gateway API](/networking/home-server/home-server-caddy-vs-gateway-api/) · [4편 iCloud 비공개 릴레이와 집 서버](/networking/home-server/icloud-private-relay-home-server/)
