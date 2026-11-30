---
title: "k8s CronJob과 rsync로 외장 SSD를 HDD에 매일 백업하기 — 백업이 백업을 지우지 않게 하는 안전장치"
date: 2026-11-06
tags: [kubernetes, cronjob, rsync, backup, hostpath, sqlite, home-server, orbstack]
description: "쿠버네티스 CronJob과 rsync로 외장 SSD를 HDD에 매일 미러 백업하면서, 디스크가 빠지거나 원본이 비었을 때 백업까지 지워지는 사고를 막는 검문소·_deleted 보관·대조·SQLite 따로 백업과 결과 한 줄 확인 방법까지 집 서버 실사용 기준으로 쉽게 정리합니다."
---

이 글에서는 맥 미니 집 서버에서 **쿠버네티스 CronJob과 rsync로 외장 SSD를 외장 HDD에 매일 백업**하는 구성을 정리합니다. 핵심은 복사 자체가 아니라 **"백업 스크립트가 오히려 백업을 지우는 사고"를 어떻게 막았는지**입니다. 안전장치마다 어떤 사고를 막는지 한 줄씩 붙여 두었습니다.

> 같은 맥 미니 집 서버를 다룬 글: [집 서버 네트워크 시리즈 1편 — 헤어핀 NAT와 CoreDNS split DNS](/networking/home-server/home-server-hairpin-split-dns/)

---

## 🏠 환경과 방침

| 항목 | 구성 |
|---|---|
| 서버 | 맥 미니 + OrbStack Kubernetes |
| 원본 | 외장 SSD 500GB (`/Volumes/SSD`) — 사진(앨범 앱)·파일(드라이브 앱) |
| 백업 | 외장 HDD 4TB (`/Volumes/HDD/backup`) |
| 주기 | 매일 04:00 |
| 첫 백업 | 61.3GB, 23분 |

"상시로 도는 건 모두 쿠버네티스에" 둔다는 방침이라, 맥의 cron이나 launchd 대신 **쿠버네티스 CronJob**으로 돌립니다. 맥 폴더는 hostPath로 컨테이너에 붙입니다.

---

## 💣 rsync 미러가 무서운 이유

rsync `--delete` 미러는 **원본과 똑같이 맞추는 복사기**입니다. 원본에서 지운 파일은 백업에서도 지웁니다. 평소에는 편하지만, **원본이 갑자기 비면 백업도 비워 버립니다.**

- 외장 SSD가 빠지면 `/Volumes/SSD`가 빈 폴더가 되거나 사라집니다 → 미러가 "원본이 비었다"고 보고 백업을 전부 지움
- 앱이 폴더를 잘못 옮기면 → 다음 날 백업에서 그 폴더가 사라짐
- 실수로 사진을 대량 삭제하면 → 다음 날 04:00에 백업에서도 사라짐

그래서 복사기 앞에 **"원본이 이상하면 아무것도 하지 않고 멈추는" 검문소**를 두었습니다.

![매일 04:00 백업 흐름 — 검문소 3개를 통과해야 복사하고, 복사 뒤 다시 대조](backup-flow.svg)

---

## 🛡️ 안전장치 한눈에 보기

| 순서 | 검사 | 막는 사고 |
|---|---|---|
| ① | 디스크가 진짜 붙어 있나 | 외장 디스크가 빠진 채 미러가 돌아 **백업을 전부 지움** |
| ② | 원본 핵심 폴더가 비어 있지 않나 | 앱이 폴더를 잘못 옮기거나 마운트 실패 |
| ③ | 원본 파일 수가 지난 백업의 절반 아래로 줄었나 | 실수로 대량 삭제 → 다음 날 백업도 사라짐 |
| — | 지우거나 덮어쓸 파일은 `_deleted/날짜/`로 옮겨 30일 보관 | 검문소를 통과한 작은 실수(폴더 이름 변경 등) |
| ⑥ | 복사 뒤 다시 대조(차이 0개 + 파일 수 일치) | "성공"이라 했는데 일부가 빠진 백업 |
| 설정 | 원본은 `readOnly`, HDD 폴더는 `hostPath type: Directory` | 스크립트 실수로 원본 손상, HDD가 빠졌을 때 **내장 디스크에 잘못 복사** |

①~③ 중 하나라도 걸리면 **백업은 손대지 않고 실패로 끝납니다.** 정말로 사진을 정리해서 줄어든 거라면, 확인한 뒤 수동으로 한 번 돌리면 됩니다.

### ① 디스크가 붙어 있는지는 어떻게 알까?

컨테이너 안에서 `df`를 보면 맥 폴더들이 모두 같은 디스크로 보여서 구분이 안 됩니다. 그래서 **`stat -f`로 경로마다 "그 경로가 속한 디스크의 전체 크기"** 를 구해, `/Volumes` 자체(= 맥 내장 디스크)와 같으면 "외장 디스크가 안 붙어 있다"고 판단합니다.

```sh
total() { stat -f -c '%b*%S' "$1" 2>/dev/null; }   # 전체 블록 수 * 블록 크기
IN=$(total /volumes)                                # 내장 디스크 크기

[ -d "$SRC" ] && [ "$(total "$SRC")" != "$IN" ] || end 3 "건너뜀: SSD 연결 안 됨"
[ "$(total "$DST")" != "$IN" ] || end 3 "건너뜀: HDD 연결 안 됨"
```

외장 디스크가 빠지면 그 경로는 내장 디스크 위의 빈 폴더가 되므로, 크기가 내장 디스크와 같아집니다.

### ③ 갑자기 줄었는지는 어떻게 알까?

지난 백업의 파일 수(`b`)와 지금 원본의 파일 수(`s`)를 비교해, **절반 아래로 줄었으면 멈춥니다.**

```sh
[ "$b" -gt 0 ] && [ $((s * 2)) -lt "$b" ] && end 5 "중단: $n 원본 파일 수 $b → $s"
```

---

## ⏰ CronJob 매니페스트

```yaml
apiVersion: batch/v1
kind: CronJob
metadata: {name: backup, namespace: infra}
spec:
  schedule: "0 4 * * *"
  timeZone: Asia/Seoul
  concurrencyPolicy: Forbid          # 전날 백업이 아직 돌면 건너뜀(두 개가 같은 HDD에 쓰지 않게)
  startingDeadlineSeconds: 3600      # 맥이 잠깐 꺼져 있었으면 1시간 안에만 늦게 시작
  successfulJobsHistoryLimit: 7
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 0                # 실패하면 재시도 없이 다음 날(같은 사고를 반복하지 않게)
      activeDeadlineSeconds: 21600   # 6시간 넘으면 강제 종료
      template:
        spec:
          restartPolicy: Never
          containers:
          - name: backup
            image: alpine:3.22
            command: ["sh", "/app/backup.sh"]
            env:
            - {name: TZ, value: KST-9}         # tzdata 없이 한국 시간
            - {name: KEEP_DAYS, value: "30"}
            - {name: BWLIMIT, value: "50000"}  # KB/s
            - {name: DRY_RUN, value: "0"}
            volumeMounts:
            - {name: app, mountPath: /app, readOnly: true}
            - {name: volumes, mountPath: /volumes, readOnly: true}   # 원본은 읽기만
            - {name: backup, mountPath: /backup}                     # 쓰기는 HDD의 backup 폴더만
          volumes:
          - {name: app, hostPath: {path: /Users/me/homeserver/backup, type: Directory}}
          - {name: volumes, hostPath: {path: /Volumes, type: Directory}}
          - {name: backup, hostPath: {path: /Volumes/HDD/backup, type: Directory}}
```

| 설정 | 하는 일 |
|---|---|
| `timeZone: Asia/Seoul` | 04:00을 한국 시간으로 |
| `concurrencyPolicy: Forbid` | 이전 실행이 끝나지 않았으면 이번 실행을 건너뜀 |
| `startingDeadlineSeconds: 3600` | 정해진 시각을 놓쳤을 때 1시간 안에만 늦게 시작 |
| `backoffLimit: 0` | 실패하면 재시도하지 않음 — 원인이 남은 채 같은 일을 반복하지 않게 |
| `activeDeadlineSeconds: 21600` | 6시간이 넘으면 강제 종료 |
| 스크립트를 hostPath로 | 이미지를 다시 빌드하지 않고, 스크립트를 고치면 다음 실행부터 반영 |

### 왜 `type: Directory`인가? (DirectoryOrCreate 금지)

hostPath의 `type: Directory`는 **그 폴더가 이미 있어야** pod가 뜹니다. HDD가 빠지면 `/Volumes/HDD/backup`이 없으니 pod가 아예 뜨지 않고, **실패로 드러납니다.**

`DirectoryOrCreate`였다면 없는 폴더를 **맥 내장 디스크에 새로 만들고, 거기에 수십 GB를 복사**해서 내장 디스크가 꽉 찼을 것입니다.

> ⚠️ 원본(`/volumes`)은 `readOnly: true`로 붙입니다. 스크립트에 실수가 있어도 원본은 건드리지 못합니다.

---

## 🔁 rsync — 지울 파일은 바로 버리지 않고 30일 보관

```sh
rsync -rlt --delete --modify-window=1 --bwlimit=50000 \
  --backup --backup-dir=/backup/_deleted/$(date +%F)/Album \
  --exclude=/캐시/ --exclude=.DS_Store \
  /volumes/SSD/Album/ /backup/Album/
```

| 옵션 | 쉬운 말로 |
|---|---|
| `-rlt` (`-a` 아님) | 내용·날짜만 맞춤. 소유자·권한까지 맞추는 `-a`는 리눅스 컨테이너에서 맥 디스크에 쓸 때 권한 오류가 남 |
| `--delete` | 원본에서 지운 것은 백업에서도 지움 — 진짜 미러 |
| `--backup --backup-dir` | **지우거나 덮어쓸 파일을 바로 버리지 않고 `_deleted/날짜/`로 옮김** |
| `--modify-window=1` | 파일 시스템마다 시각 정밀도가 달라 생기는 "가짜 변경"을 무시 |
| `--bwlimit=50000` | 속도를 약 50MB/s로 제한 — 외장 독이 대량 읽기 중에 끊긴 적이 있어서 |
| `--exclude` | 다시 만들 수 있는 캐시·앱 휴지통은 뺌 |

### 왜 30일 보관인가?

앱에서 **폴더 이름만 바꿔도** rsync는 "옛 이름 전부 삭제 + 새 이름 전부 추가"로 봅니다. 그게 실수였다면 한 달 안에 `_deleted/날짜/`에서 꺼내면 됩니다. 정리는 간단합니다. `_deleted/YYYY-MM-DD` 폴더 이름의 날짜가 `KEEP_DAYS`(30일)보다 오래됐으면 지웁니다.

---

## 🗄️ SQLite DB는 따로 백업

앨범 앱의 사용자 DB(`user.db`)는 **앱이 쓰는 중에 파일째 복사하면 깨질 수 있습니다.** 그래서 rsync에서는 빼고, SQLite의 `.backup` 명령으로 일관된 사본을 만든 뒤 무결성을 검사합니다.

```sh
sqlite3 "file:/volumes/SSD/Album/자료/user.db?mode=ro" ".backup '/backup/Album/자료/user.db.tmp'" \
  && mv /backup/Album/자료/user.db.tmp /backup/Album/자료/user.db
sqlite3 /backup/Album/자료/user.db 'pragma integrity_check;'   # ok 가 나와야 성공
```

- 원본은 `mode=ro`(읽기 전용)로 엽니다.
- 임시 파일(`.tmp`)에 먼저 만들고 다 된 뒤에 바꿔치기해서, 중간에 실패해도 어제 사본이 남습니다.

---

## 📋 결과를 한 줄로 보기 — 종료 메시지

로그를 뒤지지 않고 결과를 보려고, 스크립트가 끝날 때 **`/dev/termination-log`에 한 줄을 씁니다.** 쿠버네티스는 이 내용을 pod 상태의 종료 메시지로 남겨 두어서, 관리 화면이나 `kubectl`에서 바로 볼 수 있습니다.

```sh
end() { echo "$2"; printf '%s' "$2" > /dev/termination-log; exit "$1"; }

end 0 "성공 · 복사 1.2GB · Album 12345개 · Drive 678개 · 대조 일치 · _deleted 보관 300MB"
```

```bash
kubectl -n infra get pod -l job-name \
  -o jsonpath='{range .items[*]}{.status.containerStatuses[0].state.terminated.message}{"\n"}{end}'
```

위 숫자는 예시입니다. 실패할 때도 `end 3 "건너뜀: HDD 연결 안 됨"`처럼 이유가 한 줄로 남습니다.

---

## 🧰 운영 — 수동 실행·시험·복구

```bash
# 수동 실행(사진을 일부러 정리해서 ③에 걸렸을 때 등)
kubectl -n infra create job backup-manual-$(date +%m%d%H%M) --from=cronjob/backup

# 시험: 복사 없이 바뀔 양만 보기 — CronJob의 DRY_RUN을 1로 바꾼 뒤 수동 실행
```

- **복구**: HDD를 Finder로 열어 `backup/`(최신) 또는 `_deleted/날짜/`(지운 것)에서 복사하면 됩니다. 특별한 도구가 필요 없는 게 이 방식의 장점입니다.
- **복구 시험은 아직 해 볼 일입니다.** 매번 대조 단계에서 원본과 비교하지만, 실제로 HDD에서 되살려 보는 시험은 따로 해 두는 게 좋습니다.

### 아쉬운 점

- 실행할 때마다 `apk add rsync sqlite`로 패키지를 인터넷에서 받습니다. 인터넷이 끊기면 백업이 실패합니다(대신 실패로 드러납니다). 고치려면 패키지를 넣은 이미지를 미리 만들어 두면 됩니다.
- 같은 집 안의 두 디스크라 **화재·도난에는 약합니다.** 중요한 파일은 3-2-1 규칙(사본 3개, 매체 2종류, 1개는 다른 장소)에 따라 집 밖에도 하나 두는 것을 권합니다.

---

## ❓ 자주 묻는 질문

### 왜 맥 Time Machine을 쓰지 않았나요?

외장 SSD의 특정 폴더만 백업하고, 지운 파일을 30일 보관하는 규칙을 직접 정하고 싶었습니다. 또 상시 작업을 모두 쿠버네티스 한 곳에서 관리하려는 방침도 있었습니다.

### rsync `--delete`는 무섭지 않나요?

무섭습니다. 그래서 원본이 이상하면 멈추는 검문소(①~③)를 앞에 두고, 지우는 파일은 `_deleted`에 30일 보관합니다. 이 둘이 있어서 `--delete`를 쓸 수 있습니다.

### 맥이 잠들어 있으면 CronJob은 어떻게 되나요?

집 서버라 잠자기를 꺼 두었습니다. 그래도 04:00을 놓치면 `startingDeadlineSeconds`(1시간) 안에서만 늦게 실행하고, 그보다 늦으면 그날은 건너뜁니다.

### 쿠버네티스 백업 도구(Velero)를 쓰면 안 되나요?

Velero는 클러스터 리소스와 PV를 백업하는 도구입니다. 여기서 백업할 것은 맥 외장 디스크의 사진·파일 폴더라 rsync가 더 단순합니다. Velero는 [Velero: 클러스터 백업, 복구, 마이그레이션 도구](/kubernetes/storage/kubernetes-velero/)에 정리했습니다.

### `DirectoryOrCreate`를 쓰면 편하지 않나요?

편하지만 위험합니다. 외장 디스크가 빠진 날 내장 디스크에 빈 폴더를 만들고 그곳으로 백업해 버립니다. 백업 대상 폴더는 `type: Directory`로 두어 "없으면 실패"하게 하는 것이 안전합니다.

---

## 📚 참고

- [Kubernetes — CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)
- [Kubernetes — hostPath (type: Directory vs DirectoryOrCreate)](https://kubernetes.io/docs/concepts/storage/volumes/#hostpath)
- [Kubernetes — 종료 메시지로 pod 실패 원인 보기](https://kubernetes.io/docs/tasks/debug/debug-application/determine-reason-pod-failure/)
- [rsync 매뉴얼 (--backup-dir, --modify-window, --bwlimit)](https://download.samba.org/pub/rsync/rsync.1)
- [SQLite CLI — .backup](https://sqlite.org/cli.html)
- [SQLite — pragma integrity_check](https://www.sqlite.org/pragma.html#pragma_integrity_check)
- [Backblaze — The 3-2-1 Backup Strategy](https://www.backblaze.com/blog/the-3-2-1-backup-strategy/)
- 관련 글: [Velero: 클러스터 백업, 복구, 마이그레이션 도구](/kubernetes/storage/kubernetes-velero/)
