---
title: "Gemini CLI 무료가 끝났다 — Antigravity CLI(agy) 설치·로그인·쓰는 법 (2026)"
date: 2026-12-02
tags: [gemini-cli, antigravity-cli, agy, google, ai-coding-agent, terminal, homebrew, macos]
description: "개인 구글 계정으로 무료로 쓰던 Gemini CLI가 2026년 6월 18일부터 막힌 이유와, 후속인 Antigravity CLI(agy)를 Homebrew·공식 스크립트로 설치하고 로그인해 실제로 써 본 방법과 실행 확인 창 고르는 법, 주의점을 2026년 12월 기준으로 정리합니다."
---

예전처럼 개인 구글 계정으로 Gemini CLI에 로그인하면 더 이상 쓸 수 없습니다. **2026년 6월 18일부터 Gemini CLI가 무료 개인 사용자와 Google AI Pro·Ultra 사용자에게 서비스를 멈췄고**, 개인 계정용 후속은 **Antigravity CLI(명령 `agy`)** 입니다. 이 글에서는 무엇이 바뀌었는지, agy를 설치하고 로그인하는 법, 새로 산 맥에서 직접 써 본 경험과 주의점을 2026년 12월 기준으로 정리합니다.

> 터미널 AI 도구를 쓰는 방식은 [Claude Code 커맨드 vs 스킬](/ai/llm/claude-code-slash-commands-vs-skills/)에도 정리해 두었습니다.

---

## 📰 무엇이 바뀌었나?

구글은 2026년 5월 19일 개발자 블로그에서 **Gemini CLI를 Antigravity CLI로 전환**한다고 발표했습니다.

| | 예전 (Gemini CLI) | 2026-06-18 이후 |
|---|---|---|
| 개인 구글 계정(무료, Gemini Code Assist for individuals) | ✅ 로그인해 무료로 사용 | ❌ Gemini CLI 중단 → **Antigravity CLI(agy)** 로 |
| Google AI Pro·Ultra 구독 | ✅ | ❌ Gemini CLI 중단 → **agy** 로 |
| 회사 라이선스(Gemini Code Assist Standard·Enterprise) | ✅ | ✅ 그대로 |
| 유료 Gemini API 키, Gemini Enterprise Agent Platform API 키 | ✅ | ✅ Gemini CLI 계속 사용 가능 |

- 같은 날짜에 Gemini Code Assist의 IDE 확장도 무료 개인·Pro·Ultra 사용자에게 멈췄습니다.
- **Gemini CLI는 Apache 2.0 오픈소스 저장소로 그대로 남아 있습니다.** 다만 무료 개인 로그인이 막혔으니, 개인 계정으로 쓰려면 agy로 옮겨야 합니다.
- **Antigravity CLI는 오픈소스가 아닙니다**(구글이 공개한 내용 기준 — The Register 보도). 공개 GitHub 저장소에는 변경 기록·README 정도만 있습니다.
- 구글은 "처음부터 기능이 1:1로 같지는 않다"고 밝혔습니다. 스킬·훅·서브에이전트·확장(이제 "Antigravity 플러그인")은 지원합니다.

### Antigravity CLI란?

Antigravity CLI는 **구글의 Antigravity 에이전트를 터미널에서 쓰는 도구**로, 명령 이름은 `agy`입니다. 개인 구글 계정(Free·Pro·Ultra)으로 로그인해 쓸 수 있습니다.

---

## 🛠️ 설치 — Homebrew 또는 공식 스크립트

### Homebrew로 설치하기 (추천)

```bash
brew update
brew install --cask antigravity-cli
agy --version
```

| 항목 | 내용 |
|---|---|
| 설치한 버전 | 1.5.22 (2026년 12월 초 설치 당시). 12월 3일 기준 cask는 1.5.23 |
| 요구 사항 | macOS 12(Monterey) 이상 |
| 업데이트 | `brew upgrade --cask antigravity-cli` — Homebrew로 깔면 **agy 자체 자동 업데이트가 꺼지고** Homebrew가 관리 |
| 삭제 | `brew uninstall --zap --cask antigravity-cli` (설정 폴더 `~/.gemini/antigravity-cli`까지) |

> ⚠️ **이름 주의**: `antigravity`(뒤에 `-cli` 없음)는 **데스크톱 앱**(에이전트 관리 앱)입니다. 터미널용은 `antigravity-cli`입니다.

> **Tip**: `brew info --cask antigravity-cli`가 예전 버전을 보여 주면 Homebrew 목록이 오래된 것입니다. `brew update`를 먼저 하면 최신 버전으로 설치됩니다. 공식 문서에는 Homebrew 안내가 없지만, Homebrew 공식 cask 저장소에 등록돼 있습니다.

### 공식 설치 스크립트

```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
agy --version
```

- `~/.local/bin/agy`에 설치되고, 기본으로 셸 설정 파일에 PATH를 추가합니다(`--skip-path`로 끌 수 있음).
- 설치 후 `command not found`가 나오면 새 터미널을 열거나 PATH를 직접 추가합니다.

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

- 스크립트를 실행하기 전에 내용을 먼저 보고 싶으면 `curl -fsSL https://antigravity.google/cli/install.sh | less`로 읽어 볼 수 있습니다.

### Homebrew와 스크립트 중 무엇이 좋나?

| | Homebrew | 공식 스크립트 |
|---|---|---|
| 업데이트 | `brew upgrade`로 다른 앱과 함께 | agy 자체 자동 업데이트 |
| 삭제 | `brew uninstall` 한 줄 | 직접 파일 지우기 |
| 공식 문서 안내 | 없음(Homebrew 저장소에만) | 있음 |

이미 Homebrew로 개발 도구를 관리한다면 Homebrew가 편합니다.

---

## 🔑 로그인

```bash
agy
```

1. 처음 실행하면 저장된 로그인이 있는지 먼저 확인합니다(맥 키체인).
2. 없으면 **Google 로그인**을 고르고, 열리는 브라우저에서 **개인 구글 계정**으로 로그인합니다.
3. 로그인 정보는 키체인에 저장돼 다음부터는 자동입니다. 로그아웃은 agy 안에서 `/logout`.

- **SSH로 원격 접속한 상태**라면 인증 주소가 화면에 나옵니다. 다른 기기 브라우저에서 그 주소를 열어 로그인하고, 나오는 코드를 터미널에 붙여 넣습니다.

### 다른 로그인 방법은?

| 방법 | 대상 |
|---|---|
| 개인 구글 계정 | Free·Pro·Ultra 플랜 |
| 회사 계정 | Gemini Enterprise(미리보기) 또는 Google Cloud 프로젝트 |
| Gemini API 키 | `~/.gemini/antigravity-cli/settings.json`에 `"modelProvider": "gemini"`를 넣고 `GEMINI_API_KEY` 환경 변수 설정 |

> ⚠️ API 키는 `GEMINI_API_KEY` 환경 변수만 두면 **아무 효과가 없습니다.** 설정 파일의 `"modelProvider": "gemini"`가 함께 있어야 합니다(공식 문서).

### 무료로 얼마나 쓸 수 있나?

**공식 문서에 숫자가 없습니다.** 플랜 문서에는 무료 플랜이 "의미 있는 할당량, 매주 갱신", Pro는 "5시간마다 갱신되는 넉넉한 할당량(주간 한도까지)"이라고만 나와 있습니다. 블로그 등에 도는 구체적인 숫자는 공식 확인이 되지 않았습니다.

---

## 💻 써 보니 — 새 맥 초기 설정을 맡겨 봤다

새로 산 맥의 초기 설정(터미널 꾸미기, 개발 도구 설치)을 agy에게 맡겨 봤습니다.

### 이 세 줄이 핵심

```text
단계마다 실행할 명령을 먼저 보여 주고, 내가 확인한 뒤에 실행해.
시스템 설정 화면에서 바꾸는 건 방법만 알려 줘.
sudo가 필요한 명령은 실행하지 말고 보여만 줘.
```

- 이렇게 지시하면 단계마다 잘 멈추고 확인을 받았습니다.
- **"예쁘게 해 줘"보다 기존 설정 문서(마크다운)를 주고 "이대로 적용해 줘"** 가 훨씬 정확했습니다.
- 결과 보고가 깔끔했습니다. 예를 들어 잠자기 설정을 점검시키면 "현재 값 / 권장 값 / 괜찮은지"를 표로 정리해 줍니다. **바꾸지 않고 확인만 하는 작업**에 특히 좋았습니다.

### 실행 확인 창 — 무엇을 눌러야 하나?

agy가 명령을 실행하기 전에 묻는 창에는 보기가 4개 있습니다.

| 보기 | 뜻 |
|---|---|
| 1. Yes, run command | **이번 한 번만** 실행 |
| 2. always allow in this conversation | 이번 대화 동안, 이렇게 시작하는 명령은 다시 안 물음 |
| 3. always allow (Persist to settings.json) | **앞으로 계속** 안 물음(설정 파일에 저장) |
| 4. No, cancel | 취소 |

- **추천은 1번**입니다. 어떤 명령이 실행되는지 매번 보는 게 안전합니다.
- 3번을 눌렀다면 `~/.gemini/antigravity-cli/settings.json`에서 그 허용 줄을 지우면 됩니다. 실제로 3번을 눌렀다가 정리한 적이 있습니다. 허용 범위는 "그 명령으로 시작하는 것"에 한정되지만, 쌓이면 무엇을 허용했는지 잊기 쉽습니다.
- 명령이 길어 잘려 보이면 `ctrl+g`로 전체를 펼쳐 볼 수 있습니다.

### 비밀값은 AI 도구 밖에서

토큰·비밀번호를 파일로 옮기는 작업은 **agy 안이 아니라 일반 터미널에서 직접** 했습니다. agy에는 "이 파일은 열지 말고 경로만 써"라고 지시했고, 실제로 그렇게 따랐습니다. 보낸 내용이 어떻게 저장·활용되는지 약관으로 확인하기 전까지는, 비밀값은 아예 대화에 올리지 않는 게 원칙입니다.

---

## ⚠️ 주의할 점

- **약관 확인**: 무료 개인 계정으로 보낸 내용이 어떻게 쓰이는지(학습 등)는 구글 약관을 확인하세요. 플랜 문서에는 이 내용이 없습니다. 회사 코드나 사내 정보는 넣지 않는 게 안전합니다.
- **회사 장비**: 외부 AI 도구 사용 규정이 있는지 먼저 확인하세요.
- **오픈소스가 필요하다면**: agy는 오픈소스가 아닙니다. 오픈소스 터미널 에이전트(Aider, OpenCode 등)와 로컬 모델([ollama](/ai/llm/mac-mini-m4-ollama-install-guide/))을 조합하는 선택지도 있습니다.

---

## ❓ 자주 묻는 질문

### 예전 Gemini CLI 설정이나 GEMINI.md는 어떻게 되나요?

구글이 마이그레이션 문서(antigravity.google/docs/gcli-migration)를 따로 두고 있으니 그 문서를 기준으로 옮기세요. agy의 설정 폴더는 `~/.gemini/antigravity-cli/`입니다. Antigravity 앱의 처음 설정 화면에서는 Gemini CLI의 MCP 서버·스킬·규칙·지시를 가져올 수 있다고 안내합니다.

### 무료로 계속 쓸 수 있나요?

개인 구글 계정으로 agy를 쓰면 무료 플랜이 있습니다. 다만 공식 문서에는 "매주 갱신되는 할당량"이라고만 나와 있고 구체적인 숫자는 없습니다.

### Gemini API 키 무료 등급으로 Gemini CLI를 계속 쓸 수 있나요?

공식 공지에는 "**유료** Gemini API 키"로 Gemini CLI를 계속 쓸 수 있다고만 나와 있습니다. 무료 등급 키로 되는지는 공지에 명시돼 있지 않습니다.

### Homebrew로 깔았는데 `agy update`가 안 돼요.

정상입니다. Homebrew 설치는 agy의 자동 업데이트를 끄고 Homebrew가 관리합니다. `brew upgrade --cask antigravity-cli`로 업데이트하세요.

### `antigravity`와 `antigravity-cli`는 뭐가 다른가요?

`antigravity`는 데스크톱 앱, `antigravity-cli`는 터미널에서 쓰는 `agy` 명령입니다. 터미널에서 쓰려면 `antigravity-cli`를 설치합니다.

---

## 📚 참고

- [Google Developers Blog — Transitioning Gemini CLI to Antigravity CLI](https://developers.googleblog.com/en/an-important-update-transitioning-gemini-cli-to-antigravity-cli/)
- [Antigravity 문서 — Getting started (CLI)](https://antigravity.google/docs/getting-started?tab=cli)
- [Antigravity 문서 — Install (CLI)](https://antigravity.google/docs/install?tab=cli)
- [Antigravity 문서 — Plans](https://antigravity.google/docs/plans)
- [9to5Google — Gemini CLI and Code Assist shutting down](https://9to5google.com/2026-06-17/gemini-cli-code-assist-shutting-down/)
- [The Register — Bye bye Gemini CLI](https://www.theregister.com/ai-ml/2026/05/20/bye-bye-gemini-cli-google-nudges-devs-toward-antigravity/5243605)
- [TechRadar — Gemini CLI users switch to Antigravity](https://www.techradar.com/pro/google-is-making-gemini-cli-users-switch-to-its-new-antigravity-2-0-so-what-will-it-mean-for-you)
- [Homebrew — antigravity-cli](https://formulae.brew.sh/cask/antigravity-cli)
- [Homebrew cask 정의 — antigravity-cli.rb](https://github.com/Homebrew/homebrew-cask/blob/HEAD/Casks/a/antigravity-cli.rb)
