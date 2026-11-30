---
title: "DiSwitch — 맥 메뉴 막대에서 클릭 한 번으로 모니터 입력 전환"
date: 2026-11-16
tags: [diswitch, macos, monitor, ddc, input-switch, menu-bar, apple-silicon, homebrew]
description: "모니터 하나에 맥 미니·맥북·닌텐도 스위치를 같이 쓸 때, 모니터 버튼을 더듬지 않고 맥 메뉴 막대에서 클릭 한 번으로 입력을 바꾸는 무료 오픈소스 앱 DiSwitch를 소개합니다. 설치와 처음 쓰는 법, DDC 동작 원리, BetterDisplay·Lunar 비교까지 정리합니다."
---

DiSwitch는 **맥 메뉴 막대에서 클릭 한 번으로 모니터 입력(HDMI·USB-C 등)을 바꾸는 무료 오픈소스 앱**입니다. 모니터 하나에 맥 미니·맥북·닌텐도 스위치 같은 여러 기기를 꽂아 쓸 때, 모니터 뒤 버튼을 더듬지 않고 "MacBook Pro"를 누르면 끝납니다. 이 글에서는 어떤 불편을 풀려고 만들었는지, 설치와 처음 쓰는 법, 다른 앱과의 차이를 정리합니다.

---

## 😩 어떤 불편을 푸나?

모니터 하나에 기기를 여러 대 꽂아 쓰면, 바꿀 때마다 이런 일을 합니다.

1. 모니터 뒤나 아래의 버튼을 손으로 더듬어 찾음
2. 메뉴 → 입력 → 포트를 버튼 몇 번 눌러 이동
3. "HDMI 1", "USB-C" 중 어느 게 맥북이고 어느 게 게임기인지 **외워 둔 것**에 의존

DiSwitch를 쓰면 메뉴 막대 아이콘을 누르고 **"MacBook Pro"나 "Nintendo Switch 2"처럼 내가 붙인 이름을 누르면 끝**입니다.

<!-- 스크린샷: menu.png — 메뉴 막대 아이콘을 눌러 모니터별 입력 목록이 열린 상태(✓, ◀︎ 표시) -->

---

## ✨ 할 수 있는 것

| 기능 | 쓰임새 |
|---|---|
| 모니터별 입력 목록, 지금 입력에 ✓ | 모니터가 두 대 이상이어도 각각 따로 |
| **모니터에게 직접 물어서** 메뉴 만들기 | 처음 켤 때 모니터가 가진 입력 번호 목록을 받아 옴 → 모니터에 없는 포트는 안 나옴 |
| 입력마다 **별칭**과 포트 종류 | "HDMI 1" 대신 `MacBook Pro`, `Nintendo Switch 2` |
| "이 맥이 연결된 입력" 표시 | ◀︎ ★ 📍 같은 표시로 지금 맥이 어느 입력인지 한눈에 |
| 메뉴 막대 아이콘 고르기 | SF Symbols에서 원하는 아이콘 |
| 로그인할 때 자동 실행 | 켜 두면 신경 쓸 일 없음 |
| 5초마다 다시 읽기 | 다른 기기에서 입력을 바꾸거나 모니터가 스스로 넘어가도 ✓가 맞게 |

가볍고 외부 라이브러리를 쓰지 않습니다.

---

## 🛠️ 설치

### Homebrew로 설치하기 (권장)

```bash
brew install --cask kyungryeol-yoon/tap/diswitch
```

| 하고 싶은 것 | 명령 |
|---|---|
| 업데이트 | `brew upgrade --cask diswitch` |
| 삭제 | `brew uninstall --cask diswitch` |
| 설정까지 삭제 | `brew uninstall --zap --cask diswitch` |

### 직접 받기

GitHub Releases에서 zip을 받아 「응용 프로그램」 폴더로 옮깁니다. 애플 개발자 서명·공증을 하지 않은 앱이라 **처음 실행할 때 경고**가 뜹니다. **시스템 설정 → 개인정보 보호 및 보안 → 「그래도 열기」** 를 누르면 됩니다. Homebrew로 설치하면 이 단계가 없습니다(cask가 격리 표시를 지워 줌).

### 필요한 것

- **애플 실리콘 맥**(M1 이상) — 인텔 맥은 아직 지원하지 않음
- **macOS 15** 이상
- **DDC/CI를 지원하는 모니터** — 대부분 지원합니다. 모니터 메뉴에서 꺼져 있으면 켜 주세요.

> **DDC/CI란?** 모니터 버튼을 누르는 대신, **모니터 케이블 안의 작은 통신 통로로 모니터에게 직접 "입력 바꿔"라고 말하는 방식**입니다. 밝기·볼륨·입력 같은 설정을 컴퓨터에서 바꿀 수 있게 해 줍니다.

---

## 🚀 처음 쓰는 법 — 3단계

1. **아이콘을 누르면** 처음에는 「입력 17」처럼 번호로 나옵니다.
2. **하나씩 눌러** 화면을 보고, 어느 번호가 어느 기기인지 확인합니다.
3. **설정 → 입력**에서 별칭을 붙이고, 안 쓰는 입력은 숨깁니다.

<!-- 스크린샷: settings-inputs.png — 설정 → 입력 탭(번호·포트·별칭 줄) -->

<!-- 스크린샷(선택): settings-icon.png — 설정 → 아이콘 탭 -->

---

## 💡 알아 두면 좋은 점

- **모니터는 "무슨 기기가 꽂혔는지"를 모릅니다.** 알려 주는 건 "지금 보여 주는 입력 번호"와 "가진 입력 번호 목록"뿐이라, 별칭은 직접 붙여야 합니다.
- **입력 번호가 표준과 다른 모니터가 있습니다.** 예를 들어 어떤 필립스 모델은 USB-C가 표준 번호 27이 아니라 21입니다. 그래서 DiSwitch는 표준표로 짐작하지 않고 모니터에게 직접 물어봅니다.
- **신호 없는 입력으로 바꾸면 모니터가 스스로 다른 입력으로 넘어가기도 합니다.** 엉뚱한 번호를 눌렀는데 원하는 화면이 나오는 착시가 생기니, 바꾼 뒤 ✓를 한 번 확인하세요.
- **덮개를 닫고 쓰는 맥북**은 다른 입력을 보는 동안 잠들 수 있습니다. 돌아오면 「신호 없음」이 뜨는데, 키보드나 마우스로 깨우면 됩니다.
- **맥의 내장 HDMI 포트로 연결했다면** 안 될 수 있습니다. 다른 DDC 앱(MonitorControl) 문서에 따르면 모든 M1 맥과 기본형 M2 맥 미니의 내장 HDMI 포트로는 DDC 제어가 되지 않습니다. DiSwitch에서도 같은 제약이 있는지는 아직 확인하지 못해서, 가능하면 **USB-C(또는 USB-C→DisplayPort/HDMI)로 연결**하는 것을 권합니다.
- macOS의 **비공개 함수**를 쓰기 때문에 앱 스토어에는 올릴 수 없고, macOS 업데이트로 동작이 바뀔 수 있습니다.

---

## ⚙️ 어떻게 동작하나?

DDC/CI는 모니터 케이블 안의 I2C 통신 통로입니다. DiSwitch는 이 통로로 모니터 주소 `0x37`에 **VCP 코드 `0x60`(입력 소스)** 을 읽고 씁니다. 모니터가 가진 입력 목록은 capabilities(`0xF3`) 응답 안의 `60(...)` 부분에서 꺼냅니다.

애플 실리콘 맥에서는 IORegistry의 외부 디스플레이 서비스(`DCPAVServiceProxy`)를 찾아 `IOAVServiceReadI2C`·`IOAVServiceWriteI2C`로 주고받습니다. 실전 요령 하나를 들자면, **입력을 바꾸는 쓰기 명령은 두 번 보냅니다.** 한 번만 보내면 놓치는 모니터가 있었기 때문입니다.

---

## 🆚 다른 앱과 비교

| 앱 | 입력 전환 | 가격 | 소스 공개 | 특징 |
|---|---|---|---|---|
| **DiSwitch** | ✅ 메뉴에서 클릭 | 무료 | ✅ MIT | **입력 전환 하나만**. 별칭·모니터에게 입력 목록 물어보기 |
| [BetterDisplay](https://github.com/waydabber/BetterDisplay) | ✅ | 비업무용 무료, Pro $21.99(평생) | ❌ | 해상도·가상 디스플레이 등 기능이 아주 많음. 지원되는 내장 HDMI로도 DDC 가능 |
| [Lunar](https://lunar.fyi/) | ✅ (무료 기능) | 무료, Pro $23(평생) | ✅ (GitHub 공개) | 밝기 자동 동기화 등 밝기 조절 중심 |
| [MonitorControl](https://github.com/MonitorControl/MonitorControl) | ❌ (밝기·볼륨·대비) | 무료 | ✅ MIT | 키보드 밝기 키로 외부 모니터 밝기 조절 |
| [m1ddc](https://github.com/waydabber/m1ddc) | ✅ 명령줄 `set input` | 무료 | ✅ MIT | 터미널·스크립트용 |

가격·기능은 각 공식 페이지 기준(2026년 11월)입니다. BetterDisplay의 무료 범위에 DDC 입력 전환이 포함되는지는 문서에 명시돼 있지 않아 "비업무용 무료" 조건으로 적었습니다.

### DiSwitch는 언제 맞나?

- **입력 전환만 빠르게** 하고 싶고, 메뉴 막대에서 이름으로 고르고 싶을 때 → DiSwitch
- 밝기·해상도·가상 디스플레이까지 한 앱으로 → BetterDisplay
- 밝기 자동 조절이 주목적 → Lunar
- 스크립트·단축키 도구에서 부르고 싶을 때 → m1ddc

DiSwitch는 밝기·해상도는 다루지 않습니다. 그게 필요하면 위 앱들이 더 잘 맞습니다.

---

## ❓ 자주 묻는 질문

### 내 모니터가 되는지 어떻게 아나요?

설치해서 메뉴에 모니터가 나오면 됩니다. 안 나오면 모니터 메뉴에서 DDC/CI를 켜 보세요. 다만 일부 모니터(실제로 BenQ의 한 모델)는 DDC를 읽지 못했습니다.

### 맥북 내장 HDMI 포트로 연결해도 되나요?

모델에 따라 안 될 수 있습니다. 모든 M1 맥과 기본형 M2 맥 미니의 내장 HDMI 포트는 DDC가 되지 않는다고 알려져 있습니다(MonitorControl 문서). 되도록 USB-C 포트로 연결하세요.

### 단축키로 바꿀 수 있나요?

아직은 없습니다. 전역 단축키는 계획 중입니다. 지금 당장 단축키가 필요하면 m1ddc를 단축키 도구에서 부르는 방법도 있습니다.

### 무료인가요?

네, MIT 라이선스 오픈소스라 무료로 쓸 수 있고 코드도 볼 수 있습니다.

### 인텔 맥에서도 되나요?

아니요. 인텔 맥은 DDC를 주고받는 방식이 달라서 지금은 애플 실리콘 맥만 지원합니다.

---

## 🧩 같이 만든 앱

- [Hum — 맥 메뉴 막대 시스템 모니터](/environment/macos/mac-app-hum-menu-bar-system-monitor/)
- [MacInv — 맥 앱 목록 정리 도구](/environment/macos/mac-app-macinv-app-inventory-cleaner/)

---

## 📦 저장소

- GitHub: [kyungryeol-yoon/DiSwitch](https://github.com/kyungryeol-yoon/DiSwitch) (글 쓰는 시점 최신 v0.1.12)
- 버그나 요청은 GitHub 이슈로 남겨 주세요.

---

## 📚 참고

- [DiSwitch — GitHub](https://github.com/kyungryeol-yoon/DiSwitch)
- [Wikipedia — Display Data Channel (DDC/CI)](https://en.wikipedia.org/wiki/Display_Data_Channel)
- [BetterDisplay — GitHub](https://github.com/waydabber/BetterDisplay)
- [Lunar](https://lunar.fyi/)
- [MonitorControl — GitHub](https://github.com/MonitorControl/MonitorControl)
- [m1ddc — GitHub](https://github.com/waydabber/m1ddc)
