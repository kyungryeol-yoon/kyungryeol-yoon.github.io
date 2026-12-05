---
title: "automountServiceAccountToken: false — 안 쓰는 ServiceAccount 토큰을 pod에서 빼는 이유"
date: 2026-11-10
tags: [kubernetes, serviceaccount, automountserviceaccounttoken, rbac, kubernetes-security, cis-benchmark, home-server]
description: "쿠버네티스는 모든 pod에 ServiceAccount 토큰을 자동으로 넣습니다. 토큰이 무엇인지, 왜 기본으로 들어가는지, RBAC가 있는데도 automountServiceAccountToken: false로 빼야 하는 이유와 집 서버에 실제로 적용·확인한 결과를 정리합니다."
---

쿠버네티스는 **모든 pod에 ServiceAccount 토큰을 자동으로 넣습니다.** k8s API를 부르지 않는 앱에는 쓸모없는 파일이고, 앱이 뚫리면 공격자 손에 넘어가는 파일이 됩니다. `automountServiceAccountToken: false` 한 줄이면 이 토큰을 뺄 수 있습니다. 이 설정은 RBAC(토큰으로 무엇을 할 수 있나)와는 별개로 "pod가 토큰을 들고 있나"를 막는 한 겹 더의 방어이고, CIS 벤치마크 5.1.6 항목이기도 합니다.

이 글은 "토큰이 뭐지? → 왜 기본으로 들어 있지? → 언제 위험하지? → RBAC가 있는데 왜 또? → 누구는 남기고 누구는 빼나 → 적용·확인" 순서로, 실제로 헷갈렸던 순서 그대로 따라갑니다.

> 이 글에서 쓰는 말: **계정** = ServiceAccount, **권한** = RBAC, **토큰** = pod가 "나 이 계정이야"라고 증명하는 파일

---

## 🍪 ServiceAccount 토큰이란? — 프로그램용 로그인 쿠키

ServiceAccount 토큰은 **pod 안의 프로그램이 쿠버네티스 API 서버에 "나는 이 계정이다"라고 증명할 때 쓰는 글자 묶음**입니다. 브라우저의 로그인 쿠키와 같은 원리입니다.

- 쿠버네티스 본체(API 서버)도 HTTPS 웹 서버입니다. "pod 목록 줘"도 웹 요청 하나입니다.
- 사람은 로그인해서 쿠키를 받지만, pod 안 프로그램은 비밀번호를 칠 수 없습니다. 그래서 쿠버네티스가 토큰을 **파일로 미리 넣어 줍니다.**
- 프로그램은 요청할 때마다 그 내용을 붙여 보냅니다.

```http
GET /api/v1/pods
Authorization: Bearer <토큰 내용>
```

API 서버는 두 단계로 판단합니다.

1. 토큰을 보고 **"어느 네임스페이스의 어느 계정인지"** 확인(인증)
2. RBAC를 보고 **"그 계정이 이걸 해도 되는지"** 확인(인가)

| 용어 | 뜻 |
|---|---|
| ServiceAccount(계정) | 누구인지 |
| RBAC(권한) | 그 계정이 무엇을 할 수 있는지 |
| 토큰 | pod가 "나 이 계정이야"라고 증명하는 파일 |

| | 사람 → 웹앱 | 프로그램 → 쿠버네티스 |
|---|---|---|
| 증명 수단 | 쿠키 | 토큰 |
| 받는 방법 | 로그인해서 받음 | 쿠버네티스가 파일로 넣어 줌 |
| 새면? | 남이 내 계정으로 웹앱 사용 | 남이 그 계정으로 쿠버네티스에 요청 |

인증·인가의 큰 그림은 [쿠버네티스 인증과 인가](/kubernetes/security/kubernetes-security-authentication-authorization/)에 정리해 두었습니다.

---

## 📦 왜 기본으로 들어 있나? — 어느 클러스터든

### 어떤 계정의 토큰이 들어가나?

- 네임스페이스마다 **`default` ServiceAccount가 자동으로 생깁니다.**
- pod가 `serviceAccountName`을 정하지 않으면 `default` 계정이 붙고, 그 토큰이 자동으로 들어갑니다.
- 직접 설치한 클러스터든 EKS·GKE·AKS 같은 관리형이든 똑같습니다.

### 어디에 들어가나?

`/var/run/secrets/kubernetes.io/serviceaccount/` 폴더에 파일 3개가 들어갑니다.

| 파일 | 내용 |
|---|---|
| `token` | 계정 토큰 |
| `ca.crt` | API 서버 인증서를 확인할 CA |
| `namespace` | pod가 속한 네임스페이스 이름 |

### 왜 기본값이 "켬"인가?

관리 화면·오퍼레이터·컨트롤러처럼 **k8s API를 부르는 앱이 설정 없이 바로 동작하도록** 편의를 택했기 때문입니다. 대신 API를 부르지 않는 대부분의 앱도 토큰을 같이 받게 됐습니다.

### 예전 토큰과 지금 토큰

| | 예전(v1.21까지 기본) | 지금 |
|---|---|---|
| 어디서 오나 | Secret에 저장된 토큰 | TokenRequest API로 그때그때 발급 |
| 수명 | **만료 없음** — 한 번 새면 계속 사용 가능 | **짧음**(약 1시간), kubelet이 만료 전에 자동 교체 |
| pod 안 볼륨 | Secret 볼륨 | projected 볼륨 `kube-api-access-*` |

- 짧은 수명 토큰(projected volume)은 **v1.22에 정식(stable)**이 됐습니다.
- **v1.24부터** 계정마다 Secret 토큰을 자동으로 만들지 않습니다.
- kubelet은 토큰이 수명의 80%를 넘기거나 24시간이 지나면 새 토큰으로 바꿉니다(공식 문서).

예전보다 덜 위험해졌지만, **"안 쓰면 안 넣는다"는 원칙은 그대로**입니다. 1시간짜리라도 공격자가 pod 안에 있는 동안에는 계속 새 토큰을 읽을 수 있기 때문입니다.

---

## 🚨 언제 위험한가? — 장면별

출발점은 하나입니다. 앱에 약점(예: 업로드 파일 처리 구멍)이 있어서 **공격자가 pod 안에서 명령을 실행할 수 있게 된 상황**입니다. 이때 토큰 파일은 `cat` 한 번이면 읽힙니다.

| 장면 | 상황 | 결과 |
|---|---|---|
| 1 | `default` 계정에 권한이 없음 | 토큰을 들고 API 서버에 가도 "나는 누구지" 정도. 피해 작음(클러스터 설정에 따라 버전·API 목록 정찰은 가능) |
| 2 | 누군가 `default`에 권한을 줌 | 그 네임스페이스 **모든 pod의 토큰이 한꺼번에 강해짐** → Secret(DB 비밀번호·API 키) 읽기, 채굴용 pod 생성, 다른 pod 삭제·변조 |
| 3 | 토큰을 뺌 | 장면 2 같은 실수가 있어도 그 pod에는 토큰이 없어 API로 넘어갈 길이 없음 → **피해가 그 앱 안에서 멈춤** |
| 4 | 토큰이 꼭 필요한 앱 | 전용 계정 + 필요한 것만 "보기" 권한. 뚫려도 목록만 볼 수 있음 |

장면 2는 흔한 실수입니다.

- 계정을 따로 만들기 귀찮아서 `default`에 관리자 권한을 줌
- Helm 차트가 `system:serviceaccounts` 그룹(모든 계정) 전체에 권한을 줌

이 보안 원칙들의 이름은 이렇습니다.

| 원칙 | 이 글에서의 뜻 |
|---|---|
| 최소 권한 | 필요한 앱에만, 필요한 만큼만 토큰과 권한을 줌 |
| 피해 범위(blast radius) 줄이기 | 한 앱이 뚫려도 클러스터 전체로 번지지 않게 |
| 여러 겹 방어(defense in depth) | RBAC가 틀려도 토큰 빼기가, 토큰이 있어도 RBAC가 막음 |

> **"못 들어오게"가 아니라 "들어와도 거기서 더 못 가게"** 하는 설정입니다.

---

## 🛡️ RBAC로 막으면 되지 않나?

맞습니다. **RBAC가 1차 방어**입니다. RBAC는 기본이 "전부 거부"라서, 공식 문서대로 `kube-system` 밖의 ServiceAccount는 API 탐색 역할 말고는 권한이 없습니다. RBAC 기본은 [쿠버네티스 RBAC](/kubernetes/security/kubernetes-rbac/)에 정리해 두었습니다.

그래도 둘 다 하는 이유는 세 가지입니다.

1. **RBAC는 사람이 고치다 틀립니다.** 위 장면 2가 그 경우입니다.
2. **권한이 0이어도 토큰은 신분증입니다.** k8s 밖 도구(예: Vault의 kubernetes 인증)가 "이 네임스페이스의 이 계정이면 통과" 규칙을 두면, RBAC와 상관없이 다른 문이 열립니다.
3. **권한 0 토큰으로도 정찰이 됩니다.** 기본 역할(`system:discovery`·`system:public-info-viewer`)로 버전·API 목록 정도는 볼 수 있습니다.

| 설정 | 막는 것 |
|---|---|
| RBAC | 토큰으로 **무엇을 할 수 있나** |
| `automountServiceAccountToken: false` | pod가 **토큰을 들고 있나** |

CIS 쿠버네티스 벤치마크도 둘을 따로 봅니다. 5.1 "RBAC and Service Accounts" 아래에 RBAC 항목들이 있고, 토큰은 **5.1.6 "Ensure that Service Account Tokens are only mounted where necessary"**로 따로 있습니다(번호는 벤치마크 버전에 따라 다를 수 있습니다).

규모가 커지면 이렇게 관리합니다.

- [kube-bench](/kubernetes/security/kube-bench/)로 CIS 항목을 점검
- [Kyverno·Gatekeeper](/kubernetes/security/kubernetes-opa-gatekeeper-vs-kyverno/)로 "이 줄이 없으면 거절하거나 자동으로 추가"

**끄는 방법 자체는 원래부터 yaml 한 줄뿐**이고, 도구들은 빠뜨리지 않게 감시하는 역할입니다.

---

## 🏠 집 서버 적용 — 누구는 남기고 누구는 빼나

기준은 한 줄입니다. **k8s API를 부르는 앱만 토큰을 남깁니다.**

### 남긴 앱 (전용 ServiceAccount + 필요한 권한만)

| 앱 | 권한 |
|---|---|
| 서버 상태 대시보드(직접 만든 앱) | pod·노드, 네임스페이스·서비스·NetworkPolicy·RBAC 설정, CronJob·Job, 특정 ConfigMap 2개 — **전부 get/list, Secret 없음** |
| Headlamp(k8s 웹 관리 화면) | 차트가 만드는 자체 ClusterRole |

### 뺀 앱 (k8s API를 안 부름)

- 리버스 프록시(Caddy)
- 통합 로그인(Authelia)과 세션 저장소(Valkey)
- 집 안 DNS(CoreDNS)
- DuckDNS 갱신 CronJob, 백업 CronJob
- n8n, 가족용 웹앱들(사진 앨범·드라이브·가계부 등), 공개 사이트, AI API 게이트웨이

### yaml — 어디에 넣나?

pod spec의 `containers:` 바로 위에 넣습니다.

```yaml
apiVersion: apps/v1
kind: Deployment
spec:
  template:
    spec:
      automountServiceAccountToken: false   # k8s API를 안 부름 — 토큰을 넣지 않음
      containers:
        - name: app
          image: example/app:1.0
```

| 위치 | 경로 |
|---|---|
| Deployment·StatefulSet | `spec.template.spec` |
| CronJob | `spec.jobTemplate.spec.template.spec` |
| ServiceAccount | 최상위 `automountServiceAccountToken: false` — **그 계정을 쓰는 모든 pod**에 적용 |

- **둘 다 정하면 pod 쪽이 이깁니다**(공식 문서).
- 이번에는 앱마다 "이 앱은 API를 안 부른다"는 의도를 남기려고 pod 쪽에 넣었습니다.
- 이미 떠 있는 pod는 그대로입니다. 설정을 바꿔 apply하면 Deployment가 새 pod로 교체하면서 적용됩니다.

---

## 🔍 확인하기 (k8s v1.36, OrbStack에서 실제 결과)

### 토큰을 뺀 pod — 폴더 자체가 없음

```bash
kubectl -n <ns> exec <pod> -- ls /var/run/secrets/kubernetes.io/serviceaccount/
# ls: cannot access '/var/run/secrets/kubernetes.io/serviceaccount/': No such file or directory
```

### 토큰을 남긴 pod — 파일 3개와 짧은 수명

```bash
kubectl -n <ns> exec <pod> -- ls /var/run/secrets/kubernetes.io/serviceaccount/
# ca.crt  namespace  token

kubectl -n <ns> get pod <pod> -o jsonpath='{range .spec.volumes[?(@.projected)]}{.name}{" "}{.projected.sources[0].serviceAccountToken.expirationSeconds}{"\n"}{end}'
# kube-api-access-xxxxx 3607
```

- projected 볼륨 `kube-api-access-*`의 `expirationSeconds`가 3607초(약 1시간)로 잡혀 있습니다.

### `default` 계정 권한 — 토큰 값은 보지 않고

```bash
kubectl auth can-i --list --as=system:serviceaccount:<ns>:default
kubectl auth can-i list pods -n <ns> --as=system:serviceaccount:<ns>:default    # no
kubectl auth can-i get secrets -n <ns> --as=system:serviceaccount:<ns>:default  # no
```

- 결과는 자기 자신 확인(`selfsubject*`)과 `/healthz`·`/version` 같은 기본 경로뿐이었습니다.

### 토큰 없는 pod에서 API 서버로 직접 요청

```bash
kubectl -n <ns> exec <pod> -- curl -sk -o /dev/null -w '%{http_code}\n' https://kubernetes.default.svc/api/v1/pods
# 401
```

- `/version`·`/api/v1/pods` 둘 다 **401 Unauthorized**였습니다. 네트워크로는 닿지만 "누구세요?"에서 끝납니다.
- OrbStack은 익명 요청을 `/version`까지 거절합니다. 다른 배포판은 `/version` 같은 경로를 익명에게 허용할 수 있습니다(`system:public-info-viewer`).

### 앱 동작 확인

- 사이트 응답(로그인 리다이렉트 302·200), DNS 응답, CronJob 다음 실행 성공까지 확인했습니다.

---

## ⚠️ 겪은 일 — 주의점

### 저장소와 그걸 쓰는 앱이 동시에 재시작됐다

여러 yaml을 한꺼번에 apply했더니 **세션 저장소(Valkey)와 로그인 서버(Authelia)가 동시에 재시작**됐습니다. Authelia가 시작할 때 Valkey에 붙지 못해 한 번 죽었고(재시작 1회), 곧 스스로 복구했습니다. 이 구성은 [Authelia 세션을 Valkey에 저장하기](/networking/home-server/home-server-authelia-session-valkey/)에 있습니다.

- 의존 관계가 있으면 **저장소 먼저 적용하고, 준비된 뒤 그걸 쓰는 앱**을 적용합니다.
- 또는 앱 쪽에 재시도·시작 순서 대비를 둡니다.
- 상태 대시보드에서는 "24시간 안에 재시작 1회 + 지금은 정상"을 빨간 경고로 띄우면 과해서, 노란 "주의"로 바꿨습니다.

### 사실 API를 쓰던 앱이라면

토큰을 뺐는데 그 앱이 k8s API를 쓰고 있었다면 **401·403 오류로 바로 드러납니다.** 적용한 뒤에는 앱마다 동작을 확인하세요.

### 같은 "여러 겹 방어"의 다른 층

| 층 | 설정 |
|---|---|
| 바깥 | 통합 로그인 |
| pod끼리 | NetworkPolicy — [헤더 인증과 NetworkPolicy](/networking/home-server/home-server-header-auth-networkpolicy/) |
| pod 안 | 토큰 빼기(이 글), [securityContext](/kubernetes/security/kubernetes-security-context-guide/) |

---

## 📋 정리

| 질문 | 답 |
|---|---|
| 기본으로 들어가나? | 예, 모든 pod에(`default` 계정) |
| 토큰이 없으면? | k8s API에 아무것도 못 물어봄(401) — 안 부르는 앱에는 문제없음 |
| RBAC만으로 충분한가? | 1차 방어는 RBAC. 토큰 빼기는 RBAC 실수·외부 연동에 대비한 한 겹 더 |
| 어디에 넣나? | pod spec(또는 ServiceAccount). 둘 다면 pod 우선 |
| 꼭 필요한 앱은? | 전용 ServiceAccount + 최소 권한(보기만) |

---

## ❓ 자주 묻는 질문

### 토큰을 끄면 앱이 느려지거나 기능이 줄어드나요?

k8s API를 쓰지 않는 앱은 아무 차이가 없습니다. 토큰은 API 서버에 요청할 때만 쓰이므로, 웹 서버·DB·프록시 같은 일반 앱은 토큰 파일을 읽지 않습니다.

### `default` 계정에 권한을 주지 않았는데도 꺼야 하나요?

필수는 아니지만 CIS 벤치마크가 권장합니다. 나중에 누군가 `default`에 권한을 주거나, 외부 도구가 계정 이름만 보고 통과시키는 경우에 대비하는 설정입니다.

### 네임스페이스 전체를 한 번에 끄려면?

그 네임스페이스의 `default` ServiceAccount에 `automountServiceAccountToken: false`를 넣으면, `default`를 쓰는 pod 전체에 적용됩니다. 다만 새 네임스페이스를 만들 때마다 다시 해야 해서, Kyverno·Gatekeeper 같은 정책 도구로 강제하는 경우가 많습니다.

```bash
kubectl -n <ns> patch serviceaccount default -p '{"automountServiceAccountToken": false}'
```

### 사이드카(서비스 메시 등)가 토큰을 쓰면요?

그 pod는 토큰을 남겨야 합니다. 사이드카나 에이전트가 API 서버를 부르는지는 그 도구의 문서에서 확인하세요.

### 1시간짜리 토큰인데도 위험한가요?

예전의 만료 없는 토큰보다는 훨씬 덜 위험합니다. 하지만 공격자가 pod 안에 있는 동안에는 kubelet이 교체해 주는 새 토큰을 계속 읽을 수 있습니다. 그래서 안 쓰는 앱에는 아예 넣지 않는 편이 낫습니다.

---

## 📚 참고

- [Kubernetes — Configure Service Accounts for Pods](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/)
- [Kubernetes — Managing Service Accounts](https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/)
- [Kubernetes — Service Accounts](https://kubernetes.io/docs/concepts/security/service-accounts/)
- [Kubernetes — Using RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [KEP-1205 — Bound Service Account Tokens](https://www.kubernetes.dev/resources/keps/1205/)
- [Aqua AVD — CIS Kubernetes Benchmark 5.1.6](https://avd.aquasec.com/compliance/kubernetes/cis-kubernetes-benchmarks-v1.23-1.23/5.1.6/)
- [Tenable — CIS Kubernetes v1.10.0 Level 1 audit item](https://tenable.com/audits/items/CIS_Kubernetes_v1.10.0_Level_1_Master.audit:1b520ba8029cfaf218a2190d129441e2)
- [Datadog — Service account token automount not disabled](https://docs.datadoghq.com/security/code_security/iac_security/iac_rules/kubernetes-service-account-token-automount-not-disabled/)
