---
title: "Authelia 재시작하면 모두 로그아웃될 때 — Valkey AOF로 세션 유지하기"
date: 2026-10-21
tags: [authelia, valkey, redis, session, aof, home-server, kubernetes, remember-me]
description: "Authelia를 재시작할 때마다 가족 모두 로그아웃되던 문제를 Valkey(Redis 호환) 세션 저장소와 AOF 디스크 기록으로 해결한 과정과, 「날 기억해」가 실제로 무엇을 어디에 저장하는지 Authelia 소스 기준으로 쉽게 정리합니다. 옵션별 설명과 확인 방법도 함께 다룹니다."
series: "집 서버 로그인"
---

이 글에서는 Authelia를 재시작할 때마다 **가족 모두가 로그아웃되던 문제**를, 세션 저장소로 **Valkey**(Redis 호환)를 두고 **AOF**로 디스크에 기록해 해결한 과정을 정리합니다. 이어서 로그인 화면의 「날 기억해」가 실제로 무엇을 어디에 저장하는지도 Authelia 소스 기준으로 풀어 봅니다.

> 이 글은 「집 서버 로그인」 시리즈 2편입니다. 1편 [Caddy forward_auth와 Authelia 통합 로그인](/networking/home-server/home-server-authelia-caddy-sso/)에서 이어지고, 3편 [헤더 인증과 NetworkPolicy](/networking/home-server/home-server-header-auth-networkpolicy/)로 이어집니다. RDB·AOF 개념 자체는 [Redis 영속화와 백업 전략 — RDB & AOF](/database/redis/redis-persistence-rdb-aof-backup/)에 정리해 두었고, 이 글은 실제 적용기입니다.

---

## 😵 증상 — 재시작할 때마다 모두 로그아웃

- Authelia 설정을 바꿔서 재시작할 때마다 **가족 모두 로그아웃**됩니다.
- 특히 거실 **사진 액자 기기**(슬라이드쇼)가 문제였습니다. 화면은 그대로 떠 있는데 다음 사진부터 401이 나서, 사진 자리에 물음표 상자가 뜹니다. 누군가 가서 다시 로그인해야 했습니다.

---

## 🔍 원인 — 출입자 명단을 머릿속에만 두고 있었다

### 세션이란?

세션은 **안내데스크(Authelia)가 들고 있는 출입자 명단**입니다. 로그인하면 브라우저는 번호표(세션 쿠키)를 받고, Authelia는 명단에 "이 번호는 alice, 비밀번호 확인 완료"라고 적어 둡니다. 다음 요청부터는 번호표만 보여 주면 명단에서 찾아 통과시킵니다.

### 왜 재시작하면 사라지나?

Authelia는 세션 저장소(`session.redis`)를 따로 지정하지 않으면 **자기 메모리**에 세션을 둡니다(기본값). 명단을 머릿속에만 둔 셈이라, 교대(pod 재시작)하면 명단이 비어 있습니다.

| | 브라우저 | Authelia |
|---|---|---|
| 재시작 전 | 번호표 있음 | 명단에 그 번호 있음 → 통과 |
| 재시작 후 | 번호표 **그대로** 있음 | 명단이 **비어 있음** → "모르는 번호" → 로그인 화면 |

---

## 🛠️ 해결 — Valkey에 명단을 두고 1초마다 공책에 적기

### Valkey란?

Valkey는 **Redis와 명령·프로토콜이 같은 오픈소스 키-값 저장소**입니다. Redis가 라이선스를 바꾼 뒤 리눅스 재단에서 이어 가는 갈래라, Authelia 설정에서는 그대로 `redis`라고 적으면 됩니다.

다만 Valkey도 기본은 **메모리**입니다. 그대로 두면 Valkey를 재시작할 때 똑같이 명단이 사라집니다. 그래서 **AOF**(append-only file)를 켭니다. 바뀐 내용을 파일 끝에 계속 덧붙여 두고, 다시 뜰 때 그 파일을 읽어 명단을 복구하는 방식입니다. 머릿속 명단을 **1초마다 공책(디스크)에 적어 두는 것**과 같습니다.

![로그인하면 무엇이 어디에 저장되나 — 브라우저·Valkey·SQLite·users.yml](session-storage.svg)

### Valkey Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: authelia-redis, namespace: infra}
spec:
  replicas: 1
  strategy: {type: Recreate}      # 같은 AOF 파일을 두 pod가 동시에 쓰지 않게
  selector: {matchLabels: {app: authelia-redis}}
  template:
    metadata: {labels: {app: authelia-redis}}
    spec:
      containers:
      - name: valkey
        image: valkey/valkey:9.1-alpine
        command: ["sh", "-c", "exec valkey-server --requirepass \"$PASSWORD\" --appendonly yes --appendfsync everysec --save '' --dir /data --maxmemory 64mb --maxmemory-policy noeviction"]
        env:
        - name: PASSWORD
          valueFrom: {secretKeyRef: {name: authelia-redis, key: password}}
        ports:
        - {name: redis, containerPort: 6379}
        resources:
          requests: {memory: 16Mi}
          limits: {memory: 128Mi}
        volumeMounts:
        - {name: data, mountPath: /data}
      volumes:
      - name: data
        hostPath: {path: /Users/me/homeserver/authelia/data/redis, type: Directory}
---
apiVersion: v1
kind: Service
metadata: {name: authelia-redis, namespace: infra}
spec:
  selector: {app: authelia-redis}
  ports:
  - {name: redis, port: 6379, targetPort: 6379}
```

### 옵션은 각각 무엇을 하나?

| 옵션 | 쉬운 말로 |
|---|---|
| `--appendonly yes` | 바뀐 내용을 파일에 계속 적음(AOF 켜기) |
| `--appendfsync everysec` | 1초마다 디스크에 확정 — 최악이면 **마지막 1초치만** 잃음(로그인 한 번 정도) |
| `--save ''` | 스냅샷(RDB)은 끔 — 기본으로 켜져 있지만 AOF 하나로 충분해서 디스크 쓰기를 줄임 |
| `--maxmemory 64mb` | 메모리 상한. 세션 수백 개여도 몇 MB라 넉넉함 |
| `--maxmemory-policy noeviction` | 꽉 차도 **세션을 몰래 지우지 않음**. 지우면 누군가 이유 없이 로그아웃되니, 차라리 쓰기 오류로 드러나게 함 |
| `--requirepass` | 접속 비밀번호. 값은 쿠버네티스 Secret에서 환경변수로 받음 |

> **Tip**: 이 데이터는 외장 디스크가 아니라 **맥 내장 디스크**(hostPath)에 둡니다. 외장 SSD가 잠깐 끊겨도 로그인은 유지됩니다.

### Authelia 쪽 설정

```yaml
session:
  redis:
    host: authelia-redis.infra.svc.cluster.local
    port: 6379
```

비밀번호는 설정 파일에 적지 않고, Secret을 파일로 마운트한 뒤 환경변수로 경로를 알려 줍니다.

```yaml
env:
- name: AUTHELIA_SESSION_REDIS_PASSWORD_FILE
  value: /secrets/redis-password
```

---

## 🧪 확인 — 둘 다 재시작해도 로그인 그대로

```bash
kubectl -n infra rollout restart deploy/authelia deploy/authelia-redis
kubectl -n infra rollout status deploy/authelia
```

| 확인 | 기대 결과 |
|---|---|
| 브라우저 새로고침 | 로그인 화면 없이 그대로 |
| 사진 액자 | 다음 사진이 계속 넘어감(401 없음) |
| AOF 파일 | 호스트 경로에 `appendonlydir/`이 생기고 크기가 늘어남 |

```bash
ls -la /Users/me/homeserver/authelia/data/redis/appendonlydir/
```

---

## 🍪 「날 기억해」는 무엇을 어디에 저장하나?

### 체크하면 Valkey에 저장되는 건가?

**아니요. 체크와 상관없이 로그인하면 세션은 항상 Valkey에 저장됩니다.** 「날 기억해」는 저장 여부가 아니라 **얼마나 오래 유지할지**만 바꿉니다.

| | 체크 안 함 | 체크함 |
|---|---|---|
| 브라우저 쿠키 | 브라우저를 닫으면 사라짐 | 1년 유지 |
| 로그인 유지 | 2시간 안 쓰면 끝, 길어도 12시간 | 1년 |
| Valkey 세션 | 있음 | 있음(더 오래) |

위 시간은 이 집 서버 설정값입니다(`inactivity: 2h`, `expiration: 12h`, `remember_me: 1y`). Authelia 기본값은 각각 5분·1시간·1개월이라, 가족이 너무 자주 다시 로그인하지 않게 늘려 두었습니다.

### 무엇이 어디에 저장되나?

| 어디에 | 무엇이 | 비유 |
|---|---|---|
| 브라우저 쿠키 | **세션 번호(무작위 긴 문자열) 하나**. 아이디·비밀번호 없음 | 번호표 |
| Valkey(세션) | 그 번호의 사용자 이름, 인증 단계(비밀번호·2단계 여부), 로그인 시각, 마지막 사용 시각, 「날 기억해」 여부 | 출입자 명단 |
| `users.yml` | 계정, 표시 이름, 이메일, 그룹, **비밀번호 해시** | 직원 명부 |
| SQLite(`db.sqlite3`) | 로그인 시도 기록(시각·성공/실패·사용자·IP), 2단계 인증 등록 정보 | 출입 기록부 |

- Authelia 소스(`UserSession`)를 보면 세션에는 **표시 이름·이메일·그룹이 들어 있지 않습니다**. 이 값들은 계정 백엔드(`users.yml`)에서 읽어 옵니다. 그래서 `users.yml`에서 그룹을 바꿔도 세션을 지울 필요가 없고, Authelia가 계정 정보를 다시 읽는 주기(`authentication_backend.refresh_interval`)에 따라 반영됩니다.
- 접속 IP는 기본 설정에서는 세션에 넣지 않습니다(쿠키를 IP에 묶는 옵션을 켰을 때만 저장). 브라우저 종류(user agent)는 저장하지 않습니다.
- OrbStack(맥 위 쿠버네티스)을 거치면 모든 접속이 같은 내부 주소에서 온 것처럼 보여서, 로그인 기록의 IP로는 기기를 구분할 수 없습니다.

> **Tip**: 사람이 직접 로그인하기 어려운 **사진 액자 같은 기기만** 「날 기억해」를 켜고, 휴대폰·PC는 체크하지 않아도 2~12시간이면 충분합니다.

---

## ❓ 자주 묻는 질문

### Redis(Valkey)는 메모리에서만 도는 것 아닌가요?

기본은 메모리입니다. 하지만 AOF나 RDB로 디스크에 적어 두면, 재시작할 때 그 파일을 다시 읽어 와서 데이터를 복구합니다. 이 글에서는 AOF만 켰습니다.

### 1초치를 잃으면 어떻게 되나요?

그 1초 사이에 로그인한 사람 한 명이 다시 로그인하면 끝입니다. 세션은 돈이나 문서처럼 잃으면 안 되는 데이터가 아니라서, 1초마다 기록(`everysec`)으로 충분합니다.

### 메모리는 얼마나 필요한가요?

요청 16Mi, 한도 128Mi로 넉넉합니다. 세션 하나가 작아서 가족 규모면 몇 MB도 쓰지 않습니다.

### 왜 Redis 대신 Valkey인가요?

Redis는 라이선스를 바꿨고, Valkey는 그 이전 오픈소스 라이선스(BSD)를 이어 갑니다. 명령이 같아서 Authelia 설정은 `session.redis` 그대로 쓰면 됩니다.

### Deployment를 Recreate로 둔 이유는?

기본 RollingUpdate는 새 pod를 먼저 띄우고 옛 pod를 내립니다. 그 사이 두 Valkey가 같은 AOF 파일을 동시에 쓰면 파일이 꼬일 수 있어서, 옛 pod를 먼저 내리는 Recreate를 씁니다. 재시작하는 몇 초 동안은 로그인 확인이 잠깐 멈추지만 세션은 보존됩니다.

---

## 📚 참고

- [Authelia — Session](https://www.authelia.com/configuration/session/introduction/)
- [Authelia — Session: Redis](https://www.authelia.com/configuration/session/redis/)
- [Authelia 소스 — internal/session](https://github.com/authelia/authelia/tree/master/internal/session)
- [Valkey — Persistence (AOF·RDB, appendfsync)](https://valkey.io/topics/persistence/)
- [Valkey — Key eviction (maxmemory-policy)](https://valkey.io/topics/lru-cache/)
- [Docker Hub — valkey/valkey](https://hub.docker.com/r/valkey/valkey)
- 관련 글: [Redis 영속화와 백업 전략 — RDB & AOF](/database/redis/redis-persistence-rdb-aof-backup/)
