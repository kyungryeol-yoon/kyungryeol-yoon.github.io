---
title: "Redis Sentinel vs Cluster로 이해하는 고가용성 — 복제·샤딩·장애 넘김, CNPG·RabbitMQ·Kafka까지"
date: 2026-10-25
tags: [high-availability, redis, valkey, sentinel, redis-cluster, cloudnative-pg, patroni, rabbitmq, kafka, raft]
description: "Redis(Valkey) Sentinel과 Cluster의 차이에서 출발해 데이터 시스템의 고가용성을 복제·샤딩과 장애 넘김 판단 주체라는 두 축으로 정리한다. CNPG·Patroni·RabbitMQ·Kafka·etcd의 위치와 비동기 복제의 함정, 홀수 노드의 이유까지 다룬다."
---

Redis(Valkey)의 **Sentinel**은 같은 데이터를 여러 대에 복제해 두고 주 서버가 죽으면 다른 서버로 바꿔 끼우는 방식이고, **Cluster**는 데이터를 여러 주 서버에 나눠 담으면서 각각 복제까지 하는 방식이다. 같은 원리가 PostgreSQL(CloudNativePG·Patroni)·RabbitMQ·Kafka·etcd에도 그대로 있어서, 「데이터를 복사하나 쪼개나」와 「장애를 누가 판단하나」 두 질문이면 대부분 분류된다. 이 글에서는 Sentinel과 Cluster의 차이를 정리하고, 같은 틀로 다른 도구들을 비교한다.

---

## 🧭 먼저 결론 — 새 도구를 볼 때 묻는 두 가지

고가용성 구조는 도구마다 이름이 다르지만, 아래 두 질문이면 거의 다 분류된다.

1. **데이터를 복사하나, 쪼개나, 둘 다 하나?** — 복제(replication) / 샤딩(sharding)
2. **「주 서버가 죽었다」를 누가 판단하나?** — 바깥의 감시자 / 서버끼리 투표(합의)

| 도구 | 복제 | 샤딩 | 장애 넘김 판단 |
|---|---|---|---|
| Redis·Valkey Sentinel | ✅ | ❌ | 바깥 감시자(sentinel 프로세스) |
| Redis·Valkey Cluster | ✅ | ✅ | 클러스터 노드끼리 |
| PostgreSQL + Patroni | ✅ | ❌ | 바깥 저장소(etcd 등)의 리더 키 |
| CloudNativePG(CNPG) | ✅ | ❌ | 오퍼레이터·인스턴스 매니저 + 쿠버네티스 Lease |
| RabbitMQ quorum queue | ✅ | 큐 단위로 노드에 흩어짐 | 노드끼리 투표(Raft) |
| Kafka | ✅ | ✅(파티션) | 컨트롤러 쿼럼(KRaft) |
| etcd | ✅ | ❌ | 노드끼리 투표(Raft) |

「Sentinel」은 Redis가 붙인 이름일 뿐이고, **복제 + 바깥 감시자** 조합은 데이터베이스 대부분에 있다.

---

## 🔁 Redis(Valkey) Sentinel이란?

### Sentinel은 무엇을 하나?

Sentinel은 **Cluster를 쓰지 않을 때 Valkey에 고가용성을 주는 감시 프로세스**다(Valkey 공식 문서).

```text
          ┌──────────── sentinel ×3 (감시·투표) ────────────┐
          ↓                      ↓                       ↓
   [primary] ──복제──→ [replica-1]          [replica-2]
   (쓰기·읽기)          (읽기, 대기)          (읽기, 대기)
```

- **주 서버**(primary) 1대가 쓰기를 받고, **복제 서버**(replica)들이 같은 데이터를 따라 적는다.
- **sentinel 프로세스** 여러 개(보통 3개)가 주 서버를 지켜보다가, 주 서버가 죽었다고 판단하면 복제 서버 하나를 새 주 서버로 올린다.
- 앱은 주 서버 주소를 직접 적지 않고 **sentinel에게 「지금 주 서버가 누구냐」를 물어서** 붙는다. 그래서 Sentinel을 지원하는 클라이언트 설정이 필요하다.

쿠버네티스에서 `redis-0`·`redis-1`·`redis-2` 같은 StatefulSet으로 띄우는 고가용성 구성이 보통 이 방식이다.

### 「죽었다」 판단과 장애 넘김 실행은 다르다

```text
sentinel monitor mymaster 10.0.0.10 6379 2
```

| 단계 | 필요한 sentinel 수 |
|---|---|
| 「주 서버가 죽었다」고 판단(ODOWN) | 설정의 **quorum**(위 예시는 2) |
| 실제 장애 넘김을 실행할 sentinel을 뽑기 | 전체 sentinel의 **과반수** |

quorum은 장애를 감지하는 데만 쓰이고, 장애 넘김은 과반수의 표를 받은 sentinel만 실행한다. 공식 문서 예시로는 sentinel 5개에 quorum 2이면, 2개가 장애를 감지하고 3개 이상이 연결돼 있을 때 장애 넘김이 승인된다. sentinel을 2개만 두면 하나가 죽는 순간 과반수를 못 채우므로 **3개 이상**을 둔다.

### Sentinel의 한계는?

- 모든 서버가 **같은 데이터 전체**를 가진다 → 데이터가 한 대 메모리보다 커지면 방법이 없다.
- 쓰기는 **주 서버 1대**만 받는다 → 쓰기 양이 많아도 늘릴 수 없다.

이 두 가지를 풀려고 나온 것이 Cluster다.

---

## 🧩 Redis(Valkey) Cluster란?

### Cluster는 데이터를 어떻게 나누나?

Cluster는 키 공간을 **해시 슬롯 16384개**로 나누고, 슬롯을 여러 주 서버에 나눠 맡긴다. 키의 슬롯은 `CRC16(키) mod 16384`로 정해진다.

```text
[primary A] 슬롯 0~5460      ──복제──→ [replica A']
[primary B] 슬롯 5461~10922  ──복제──→ [replica B']
[primary C] 슬롯 10923~16383 ──복제──→ [replica C']
```

- 데이터와 쓰기가 **주 서버 수만큼 나뉜다.**
- 주 서버마다 복제 서버를 붙여 두면, 주 서버가 죽었을 때 그 복제 서버가 이어받는다. 별도 sentinel 없이 클러스터 노드끼리 처리한다.
- 흔히 **주 3 + 복제 3 = 6대**로 시작한다. 공식 규칙의 「최소」가 아니라 공식 튜토리얼의 예시이자 흔한 권장 구성이다.

### 슬롯을 맡은 서버가 없어지면?

주 서버와 그 복제 서버가 함께 죽어 **맡은 노드가 없는 슬롯**이 생기면, 기본 설정(`cluster-require-full-coverage yes`)에서는 클러스터가 쓰기를 멈춘다. `no`로 바꾸면 남은 슬롯은 계속 동작하지만, 빠진 슬롯의 키는 쓸 수 없다. 그래서 주 서버마다 복제 서버를 하나 이상 두는 것이 사실상 필수다.

### Cluster의 대가는?

- 클라이언트가 **Cluster를 지원해야** 한다(키마다 어느 노드로 갈지 알아야 한다).
- 여러 키를 한 번에 다루는 명령은 **같은 슬롯의 키끼리만** 된다 → 해시 태그(`{user:1}:cart`)로 묶어야 한다.
- 데이터베이스 번호: Redis와 Valkey 8 이하는 Cluster에서 **0번만** 쓴다. **Valkey 9.0부터** Cluster에서도 번호 데이터베이스를 쓸 수 있다(`cluster-databases` 설정). 다만 번호 DB는 자원을 격리해 주지 않는다.

### Sentinel과 Cluster, 언제 무엇을?

| | Sentinel | Cluster |
|---|---|---|
| 목적 | 안 끊기게(고가용성) | 크게·많이(확장) + 안 끊기게 |
| 데이터 | 모든 서버가 전체를 가짐 | 슬롯별로 나눔 |
| 흔한 구성 | 주 1 + 복제 1~2 + sentinel 3 | 주 3 + 복제 3 |
| 앱 쪽 | Sentinel 지원 클라이언트 | Cluster 지원 클라이언트, 다중 키 제약 |
| 어울리는 곳 | 세션·캐시처럼 데이터가 작은 곳 | 한 대 메모리를 넘는 데이터, 많은 쓰기 |

> **Tip**: 데이터가 작으면 Cluster는 이득 없이 제약만 늘린다. 「안 끊기는 것」이 목적이면 Sentinel부터 본다.

---

## ⚠️ 고가용성은 「데이터를 안 잃는다」는 뜻이 아니다

Valkey의 복제는 기본이 **비동기**다. 주 서버는 쓰기를 받자마자 클라이언트에 「됐다」고 답하고, 복제 서버에는 나중에 전달한다. 그래서 공식 문서도 **확인 응답까지 받은 쓰기가 장애 넘김 때 사라질 수 있다**고 밝힌다.

```text
1. 앱 → primary: SET key v   → primary: OK (앱은 저장됐다고 믿음)
2. primary가 replica에 전달하기 전에 죽음
3. replica가 새 primary로 승격 → key v는 없음
```

- `WAIT`·`WAITAOF` 명령으로 「복제 서버 몇 대가 받을 때까지」 기다리게 할 수는 있다. 하지만 공식 문서 표현 그대로 **강한 일관성을 만들어 주지는 않는다.** 잃을 가능성을 줄일 뿐이다.
- 그래서 Valkey는 세션·캐시처럼 **잃어도 다시 만들 수 있는 데이터**에 어울린다. 절대 잃으면 안 되는 데이터는 동기 복제나 합의 방식을 쓰는 저장소를 고른다.

고가용성은 「서비스가 계속 응답하는가」, 내구성은 「받은 데이터가 남는가」다. 두 가지를 따로 따져야 한다.

---

## 🐘 PostgreSQL(CloudNativePG·Patroni)은 어느 쪽인가?

### CloudNativePG

CloudNativePG(CNPG)는 **Sentinel과 같은 「복제 + 장애 넘김」 구조**다.

- 주 서버 1대 + 대기 서버(standby) N대가 **스트리밍 복제**로 같은 데이터 전체를 가진다. 데이터를 쪼개지는 않는다.
- 장애 넘김 판단은 sentinel 같은 별도 프로세스가 아니라 **오퍼레이터와 각 pod의 인스턴스 매니저**가 한다.
  - 주 서버가 `failoverDelay`(기본 0초)보다 오래 오류 상태면 장애 넘김에 들어간다.
  - 승격 선출은 **쿠버네티스 Lease** 오브젝트로 뒷받침된다. 한 번에 한 서버만 승격하게 하는 장치다.
  - 동기 복제를 켜면 승격 전에 쿼럼을 확인하는 옵션도 있다.
- 예전 주 서버는 다시 켜지면 자기가 더는 주 서버가 아님을 알고 복제 서버로 돌아온다.

설치는 [CloudNativePG Helm 설치](/database/postgresql/kubernetes-install-cloudnative-pg-using-helm/) 글에 정리했다.

### Patroni와 비교

전통적인 PostgreSQL 고가용성 도구인 **Patroni**도 같은 발상이다.

| | Patroni | CNPG |
|---|---|---|
| 「누가 주 서버인가」 저장 위치 | etcd·Consul 같은 저장소(DCS)의 `/leader` 키 | 쿠버네티스 Lease |
| 주 서버가 되는 법 | 키가 없을 때 원자적으로 만든 노드가 리더(leader race) | Lease를 잡은 인스턴스가 승격 |
| 리더 유지 | 키를 주기적으로 갱신, 못 하면 TTL이 지나 키가 사라짐 | 오퍼레이터가 상태를 감시 |
| 기본 시간 | `ttl` 30초, `loop_wait` 10초 | `failoverDelay` 0초 |

Patroni에서는 키 갱신에 실패한 주 서버가 스스로 내려온다. 이렇게 해서 두 대가 동시에 주 서버가 되는 상황(split-brain)을 막는다.

---

## 🐰 RabbitMQ는 어느 쪽인가?

RabbitMQ의 고가용성 단위는 **큐**다.

- **quorum queue**는 Raft 합의 기반의 복제 큐다. 큐마다 리더 1개 + 팔로워들이 **서로 다른 노드**에 놓이고, 과반수가 받아 적어야 메시지를 확정한다.
- 기본 복제 수(initial group size)는 **3**이다. `x-quorum-initial-group-size`로 바꿀 수 있고, 클러스터 노드 수보다 클 수 없다.
- 리더가 있는 노드가 죽으면 남은 노드들이 투표로 새 리더를 뽑는다. 따로 감시자가 없는 **노드끼리 투표** 방식이라 Sentinel보다는 etcd에 가깝다.
- 큐들의 리더가 여러 노드에 흩어지므로, 넓게 보면 「큐 단위로 나눠 담기」도 일어난다.

> ⚠️ 예전 고가용성 방식인 **classic queue 미러링은 RabbitMQ 4.0에서 없어졌다.** 4.0부터 classic queue는 복제되지 않는다. 복제가 필요하면 quorum queue(또는 stream)를 쓴다. 미러링 정책은 업그레이드 뒤 효과가 없어지므로, 올리기 전에 quorum queue로 옮겨야 한다.

---

## 📨 Kafka는 어느 쪽인가?

Kafka는 **Redis Cluster처럼** 「나눠 담기 + 복제」를 둘 다 한다.

- 토픽을 **파티션**으로 쪼개 여러 브로커에 나눠 둔다(샤딩).
- 파티션마다 리더 1개 + 복제본(follower)이 있고, 리더 브로커가 죽으면 복제본 중 하나가 리더가 된다.
- 누가 리더인지 같은 메타데이터는 **KRaft**(Kafka 자체 Raft 컨트롤러 쿼럼)가 관리한다. **Kafka 4.0부터 ZooKeeper 모드는 없어지고 KRaft만 남았다.**

### 데이터를 안 잃으려면

| 설정 | 기본값 | 데이터를 지키는 값 |
|---|---|---|
| 토픽 복제 수 | 브로커 설정에 따름 | **3** |
| `min.insync.replicas` | 1 | **2** |
| 프로듀서 `acks` | `all`(최근 버전) | `all` |
| `unclean.leader.election.enable` | false | false |

- 복제 3 + `min.insync.replicas=2` + `acks=all`이면, 복제본 2개 이상이 받아야 쓰기가 성공한다. 그만큼 살아 있지 않으면 프로듀서가 오류를 받는다. 조용히 잃는 대신 실패를 알리는 쪽이다.
- `unclean.leader.election.enable`을 켜면 뒤처진 복제본도 리더가 될 수 있어 가용성은 올라가지만 데이터를 잃을 수 있다. 옛 배포판에는 기본값이 다른 경우도 있으니 쓰는 버전의 문서를 확인하자.

쿠버네티스 설치는 [Strimzi Operator](/data-streaming/kafka/kubernetes-install-strimzi-operator-0-45-0/) 글에 있다.

---

## 🗳️ 왜 3대·5대처럼 홀수로 두나?

장애 넘김은 결국 **과반수가 동의했을 때만** 일어난다. 그래야 네트워크가 끊겨 두 무리로 나뉘어도, 한쪽(과반수 쪽)만 주 서버를 가질 수 있다.

| 대수 | 과반수 | 버틸 수 있는 고장 |
|---|---|---|
| 2 | 2 | 0대 — 하나만 죽어도 판단 불가 |
| 3 | 2 | 1대 |
| 4 | 3 | 1대 — 3대와 같음 |
| 5 | 3 | 2대 |

4대는 3대보다 비싸기만 하고 버티는 대수는 같다. 그래서 sentinel·etcd·RabbitMQ 노드·Kafka 컨트롤러는 **3대나 5대**가 기본이다.

---

## 🏠 집 서버(한 대)에서는?

이 블로그의 집 서버는 Authelia 로그인 세션을 [Valkey 한 대 + AOF](/networking/home-server/home-server-authelia-session-valkey/)로 둔다. Authelia는 세션 저장소로 Redis 단독 구성과 Sentinel 구성을 지원하지만(Cluster는 지원하지 않는다), 여기서는 둘 다 쓰지 않는다.

- 세션 데이터는 작다 → 나눠 담을 이유(Cluster)가 없다.
- **서버가 맥 미니 한 대**라, Valkey pod를 3개 띄워도 맥 미니가 꺼지면 다 같이 꺼진다 → 복제(Sentinel)가 막아 주는 장애가 거의 없다.
- 대신 AOF로 디스크에 남겨, Valkey가 재시작해도 로그인이 유지되게 했다. RDB·AOF 개념은 [Redis 영속화와 백업 전략](/database/redis/redis-persistence-rdb-aof-backup/)에 정리했다.

고가용성은 **기계(노드)가 여러 대일 때** 의미가 생긴다. 한 대뿐이라면 「빨리 다시 켜지고 데이터가 남는 것」이 현실적인 목표다.

---

## ❓ 자주 묻는 질문

### Redis Sentinel과 Cluster를 같이 쓰나요?

아니다. Sentinel은 Cluster를 쓰지 않을 때의 방식이다. Cluster는 장애 넘김을 노드끼리 스스로 하므로 sentinel이 필요 없다.

### Sentinel이면 읽기는 복제 서버로 나눌 수 있나요?

그렇다. 복제 서버는 읽기를 받을 수 있다. 다만 복제가 비동기라 방금 쓴 값이 복제 서버에 아직 없을 수 있다. 쓰기는 늘어나지 않는다.

### CNPG에도 Sentinel 같은 게 있나요?

별도 프로세스는 없다. 오퍼레이터와 pod 안의 인스턴스 매니저가 감시하고, 쿠버네티스 Lease로 승격을 한 번에 한 서버로 제한한다. 역할로 보면 Sentinel과 같다.

### RabbitMQ classic queue로 고가용성을 만들 수 있나요?

4.0부터는 안 된다. 미러링이 없어져 classic queue는 복제되지 않는다. quorum queue를 쓴다.

### 노드를 2대만 두면 안 되나요?

과반수 투표 방식에서는 2대가 1대보다 나을 게 없다. 하나가 죽으면 남은 하나가 과반수(2)를 못 채운다. 최소 3대로 둔다.

### 장애 넘김이 되면 데이터는 안전한가요?

꼭 그렇지는 않다. Valkey처럼 비동기 복제를 쓰면 확인 응답을 받은 쓰기도 장애 넘김 때 사라질 수 있다. 데이터를 지키려면 Kafka의 `acks=all` + `min.insync.replicas`, PostgreSQL의 동기 복제처럼 「여러 대가 받았을 때만 성공」으로 만드는 설정이 따로 필요하다.

---

## 📚 참고

- [Valkey — High availability with Valkey Sentinel](https://valkey.io/topics/sentinel)
- [Valkey — Cluster tutorial](https://valkey.io/topics/cluster-tutorial) · [Cluster specification](https://valkey.io/topics/cluster-spec/)
- [Valkey — Replication](https://valkey.io/topics/replication/) · [WAIT](https://valkey.io/commands/wait)
- [Valkey 블로그 — Numbered databases](https://valkey.io/blog/numbered-databases/)
- [CloudNativePG — Automated failover](https://cloudnative-pg.io/docs/1.30/failover) · [Instance manager](https://cloudnative-pg.io/docs/1.30/instance_manager)
- [Patroni 문서](https://patroni.readthedocs.io/) · [Dynamic configuration](https://patroni.readthedocs.io/en/latest/dynamic_configuration.html)
- [RabbitMQ — Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues) · [Migrate Mirrored Classic Queues to Quorum Queues](https://www.rabbitmq.com/docs/migrate-mcq-to-qq) · [RabbitMQ 4.0.1 release notes](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.0.1)
- [Apache Kafka — Upgrade notes (4.0: KRaft only)](https://kafka.apache.org/41/getting-started/upgrade/) · [Topic configs](https://kafka.apache.org/41/configuration/topic-configs/) · [Producer configs](https://kafka.apache.org/41/configuration/producer-configs/)
- [KIP-679 — Producer will enable the strongest delivery guarantee by default](https://cwiki.apache.org/confluence/display/KAFKA/KIP-679%3A+Producer+will+enable+the+strongest+delivery+guarantee+by+default)
- [Authelia — Session Redis](https://www.authelia.com/configuration/session/redis/)
