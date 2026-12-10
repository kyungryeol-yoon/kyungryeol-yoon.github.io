---
title: "같은 디스크인데 남은 용량이 왜 다를까? — GB(1000)와 GiB(1024), Finder·df·내 앱이 다르게 보여 준 이유"
date: 2026-12-03
tags: [gb, gib, binary-prefix, disk-space, macos, df, apfs, kubernetes, home-server]
description: "같은 500GB SSD가 한 화면에선 남은 공간 354.5 GB, 다른 화면에선 330 GB로 보였다. 원인은 1000으로 나눈 GB와 1024로 나눈 GiB를 둘 다 GB라고 적은 것이었다. 바이트 값으로 직접 확인한 과정과 화면에 숫자를 보여 줄 때 정한 규칙을 정리한다."
---

같은 500GB SSD가 한 화면에선 남은 공간 **354.5 GB**, 다른 화면에선 **330 GB**로 보였다. 디스크가 이상한 게 아니라 **나누는 수가 달랐다.** 1000으로 나누면 GB, 1024로 나누면 GiB인데, 두 화면이 둘 다 "GB"라고 적고 있었다. 이 글에서는 실제로 겪은 일에서 시작해 원인을 숫자로 확인하고, 화면에 용량을 보여 줄 때 정한 규칙을 정리한다.

> 이 글의 단위: **GB = 1000³ 바이트(십진)**, **GiB = 1024³ 바이트(이진)**. TB·TiB, MB·MiB도 같은 방식이다.

---

## 🤔 겪은 일 — 내 화면 두 개가 다른 숫자를 보여 줬다

홈서버에 직접 만든 화면이 두 개 있다.

- **서버 관리 화면** — 디스크·메모리 카드
- **파일 드라이브 앱** — 남은 공간 표시

같은 외장 SSD를 보는데 남은 용량이 달랐다. 처음엔 "한쪽이 계산을 잘못하나? 캐시인가?"를 의심했다. 원인은 단순했다.

| 화면 | 계산 | 표기 |
|---|---|---|
| 서버 관리 화면 | `바이트 ÷ 1024³` | "GB" |
| 파일 드라이브 앱 | `바이트 ÷ 1000³`(Finder처럼) | "GB" |

**바이트 수는 똑같았다.**

---

## 🔢 숫자로 확인하기 (2026-12-03, 외장 SSD 500GB · APFS)

같은 디스크를 네 곳에서 읽었다.

| 어디서 | 전체 | 남은 공간 |
|---|---|---|
| `diskutil info`(맥) | 499.9 GB (499,898,105,856 B) | 354.5 GB (354,492,809,216 B) |
| 서버 관리 화면 pod — `os.statvfs` | 499,898,105,856 B | 354,492,809,216 B |
| 드라이브 앱 pod — `shutil.disk_usage` | 499,898,105,856 B | 354,492,809,216 B |
| `df -h`(맥) | **466Gi** | **330Gi** |

바이트는 모두 같고, 차이는 나누는 수뿐이다.

```text
354,492,809,216 ÷ 1000³ = 354.5 GB
354,492,809,216 ÷ 1024³ = 330.1 GiB   → 약 6.9% 작게 보임
```

### 단위가 커질수록 차이도 커진다

| 단위 | 1000 단위 대비 1024 단위 숫자가 작아지는 비율 |
|---|---|
| KB ↔ KiB | 2.3% |
| MB ↔ MiB | 4.6% |
| GB ↔ GiB | 6.9% |
| TB ↔ TiB | 9.1% |

"4TB를 샀는데 3.6TB?"의 정체도 이것이다.

```text
4TB HDD = 4,000,577,273,856 B
        = 4.0 TB   (÷ 1000⁴)
        = 3.64 TiB (÷ 1024⁴)  → df -h에는 3.6Ti
```

### Finder의 "사용 가능"은 또 다를 수 있다 — purgeable

Finder의 숫자가 `diskutil`과 다르다면 원인이 하나 더 있을 수 있다. 애플 시스템 정보 도움말은 "**사용 가능한 공간 = 빈 공간 + 지울 수 있는(purgeable) 디스크 캐시**"라고 설명한다. APFS는 필요하면 지울 수 있는 캐시를 "사용 가능"에 더해 보여 주므로, Finder 숫자가 실제 빈 공간보다 클 수 있다.

| 차이의 원인 | 내용 |
|---|---|
| 단위 | 1000으로 나눴나, 1024로 나눴나 |
| purgeable | 지울 수 있는 캐시를 "사용 가능"에 더했나 |

두 가지가 겹치면 숫자가 더 벌어진다. 단위 차이를 확인할 때는 바이트 값을 직접 비교하는 게 가장 확실하다.

---

## 📏 누가 어떤 단위를 쓰나?

| 1000 단위(GB·TB) | 1024 단위(GiB·TiB, `Gi`) |
|---|---|
| 디스크 제조사의 라벨 | `df -h`·`du -h`(맥·리눅스, 표기 `Gi`) |
| 맥 Finder·디스크 유틸리티(OS X Snow Leopard 10.6부터) | 쿠버네티스 메모리 `Mi`·`Gi`, Headlamp·OrbStack의 메모리 표시 |
| 네트워크 속도(Mbps — 비트 단위, 1000) | 윈도우 탐색기(1024로 나누고 "GB"라고 적음) |
| | RAM 용량(16GB 램 = 실제로 16 GiB) |

- **애플**: 공식 문서는 "1GB = 10억 바이트"라고 밝히고, OS X Leopard(10.5)까지는 이진(1024) 방식으로 보여 줬다고 설명한다.
- **맥 `df`**: `-h`는 1024 기반(man 페이지 표현으로 Kibibyte·Gibibyte), `-H`(`--si`)는 1000 기반이다. Finder와 같은 숫자를 보고 싶으면 `df -H`를 쓰면 된다.
- **표준**: KiB·MiB·GiB 같은 이진 접두어는 IEC가 1998년 12월에 승인했고, IEC 60027-2의 개정판(1999년 1월 발행)으로 처음 채택됐다(NIST).

```bash
df -h /Volumes/External   # 1024 기반 → 330Gi
df -H /Volumes/External   # 1000 기반 → 약 354G (Finder와 같은 쪽)
```

### 쿠버네티스에서 특히 주의

쿠버네티스 메모리는 `G`·`M`(1000 단위)과 `Gi`·`Mi`(1024 단위)를 **둘 다** 받는다.

| 표기 | 바이트 |
|---|---|
| `memory: 1G` | 1,000,000,000 |
| `memory: 1Gi` | 1,073,741,824 |
| `memory: 400m` | **0.4 바이트**(소문자 m은 1/1000) |

거의 항상 `Gi`·`Mi`를 쓰자. 특히 `400m`처럼 소문자 `m`을 쓰면 메가가 아니라 1/1000이 된다.

---

## ✅ 정한 규칙 — 내 화면들

| 대상 | 단위 | 이유 |
|---|---|---|
| **디스크·파일 크기** | **1000**, 표기 `GB` | Finder와 같은 숫자가 나와야 "맞나?" 고민이 없음. 서버 관리 화면을 1024 → 1000으로 바꿈(2026-12-03) |
| **메모리** | **1024** | 쿠버네티스 한도(`512Mi`)·Headlamp·OrbStack과 같은 숫자여야 비교가 됨 |

- 메모리 표기는 지금 "GB"로 두고 있다. 1024로 나눴으니 엄밀하게는 `GiB`가 정직한 표기다.
- 작은 규칙: 10 아래는 소수 한 자리(`3.6 TB`), 숫자와 단위 사이는 줄바꿈되지 않는 공백.

```js
// 디스크·파일 — Finder처럼 1000 단위
function fmtSize(n) {
  if (n < 1000) return `${n} B`;
  const u = ['KB', 'MB', 'GB', 'TB']; let i = -1;
  do { n /= 1000; i++; } while (n >= 1000 && i < u.length - 1);
  return `${n < 10 ? n.toFixed(1) : Math.round(n)} ${u[i]}`;
}

// 메모리 — 1024 단위 (쿠버네티스 Mi·Gi와 같게)
const memGB = (b) => b / 1024 ** 3;
```

- 드라이브 앱의 실제 코드와 같다(빈 값 처리 한 줄만 뺐다).

---

## 🔌 덤 — 빠진 외장 디스크 알아보기

컨테이너 안에서 외장 디스크 경로를 `statvfs`로 읽을 때, 디스크가 빠져 있으면 그 경로는 그냥 빈 폴더라서 **내장 디스크의 용량**이 나온다. 그래서 "전체 용량이 내장 디스크와 같으면 외장 디스크가 연결되지 않은 것"으로 판단한다. 백업 스크립트와 서버 관리 화면 둘 다 이 방법을 쓴다.

---

## ❓ 자주 묻는 질문

### 그럼 디스크 용량이 7% 부풀려진 건가요?

아니다. 라벨의 500GB는 1000 단위로 정확하다. 1024로 나눠 보여 주는 화면에서 숫자가 작아 보일 뿐, 바이트 수는 같다.

### 1000과 1024 중 어느 게 맞나요?

둘 다 맞는다. 다만 **같은 화면, 같은 서비스 안에서는 하나로** 통일해야 하고, 1024로 나눴다면 `GiB`라고 쓰는 게 정직하다. 1024로 나누고 "GB"라고 적는 것이 혼란의 원인이다.

### 포맷하면 용량이 줄어드는 건 왜인가요?

단위와는 별개로, 파일 시스템이 관리용으로 자리를 조금 쓰기 때문이다. 애플 문서도 "실제 포맷된 용량은 더 적다"고 밝힌다.

### 맥에서 Finder와 같은 숫자를 터미널에서 보려면?

`df -H`를 쓰면 1000 기반으로 보여 준다. 그래도 다르다면 Finder의 "사용 가능"에 purgeable(지울 수 있는 캐시)이 더해졌을 가능성이 크다.

---

## 📚 참고

- [Apple — How storage capacity is measured on Apple devices](https://support.apple.com/en-us/102119)
- [Apple 시스템 정보 사용 설명서 — 저장 공간](https://support.apple.com/en-euro/guide/system-information/syspf9b375b9/10.14/mac)
- [NIST — Prefixes for binary multiples](https://physics.nist.gov/cuu/Units/binary.html)
- [Wikipedia — Binary prefix](https://en.wikipedia.org/wiki/Binary_prefix)
- [Kubernetes — Meaning of memory](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/#meaning-of-memory)
- [Python — shutil.disk_usage](https://docs.python.org/3/library/shutil.html#shutil.disk_usage) · [os.statvfs](https://docs.python.org/3/library/os.html#os.statvfs)
- [The Eclectic Light Company — The arithmetic of free space](https://eclecticlight.co/2026/08/21/the-arithmetic-of-free-space/)
