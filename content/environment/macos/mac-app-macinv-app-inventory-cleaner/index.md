---
title: "MacInv — 맥에 뭐가 어디 깔렸는지 보고, 업데이트하고, 잔여물까지 안전하게 지우는 앱"
date: 2026-11-30
tags: [macinv, macos, uninstall, disk-cleanup, homebrew, developer-tools, apple-silicon, menu-bar]
description: "맥 저장 공간이 왜 찼는지 모를 때, 앱·Homebrew·npm·런타임·개발 캐시를 한 화면에서 보고 업데이트하고, 지울 때는 남은 데이터와 고아 캐시까지 휴지통으로 안전하게 정리하는 무료 오픈소스 앱 MacInv와 오탐을 겪고 만든 안전 원칙, 다른 정리 앱 비교를 소개합니다."
---

MacInv는 **맥에 무엇이 어디에 깔려 있는지 한 화면에서 보고, 업데이트하고, 지울 때는 남은 설정·캐시까지 안전하게 정리하는 무료 오픈소스 앱**입니다. 일반 앱뿐 아니라 Homebrew·npm·pipx·cargo 같은 개발 도구와 개발 캐시까지 다루는 **개발자 맥용**입니다. 이 글에서는 어떤 불편에서 시작했는지, 무엇을 할 수 있는지, 그리고 정리 앱에서 가장 중요한 **안전 원칙**을 자세히 정리합니다.

---

## 😩 맥 저장 공간이 왜 찼는지 모르겠다

실제로 겪은 일들입니다.

- 시스템 설정의 저장 공간에서는 「문서」가 **57GB**인데, Finder로 문서 폴더를 보면 **11GB**뿐이었습니다. 나머지는 숨은 곳(AI 모델 파일·개발 캐시)에 있었습니다.
- Electron 기반 메모 앱 하나의 캐시가 **66GB**였습니다.
- 게임 런처를 지웠는데 「백그라운드 앱 활동」에 계속 남아 있었습니다. 본체가 `/Applications`가 아니라 `/Users/Shared`에 있었고, 자동 실행 항목(LaunchAgent)이 그대로 남아 있었습니다.
- brew·npm·pipx·cargo·App Store 업데이트를 **각각 따로** 확인해야 했습니다.

MacInv는 이걸 **한 화면에서 보기 → 업데이트 → 지울 때는 남는 것까지**로 묶었습니다.

<!-- 스크린샷: menubar-card.png — 메뉴 막대 아이콘을 누른 요약 카드(업데이트·정리할 수 있는 공간·설치된 것) -->

---

## ✨ 할 수 있는 것

| 기능 | 하는 일 |
|---|---|
| **인벤토리** | 앱, Homebrew(formula·cask), npm 전역·pipx·cargo·Go 실행 파일, App Store 앱, 백그라운드 항목(LaunchAgent·Daemon과 그 주인 앱), 언어 런타임(node·python·go·rust·java 등). 앱 용량은 **앱 본체 + `~/Library`의 데이터·캐시까지 합쳐서** |
| **업데이트** | brew·npm·App Store 대기 목록. 런타임은 **지원 종료(EOL)** 여부와 "안전한 패치 / 메이저 업그레이드"를 구분 |
| **디스크** | 개발 캐시·AI 모델·빌드 산출물·Electron 앱 캐시가 차지하는 공간, 그리고 **고아 캐시** |
| **정리** | 앱·패키지를 지울 때 설정·캐시까지, 이미 지운 앱이 남긴 데이터도 |

<!-- 스크린샷: inventory.png — 목록 창(왼쪽 분류 + 표) -->

### 고아 캐시란?

고아 캐시는 **도구는 지웠는데 남은 창고**입니다. 예를 들어 어떤 언어나 빌드 도구를 지워도, 그 도구가 내려받아 쌓아 둔 캐시 폴더는 그대로 남아 공간을 차지합니다. MacInv는 이런 폴더를 찾아 "주인이 없다"고 표시합니다.

<!-- 스크린샷: disk.png — 디스크 화면(무엇이 차지하나, 고아 캐시) -->

---

## 🛡️ 안전 원칙 — "내 파일 날리면 어쩌지?"

정리 앱에서 가장 큰 걱정은 **필요한 파일까지 지우는 것**입니다. MacInv의 규칙은 만들면서 실제로 오탐(잘못 판단)을 겪고 하나씩 더한 것입니다.

### 지우기 전에 반드시 보여 준다

- 먼저 **무엇을 지우고 무엇을 남기는지** 확인 화면을 보여 주고, 누른 뒤에만 실행합니다.
- 되돌리기 어려운 것은 한 번 더 묻습니다.
- 바로 지우지 않고 **휴지통으로** 옮깁니다.

<!-- 스크린샷: plan.png — 삭제 전 확인 화면(무엇을 지우고 무엇을 남기는지) -->

### 건드리지 않는 것

| 남기는 것 | 이유 |
|---|---|
| 시스템 경로, 애플 기본 앱 | macOS가 쓰는 것 |
| 여러 앱이 같이 쓰는 벤더 폴더(Google·Microsoft 등) | 한 앱을 지워도 다른 앱이 씀 |
| 로그인 정보가 든 데이터(Cookies·IndexedDB) | 지우면 다시 로그인해야 함 |
| 실행 중인 앱의 캐시 | 쓰는 중에 지우면 앱이 꼬일 수 있음(기본 제외) |
| 다시 받기 비싼 AI 모델 | 수 GB를 다시 받아야 함(기본 제외) |
| MacInv 자신 | 목록에서 지울 수 없음 — `brew uninstall --cask macinv`로 안내 |

### 확신이 낮으면 직접 고르게

- **번들 ID가 일치하는 확실한 것**과 **이름만 비슷한 것**을 나눕니다. 이름만 비슷한 것은 기본으로 선택되지 않고, 사용자가 직접 골라야만 지웁니다.
- 홈·Documents·Library 같은 폴더가 계획에 잘못 들어가더라도, **실행 직전 마지막 관문**에서 한 번 더 막습니다.

### 실제로 겪은 오탐과 생긴 규칙

- **pip 캐시를 "파이썬 없음"으로 잘못 볼 뻔했습니다.** 그래서 "도구가 없다"고 판단하기 전에 실제 실행 파일이 있는지까지 확인하게 바꿨습니다.
- **Android Studio만 쓰는 사람의 `~/.gradle`을 고아로 볼 뻔했습니다.** 명령줄 gradle은 없지만 GUI 앱이 이 캐시를 씁니다. 그래서 "GUI 앱이 쓰는 캐시" 표를 따로 두었습니다.

---

## 🛠️ 설치와 권한

### Homebrew로 설치하기 (권장)

```bash
brew install --cask kyungryeol-yoon/tap/macinv
```

| 하고 싶은 것 | 명령 |
|---|---|
| 업데이트 | `brew upgrade --cask macinv` |
| 삭제 | `brew uninstall --cask macinv` |

직접 받으려면 GitHub Releases에서 내려받습니다. 애플 개발자 서명을 하지 않은 앱이라 처음 실행할 때 경고가 뜨면 **시스템 설정 → 개인정보 보호 및 보안 → 「그래도 열기」** 를 누르세요. Homebrew로 설치하면 이 단계가 없습니다.

- **애플 실리콘 맥**, **macOS 15** 이상
- MIT 라이선스 오픈소스

### 권한은 필요할 때만

MacInv는 **권한 없이도** 목록·업데이트·대부분의 용량 측정이 됩니다. 아래 권한은 필요할 때만 켭니다.

| 권한 | 켜면 되는 것 |
|---|---|
| 전체 디스크 접근 | 다른 앱의 컨테이너까지 정확히 재고 정리 |
| 앱 관리 | 다른 개발자가 만든 앱을 휴지통으로 옮기기 |

- 권한을 켠 뒤에는 MacInv를 다시 시작해야 합니다.
- 서명하지 않은 앱이라, **업데이트하면 권한이 풀릴 수 있습니다.** 그럴 땐 시스템 설정의 목록에서 MacInv를 지웠다가 다시 추가하세요.
- 권한이 없어 덜 잰 곳은 **"일부만 측정"** 으로 표시합니다. 조용히 적은 숫자를 보여 주지 않습니다.

---

## 🆚 다른 앱과 비교

| 앱 | 하는 일 | 가격 | 소스 |
|---|---|---|---|
| **MacInv** | 앱·brew·npm·pipx·cargo·런타임·개발 캐시를 한 화면에서 보기·업데이트·정리 | 무료 | ✅ MIT |
| [AppCleaner](https://freemacsoft.net/appcleaner/) | 앱을 끌어다 놓으면 관련 파일까지 삭제 | 무료(기부) | — |
| [Pearcleaner](https://github.com/alienator88/Pearcleaner) | 앱 삭제·남은 파일 찾기·Homebrew 관리 등 | 무료 | 소스 공개(Apache 2.0 + Commons Clause), 현재 개발 중단(On Hold) |
| [Cork](https://github.com/buresdv/Cork) | Homebrew GUI | 25€(직접 빌드하면 무료) | 소스 공개 |
| [Latest](https://max.codes/latest/) | App Store·Sparkle 앱 업데이트 확인 | 무료 | ✅ 오픈소스 |
| [CleanMyMac](https://macpaw.com/cleanmymac) | 시스템 정크·앱 삭제·업데이트·악성코드 검사 등 종합 | 유료(월 $3.33부터) | ❌ |
| 터미널 `brew cleanup` | Homebrew 옛 버전·캐시 정리 | 무료 | — |

가격·상태는 각 공식 페이지 기준(2026년 11월)입니다.

### MacInv는 언제 맞나?

- **개발자 맥**에서 brew·npm·pipx·cargo·런타임·개발 캐시까지 한 번에 보고 싶을 때, 그리고 **보수적으로** 지우고 싶을 때 → MacInv
- 일반 앱 하나를 깔끔하게 지우기만 하면 될 때 → AppCleaner
- 메일 첨부·중복 사진 정리 같은 **일반 사용자 청소 기능**까지 필요할 때 → CleanMyMac

MacInv에는 메일 첨부·사진 중복 정리 같은 일반 청소 기능이 없습니다.

---

## ❓ 자주 묻는 질문

### 정말 안전한가요?

휴지통으로만 옮기고, 지우기 전에 확인 화면을 보여 주고, 확신이 낮은 항목은 직접 골라야만 지웁니다. 그래도 **휴지통을 비우기 전에 한 번 훑어보는 것**을 권합니다.

### 휴지통으로 옮겼는데 공간이 안 늘어나요.

휴지통을 **비워야** 실제로 공간이 늘어납니다. 애플도 휴지통으로 옮긴 파일은 비울 때까지 공간을 차지한다고 안내합니다.

### 전체 디스크 접근을 꼭 줘야 하나요?

아니요. 다른 앱의 컨테이너까지 정확히 재고 싶을 때만 켜면 됩니다. 권한이 없으면 그 부분을 "일부만 측정"으로 표시합니다.

### 「시스템 데이터」가 큰데 이것도 줄여 주나요?

시스템 설정의 「시스템 데이터」는 다른 분류에 들어가지 않는 파일을 모아 보여 주는 칸이라, 개발 캐시나 앱 데이터가 여기에 섞여 있는 경우가 많습니다. MacInv의 디스크 화면에서 그 안의 개발 캐시·모델·앱 캐시를 항목별로 볼 수 있습니다.

### 인텔 맥에서도 되나요?

아직은 애플 실리콘 맥만 지원합니다.

---

## 🧩 같이 만든 앱

- [DiSwitch — 맥 메뉴 막대에서 클릭 한 번으로 모니터 입력 전환](/environment/macos/mac-app-diswitch-monitor-input-switch/)
- [Hum — 맥이 바쁜지 메뉴 막대 칩 아이콘 색 하나로 보는 시스템 모니터](/environment/macos/mac-app-hum-menu-bar-system-monitor/)

---

## 📦 저장소

- GitHub: [kyungryeol-yoon/MacInv](https://github.com/kyungryeol-yoon/MacInv) (글 쓰는 시점 최신 v0.1.1)
- 버그나 요청은 GitHub 이슈로 남겨 주세요.

---

## 📚 참고

- [MacInv — GitHub](https://github.com/kyungryeol-yoon/MacInv)
- [Apple — Mac 저장 공간 확보하기](https://support.apple.com/en-us/102624)
- [endoflife.date — 런타임 지원 종료 정보](https://endoflife.date/)
- [AppCleaner](https://freemacsoft.net/appcleaner/)
- [Pearcleaner — GitHub](https://github.com/alienator88/Pearcleaner)
- [Cork — GitHub](https://github.com/buresdv/Cork)
- [Latest](https://max.codes/latest/)
- [CleanMyMac — MacPaw](https://macpaw.com/cleanmymac)
