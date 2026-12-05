---
title: "맥 홈서버에 brew 도구를 깔지 않는 이유 — ffmpeg·exiftool을 쿠버네티스 pod 작업 컨테이너로 옮긴 기록"
date: 2026-12-05
tags: [home-server, kubernetes, orbstack, ffmpeg, exiftool, homebrew, multi-container-pod, docker, macos]
description: "맥 미니 홈서버에 쌓인 brew 도구(ffmpeg·exiftool 등)를 지우고 앱 pod 안의 작업 컨테이너로 옮긴 기록입니다. 왜 문제였는지, pod 하나에 컨테이너 둘로 바꾼 구조, 이미지 만들기, 잃은 것(맥 GPU 하드웨어 인코딩)과 얻은 것까지 실제 적용 경험으로 정리합니다."
---

맥 미니 홈서버에서 사진·영상 처리용으로 깔았던 brew 도구(ffmpeg·exiftool 등)를 모두 지우고, **앱 pod 안의 작업 컨테이너**로 옮겼습니다. 이제 도구 버전이 앱과 함께 파일로 기록되고, 맥을 새로 설치해도 `docker build` 한 번이면 같은 환경이 돌아옵니다. 대신 맥 GPU(영상 하드웨어 인코딩)는 쓸 수 없게 됐습니다. 이 글은 "맥에 도구가 쌓였다 → 왜 문제였나 → 작업 컨테이너로 옮김 → 어떻게 만들었나 → 잃은 것·얻은 것" 순서로 실제로 한 일을 정리합니다.

> 이 글에서 **작업 컨테이너**는 앱 컨테이너와 **같은 pod 안에 나란히 둔 두 번째 컨테이너**를 말합니다. 쿠버네티스 공식 "sidecar containers" 기능(`initContainers`에 `restartPolicy: Always`, v1.33 정식)과는 다릅니다. 여기서는 `containers`에 컨테이너 둘을 나란히 둔 평범한 **멀티 컨테이너 pod**입니다.

---

## 🧱 처음 모습 — 서버는 쿠버네티스인데 일부는 맥에서

가족 사진 앨범 앱의 웹 서버는 쿠버네티스(OrbStack)에서 돌고 있었습니다([OrbStack 홈서버 구성](/networking/home-server/home-server-orbstack-nodeport-to-loadbalancer/)). 하지만 사진 색인·썸네일·영상 변환은 **맥 터미널에서 직접** 돌렸습니다.

| 작업 | 돌리던 방법 |
|---|---|
| 사진 색인 | `uv run indexer/scan.py` |
| 사진 썸네일 | 맥 이미지 엔진(ImageIO)을 쓰는 작은 Swift 프로그램 |
| 영상 변환 | brew ffmpeg + VideoToolbox 하드웨어 인코딩 |

그러다 보니 맥에 ffmpeg · exiftool · imagemagick · go · node@22 · python@3.12 · git-filter-repo 같은 도구가 쌓였습니다.

### 왜 문제였나?

1. **어디서 무엇을 쓰는지 모름** — 지워도 되는지 판단할 수 없었습니다.
2. **버전이 흔들림** — `brew upgrade` 한 번에 ffmpeg가 바뀌어도 기록이 남지 않습니다. 쓰던 brew ffmpeg에는 HDR 색 변환 필터(`zscale`)도 없었습니다.
3. **재현이 안 됨** — 새 맥이나 다른 기기에서 같은 환경을 다시 만들 방법이 문서뿐이었습니다.
4. **원칙과 어긋남** — "상시 실행은 전부 쿠버네티스"로 정해 두었는데, 이 작업들은 사람이 터미널을 열어야만 돌았습니다.

---

## 🧩 바꾼 구조 — pod 하나에 컨테이너 둘

```text
앨범 pod
 ├─ web     (python:3.12-slim)   화면·API. 원본·캐시는 읽기만
 └─ worker  (album-runtime:1)    분류·색인·영상 변환 — ffmpeg·exiftool·Pillow
        ↑ web이 127.0.0.1:8081로 부름 (같은 pod 안에서만 닿음)
```

| 항목 | 정한 방식 |
|---|---|
| 실행 흐름 | 화면 버튼 → web → worker `POST /run {"job": "scan"}` → 하위 프로세스로 `scan.py` 실행, 출력 줄을 모아 화면에 표시 |
| 언제 도나 | 사용자가 버튼을 누를 때만(폴더 감시 없음) |
| 동시 실행 | 한 번에 하나. 이미 돌고 있으면 `409` |
| 디스크 | 같은 pod라 같은 hostPath를 함께 봄 — 별도 Job을 만드는 것보다 간단 |
| 권한 | web은 원본 **읽기만**, worker만 앨범 폴더 쓰기(미분류 → 원본으로 옮기기 때문) |

- 같은 pod의 컨테이너들은 네트워크(IP·포트)를 공유해서 **`localhost`로 서로 부를 수 있고**, 볼륨도 함께 쓸 수 있습니다(공식 문서). 다른 pod에서는 worker 포트에 닿지 않습니다.
- 원본 파일의 내용·이름·메타데이터는 코드에서 건드리지 않습니다.

---

## 🐳 이미지 만들기 — 도구만 넣고 코드는 넣지 않음

같은 서버의 영상 앱이 먼저 쓰던 이미지 위에 쌓았습니다. 그래서 두 앱이 **같은 ffmpeg**를 씁니다.

```dockerfile
# studio-runtime:1 = ubuntu:24.04 + python3 + ffmpeg 6.1 (zscale·tonemap 포함)
FROM studio-runtime:1
RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
      libimage-exiftool-perl python3-pip \
 && pip3 install --no-cache-dir --break-system-packages \
      pillow==11.3.0 pillow-heif==1.1.1 numpy==2.3.3 \
 && apt-get purge -y python3-pip && apt-get autoremove -y \
 && rm -rf /var/lib/apt/lists/*
```

- 파이썬 라이브러리는 **버전을 고정**하고, pip는 설치한 뒤 지웁니다.
- **코드는 이미지에 넣지 않습니다.** hostPath로 `/app`에 붙여서, 코드를 고쳐도 이미지를 다시 만들 필요가 없습니다. 스크립트는 다음 실행부터 반영되고, worker 서버 코드를 고쳤을 때만 재시작합니다.

### 레지스트리 없이 — OrbStack은 맥 docker 이미지를 그대로 씀

OrbStack 문서는 로컬에서 만든 이미지를 **레지스트리에 올리지 않고 바로 pod에서 쓸 수 있다**고 설명합니다. 다만 `:latest` 태그는 쿠버네티스가 항상 새로 받으려 하므로, `:1` 같은 다른 태그를 쓰라고 안내합니다.

```bash
docker build -t studio-runtime:1 <studio 이미지 폴더>
docker build -t album-runtime:1 <album 이미지 폴더>   # studio-runtime 위에 쌓으므로 순서 중요
```

- 매니페스트에는 `imagePullPolicy: Never`를 넣었습니다. 쿠버네티스는 이미지를 받으러 가지 않고 로컬 이미지만 씁니다.
- ⚠️ `Never`는 이미지가 없으면 pod 시작이 실패합니다(`ErrImageNeverPull`). 그래서 **이미지 만드는 순서(studio → album)를 README에** 적어 두었습니다.

| 이미지 | 크기(2026-12-05 `docker images`) |
|---|---|
| studio-runtime:1 | 564MB |
| album-runtime:1 | 740MB |

맥에 흩어져 있던 brew 도구 묶음이 이 두 이미지로 바뀌었습니다.

---

## ⚙️ 쿠버네티스 설정 (발췌)

```yaml
      containers:
        - name: worker
          image: album-runtime:1
          imagePullPolicy: Never
          command: ["python", "-u", "/app/indexer/worker.py"]
          env:
            - { name: FFMPEG_THREADS, value: "4" }
          resources:
            requests: { memory: 64Mi, cpu: 50m }
            limits: { memory: 2Gi, cpu: "4" }    # 4K 영상 변환 때만 ~1GB
```

- 쉴 때는 거의 쓰지 않고, 변환할 때만 한도까지 씁니다.
- **CPU 한도**는 서버 전체가 느려지지 않게 걸었습니다. 같은 서버의 영상 앱은 4코어에서 2코어로 낮춘 적이 있습니다.
- web 컨테이너는 `/healthz`로 준비 상태를 확인합니다. worker는 Service에 포트를 넣지 않아 바깥에 열지 않습니다.

---

## ⚖️ 바꾸면서 달라진 것

| | 맥에서 직접 | 작업 컨테이너 |
|---|---|---|
| 사진 썸네일 | 맥 ImageIO(Swift 작은 프로그램) | Pillow + pillow-heif — 비교해 보니 **화질 같음** |
| HEIC | 맥이 기본 지원 | pillow-heif 필요 |
| 영상 인코딩 | brew ffmpeg + VideoToolbox(**GPU 하드웨어 인코딩**) | 컨테이너 ffmpeg 6.1, **CPU 인코딩** |
| HDR(HLG) 색 변환 | `zscale`이 없어 못 함 | `zscale` 있음 — 비교해 본 뒤 HLG는 그대로 두기로 |
| 실행 | 터미널을 열어서 | 화면 버튼 |
| 도구 버전 기록 | 없음 | Dockerfile에 |

### 잃은 것 — 맥 GPU

OrbStack의 쿠버네티스·도커는 **리눅스 VM 안에서** 돕니다. OrbStack FAQ도 GPU는 아직 지원하지 않는다고 밝히고 있어서, 컨테이너에서는 맥 GPU(Metal·VideoToolbox)를 쓸 수 없습니다. 그래서 영상 변환이 느려졌습니다. 앨범 영상은 많지 않고 한 번 변환하면 캐시로 남아서 받아들였습니다.

### 그래서 예외가 하나 남음 — ollama

LLM을 돌리는 ollama는 GPU가 없으면 쓸 수 없는 속도라서 **맥에서 직접** 돌립니다([맥 미니 M4 ollama 설치](/ai/llm/mac-mini-m4-ollama-install-guide/)). 원칙은 이렇게 정리됐습니다.

> **GPU가 꼭 필요한 것만 맥에서, 나머지는 컨테이너로.**

---

## 🧹 맥에 남긴 것과 지운 것

| 남긴 것 | 이유 |
|---|---|
| ollama | GPU |
| uv | 로그인 계정 추가 스크립트 하나 |
| hugo · node | 블로그 미리보기, 앱 빌드 |
| starship | 터미널 |

- **지운 것(2026-12-05)**: ffmpeg · exiftool · go · imagemagick · node@22 · python@3.12 · git-filter-repo
- 새 도구를 깔아야 할 때 먼저 묻는 질문: **"컨테이너로 할 수 없나?"**

---

## ❓ 자주 묻는 질문

### 왜 Job·CronJob이 아니라 같은 pod의 작업 컨테이너인가요?

버튼을 누르면 바로 돌고, 진행 상황(출력 줄)을 화면에 바로 보여 주기 쉽기 때문입니다. 같은 pod라 디스크 마운트도 그대로 공유합니다. 백업처럼 정해진 시간에 도는 일은 CronJob이 맞습니다.

### 공식 sidecar containers 기능을 쓴 건가요?

아니요. 공식 기능은 `initContainers`에 `restartPolicy: Always`를 둔 컨테이너로, 앱 컨테이너보다 먼저 시작하고 나중에 끝나는 순서를 보장합니다(v1.28에 처음 들어와 v1.29부터 기본 활성, v1.33 정식). 여기서는 시작 순서가 중요하지 않아서 `containers`에 둘을 나란히 두었습니다.

### 도구 버전은 어떻게 올리나요?

Dockerfile의 버전을 고치고 이미지를 다시 만든 뒤 `kubectl rollout restart`로 pod를 새로 띄웁니다. 무엇을 언제 올렸는지 Dockerfile과 저장소 기록에 남습니다.

```bash
docker build -t album-runtime:2 <album 이미지 폴더>
# 매니페스트의 image를 album-runtime:2로 바꾸고 apply
kubectl -n <ns> rollout restart deployment/<앨범 앱>
```

> **Tip**: 태그 번호를 올리면(`:1` → `:2`) 어떤 이미지로 돌고 있는지 헷갈리지 않고, 문제가 생기면 이전 태그로 바로 되돌릴 수 있습니다.

### devcontainer와는 무엇이 다른가요?

devcontainer는 **개발할 때** 쓰는 환경이고, 작업 컨테이너는 **운영 중에** 도는 환경입니다. 둘 다 "맥에 직접 깔지 않는다"는 같은 원칙에서 나왔습니다.

### pillow-heif 버전은 그대로 둬도 되나요?

가족이 찍은 사진처럼 믿을 수 있는 파일만 다룬다면 큰 문제는 아닙니다. 다만 pillow-heif 문서는 libheif의 HEIC 디코딩 취약점(CVE-2026-84383)을 안내하며, 믿을 수 없는 HEIC 파일을 다룬다면 최신 버전으로 올리라고 권합니다. 버전을 고정했다면 가끔 보안 공지를 확인해 올려 주세요.

---

## 📚 참고

- [Kubernetes — Pods: How Pods manage multiple containers](https://kubernetes.io/docs/concepts/workloads/pods/#how-pods-manage-multiple-containers)
- [Kubernetes — Sidecar Containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)
- [Kubernetes — Images: Image pull policy](https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy)
- [OrbStack — Kubernetes](https://docs.orbstack.dev/kubernetes/)
- [OrbStack — FAQ](https://docs.orbstack.dev/faq)
- [Pillow 문서](https://pillow.readthedocs.io/)
- [bigcat88/pillow_heif — GitHub](https://github.com/bigcat88/pillow_heif)
- [FFmpeg Filters — zscale](https://ffmpeg.org/ffmpeg-filters.html#zscale)
- [FFmpeg Wiki — Hardware Acceleration (VideoToolbox)](https://trac.ffmpeg.org/wiki/HWAccelIntro)
