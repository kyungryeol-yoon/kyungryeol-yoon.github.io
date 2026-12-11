---
title: "LiteLLM이란? — 여러 LLM(ollama·클라우드)을 API 주소 하나로 묶는 오픈소스 AI 게이트웨이"
date: 2026-12-06
tags: [litellm, ai-gateway, ollama, llm, openai-api, opencode, open-webui, whisper, home-server, self-hosted]
description: "LiteLLM은 ollama와 클라우드 LLM을 OpenAI 방식 API 주소 하나와 기기별 가상 키로 묶는 오픈소스 AI 게이트웨이다. 주요 기능, 집 쿠버네티스에 넣은 구성, 붙이며 걸린 문제와 24GB 맥에서 돌린 로컬 모델의 솔직한 사용 후기까지 함께 정리한다."
---

LiteLLM은 **여러 LLM 서버(ollama·OpenAI·Anthropic 등)를 OpenAI 방식 API 주소 하나로 묶고, 기기·사람마다 키를 나눠 주는 오픈소스 AI 게이트웨이**다. 비유하면 AI 모델들의 안내 데스크다. 부르는 쪽은 주소 하나만 알면 되고, 어느 모델이 어느 서버에 있는지는 LiteLLM이 알아서 연결한다. 이 글에서는 LiteLLM이 무엇이고 어떤 기능이 있는지, 집 서버에 어떻게 넣었는지, 붙이면서 걸린 것과 솔직한 후기까지 정리한다(2026-12-03 설치, 12-05까지 운영·시험). 이후 쿠버네티스 안의 앱에 키를 따로 주는 법과 음성 받아쓰기(Whisper) 모델을 붙인 내용을 더했다.

---

## 🧭 LiteLLM이란?

LiteLLM([BerriAI/litellm](https://github.com/BerriAI/litellm))에는 두 가지 쓰임이 있다.

| 쓰임 | 설명 |
|---|---|
| 파이썬 SDK | 코드 안에서 여러 제공자를 같은 함수로 부름 |
| **프록시 서버(AI 게이트웨이)** | 서버로 띄워 두고, 여러 프로그램이 HTTP로 부름 — **이 글의 주제** |

- **OpenAI 호환 API 하나**로 100개가 넘는 제공자(ollama, OpenAI, Anthropic, Gemini, Bedrock 등)를 부른다.
- Claude 방식 API(`/v1/messages`)도 받는다. 그래서 OpenAI 방식만 아는 도구와 Claude 방식만 아는 도구가 같은 주소를 쓸 수 있다.

### 라이선스 (2026-12-05 확인)

| 부분 | 라이선스 |
|---|---|
| 저장소 대부분 | **MIT** |
| `enterprise/` 폴더 | 별도 상용 라이선스. 같은 이미지에서 `LITELLM_LICENSE` 키를 넣어야 켜짐 |
| SSO 로그인 | 사용자 5명까지 무료, 그 이상은 엔터프라이즈 |

이 글에서 쓴 기능(가상 키·사용 기록·관리 화면)은 라이선스 키 없이 된다.

---

## 🧰 주요 기능

| 기능 | 하는 일 |
|---|---|
| 통합 API | OpenAI 방식 `/v1/chat/completions` 하나로 여러 모델 |
| 음성 받아쓰기 | OpenAI 방식 `/v1/audio/transcriptions`로 Whisper 같은 모델도 같은 주소에서 |
| 가상 키(virtual keys) | 기기·사람·앱마다 키를 발급하고, 하나씩 차단 |
| 예산·속도 제한 | 키별 사용량·요청 수 한도 |
| 사용 기록·비용 | 어느 키가 어떤 모델을 얼마나(토큰 수) 썼나 |
| 로드밸런싱·fallback | 같은 이름의 모델을 여러 서버에 나눠 보내고, 실패하면 다른 모델로 |
| 모델 별칭 | 부르는 이름과 실제 모델·서버를 따로 정함 |
| 관리 화면(Admin UI) | 키·모델·사용량 관리 — **대화 화면은 아님**(대화는 Open WebUI 등) |

- 가상 키와 사용 기록을 쓰려면 **PostgreSQL이 필요하다**(공식 문서: "Need a postgres database").
- 관리자 키(master key)는 `sk-`로 시작해야 한다.

---

## 🎯 어디에 쓰나?

- **로컬 모델(ollama) 여러 대 + 클라우드 API를 한 주소로** — 부르는 쪽은 모델 이름만 바꾸면 된다
- **VS Code·스크립트·자동화(n8n)가 같은 주소, 각자 키로** — 하나가 새면 그 키만 지운다
- **가족·팀에게 키를 나눠 주고 사용량 보기**, 클라우드 비용에 한도 걸기
- **ollama API를 바깥에 직접 열지 않기** — ollama는 로컬 요청에 인증이 없고 모델 삭제 API(`DELETE /api/delete`)도 있다. 게이트웨이를 두면 추론 API만 키로 내보낼 수 있다.

---

## 🏠 집 서버 구성

![LiteLLM 게이트웨이 구성 — 부르는 쪽은 Caddy의 llm. 주소로 키를 붙여 부르고, LiteLLM이 frp 터널 너머 원격 PC의 ollama로 보낸다](litellm-gateway.svg)

| 구성 요소 | 내용 |
|---|---|
| LiteLLM | LTS **v1.108.23**, `litellm-non_root` 이미지, 쿠버네티스(OrbStack) Deployment |
| DB | **전용** PostgreSQL 18.7 |
| 설정 | ConfigMap(`config.yaml`) |
| 비밀값 | Secret — master key, salt key, DB 비밀번호, 관리 화면 비밀번호 |
| 모델 서버 | 다른 곳에 있는 맥 미니 M4 24GB의 ollama([설치 글](/ai/llm/mac-mini-m4-ollama-install-guide/)). 집까지는 [frp 역방향 터널](/networking/remote-access/frp-reverse-tunnel-home-server/)로 |
| 입구 | Caddy, `llm.example.duckdns.org` |

### 설계에서 정한 것

- **주소는 역할 이름**(`llm.`)으로 정했다. 제품 이름(`litellm.`)으로 하면 나중에 게이트웨이를 바꿀 때 부르는 쪽 설정까지 바꿔야 한다.
- **AI API 경로만 로그인 없이 키로** 열었다. `/v1/chat/completions`·`/v1/completions`·`/v1/embeddings`·`/v1/models`·`/v1/responses`·`/v1/messages`가 여기에 해당한다. 키 없이 부르면 401이 나오는 것을 확인했다.
- **관리 화면과 `/key`·`/spend` 같은 나머지 경로는 통합 로그인(Authelia) 뒤**에 뒀다. 구조는 [집 서버 통합 로그인](/networking/home-server/home-server-authelia-caddy-sso/)과 같다.
- **가상 키는 기기 × 도구마다** 따로 발급했다(맥 미니 VS Code, 맥 미니 opencode, 맥북 VS Code, 맥북 opencode). 기기를 잃어버리면 그 키만 지우면 된다. 키 값은 만들 때 **한 번만** 보인다.
- **질문·답 내용은 DB에 남지 않는다.** 기본으로는 키·모델·토큰 수만 기록하고, 내용까지 남기려면 `general_settings.store_prompts_in_spend_logs: true`를 따로 켜야 한다.
- 원격 ollama까지 터널 왕복은 **0.036초**였다. 답이 느리다면 원인은 네트워크가 아니라 모델 쪽이다.

### 쿠버네티스 안의 앱에 키 주기 — 길과 출입증은 따로

같은 쿠버네티스에 있는 앱(영상 자막을 만드는 앱)이 LiteLLM을 부르게 하려면 **길**과 **출입증**이 둘 다 있어야 한다.

| 필요한 것 | 맡는 것 | 없으면 |
|---|---|---|
| 길 | **NetworkPolicy** — LiteLLM pod에 「이 앱 pod만 4000번 허용」 | 키가 맞아도 연결 자체가 안 됨 |
| 출입증 | **LiteLLM 가상 키** — 맞는 키인지, 어떤 모델을 쓸 수 있는지 LiteLLM이 확인(DB에는 해시로 기록) | 401 |
| 보관함 | **Secret** — 키를 확인하지 않고 보관만 함. 앱이 꺼내 `Authorization: Bearer`에 붙임 | 앱이 키를 모름 |

길은 NetworkPolicy로 연다. 아래는 예시 이름(`litellm`·`video-app` 네임스페이스)으로 쓴 것이다.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: litellm-ingress
  namespace: litellm
spec:
  podSelector:
    matchLabels:
      app: litellm
  policyTypes: [Ingress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: video-app
          podSelector:
            matchLabels:
              app: video-app
      ports:
        - port: 4000
    # Caddy처럼 원래 LiteLLM을 부르던 입구도 여기에 함께 넣어야 한다
```

- NetworkPolicy가 pod를 하나라도 고르면, 그 pod로 들어오는 연결은 **목록에 있는 것만** 허용된다. 그래서 새로 만들 때는 기존 입구까지 같이 적어야 한다.
- 같은 `litellm` 네임스페이스의 다른 pod에서 부르면 연결이 안 되는 것까지 확인했다.
- NetworkPolicy는 이를 지원하는 네트워크 플러그인이 있어야 효과가 있다.

출입증은 **앱마다 따로** 만든다. 키 별칭은 앱 이름으로, Secret은 **그 앱의 네임스페이스에** 둔다. 키 값을 화면에 띄우지 않고 바로 Secret으로 넣으려면, 키를 만드는 출력을 파이프로 `kubectl create secret`에 넘기면 된다.

```bash
# LiteLLM pod 안에서 master key로 키를 만들고, 키 값만 뽑아 바로 Secret으로
kubectl -n litellm exec deploy/litellm -- sh -c '
  curl -s -X POST http://localhost:4000/key/generate \
    -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
    -H "Content-Type: application/json" \
    -d "{\"key_alias\": \"video-app\", \"models\": [\"all-proxy-models\"]}"' \
| jq -r .key \
| kubectl -n video-app create secret generic litellm-key --from-file=api-key=/dev/stdin
```

> **Tip**: 이미지에 `curl`이 없으면 `kubectl port-forward`로 4000번을 열고 밖에서 부르면 된다. 어느 쪽이든 키는 터미널에 찍히지 않는다.

앱은 Secret에서 환경변수로 꺼내 쓴다.

```yaml
env:
  - name: LITELLM_API_KEY
    valueFrom:
      secretKeyRef:
        name: litellm-key
        key: api-key
```

키를 끊을 때는 관리 화면의 Virtual Keys에서 **그 키만 지운다**. Secret에 값이 남아 있어도 LiteLLM이 더는 받지 않으므로 통과하지 못한다. 잠시 막기만 하려면 `/key/block`도 있다.

#### 키로 쓸 수 있는 모델 정하기

`/key/generate`·`/key/update`의 `models` 목록에 없는 모델을 부르면 403이 난다.

```text
The requested model 'gemma4:12b' is not available for this API key, or the model name is invalid.
```

오류 type은 `key_model_access_denied`다. 처음에는 자막용 두 모델만 허용했는데, 번역에도 쓰게 되면서 이 오류에 막혔다. 결국 `models`를 **`all-proxy-models`**(프록시에 등록된 모델 전체)로 바꿨다. 이렇게 두면 새 모델을 등록해도 키를 다시 고칠 필요가 없다. LiteLLM 문서에 따르면 `models`를 빈 목록으로 두어도 전체 허용으로 처리된다.

| 키 용도 | `models` |
|---|---|
| 여러 모델을 시험하는 내 앱 | `all-proxy-models` |
| 남에게 주는 키 | 쓸 모델만 좁게 |

### `config.yaml`

```yaml
model_list:
  - model_name: gemma4:12b
    litellm_params:
      model: ollama_chat/gemma4:12b        # 대화는 ollama_chat/
      api_base: http://remote-ollama:11434
  - model_name: gpt-oss:20b
    litellm_params:
      model: ollama_chat/gpt-oss:20b
      api_base: http://remote-ollama:11434

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY   # Secret에서 환경변수로
  database_url: os.environ/DATABASE_URL
```

- `os.environ/변수명`으로 적으면 값을 환경변수에서 읽는다. 설정 파일에 비밀값을 직접 쓰지 않는다.
- `api_base`의 `remote-ollama`는 쿠버네티스 Service 이름이다. 원격 PC가 어디에 있든 LiteLLM은 이 이름만 안다.

> ⚠️ **salt key(`LITELLM_SALT_KEY`)는 처음 정한 뒤 바꾸면 안 된다.** 공식 문서는 "모델을 추가한 뒤에는 바꾸지 말 것 — DB에 넣은 API 키를 이 값으로 암호화하므로, 바꾸면 읽을 수 없게 된다"고 경고한다. 처음부터 Secret에 넣고 백업해 두자.

### 음성 받아쓰기(Whisper) 모델도 같은 주소로

LiteLLM은 OpenAI 방식 `/v1/audio/transcriptions`도 받는다. 이 요청은 JSON이 아니라 **파일 올리기(multipart/form-data)** 형식이다. 주요 필드는 `file`·`model`·`response_format`(`json`·`text`·`srt`·`vtt`·`verbose_json`)·`language`다.

whisper.cpp 서버처럼 OpenAI 방식으로 받는 서버를 뒤에 두면 `config.yaml`에 이렇게 더한다.

```yaml
  - model_name: whisper-large
    litellm_params:
      model: openai/whisper-large         # openai/ 뒤 이름이 그대로 뒤 서버에 전달됨
      api_base: http://whisper-server:8080/v1   # SDK가 /audio/transcriptions를 붙임
      api_key: none                       # 뒤 서버에 키가 없어도 값은 있어야 함
    model_info:
      mode: audio_transcription
```

```bash
curl -s https://llm.example.duckdns.org/v1/audio/transcriptions \
  -H "Authorization: Bearer $LITELLM_API_KEY" \
  -F file=@sample.wav \
  -F model=whisper-large \
  -F response_format=srt \
  -F language=ko
```

> ⚠️ `response_format=srt`로 달라고 해도 LiteLLM은 결과를 **JSON으로 감싸서** 돌려줬다(`{"text": "1\n00:00:00,000 --> …", "usage": null}`). 앱에서는 `text` 값을 꺼내 `.srt`로 저장하면 된다.

- 뒤 서버를 llama-swap으로 두면 `model` 이름만 바꿔 여러 Whisper 모델을 골라 쓸 수 있다. 한 번에 하나만 올라가고, 바꾸는 데 1~2초 걸렸다.
- 바깥 주소에서 키로 부르려면 Caddy의 「키만으로 통과」 경로 목록에 `/v1/audio/transcriptions`를 더해야 한다. 여기서는 쿠버네티스 안에서만 불러서 넣지 않았다.

공식 운영 문서는 쿠버네티스에서 pod마다 worker 1개로 두고 pod 수로 늘리라고 하고, 부하 시험은 worker당 vCPU 1개·메모리 4Gi로 시작하라고 권한다. 집 서버처럼 혼자 쓰는 규모라면 그보다 훨씬 적게 잡아도 되지만, LiteLLM과 PostgreSQL을 합치면 작은 집 서버에서는 메모리를 고려해야 한다.

---

## 💬 Open WebUI와는 어떻게 나누나?

Open WebUI도 ollama 연결을 여러 개 넣어 모델 목록을 한곳에 모을 수 있다. 연결마다 접두어(Prefix ID)를 주면 같은 모델이라도 `work.gemma4:12b`처럼 따로 보인다.

| 역할 | 맡는 쪽 |
|---|---|
| 사람이 쓰는 **대화 화면** | Open WebUI |
| 프로그램용 **API·키·사용량** | LiteLLM |

Open WebUI가 LiteLLM을 OpenAI 연결 하나로 바라보게 하면, 모델 추가·서버 변경은 LiteLLM 한 곳에서만 하면 된다.

---

## 🧯 붙이면서 걸린 것 — 운영 팁

### 1. ollama 기본 컨텍스트가 작다 — 도구 호출이 글자로 나옴

ollama 문서는 기본 컨텍스트 길이가 **VRAM에 따라** 정해진다고 설명한다(24GiB 미만 4k, 24~48GiB 32k, 48GiB 이상 256k). 24GB 맥은 4k였다.

- opencode 같은 에이전트는 시스템 프롬프트와 도구 설명만으로 수천 토큰을 쓴다.
- 4k에서는 앞부분이 잘려서 **도구 호출이 JSON이 아니라 일반 글자로** 출력됐다.
- 원격 맥에서 `OLLAMA_CONTEXT_LENGTH=32768`을 넣고 해결했다. 이 값은 LiteLLM이 아니라 **ollama 쪽**에서 정해야 한다.

```bash
# 원격 맥의 ollama 실행 환경에
OLLAMA_CONTEXT_LENGTH=32768   # 에이전트용으로 컨텍스트를 넉넉히
OLLAMA_KEEP_ALIVE=30m         # 기본 5분이면 자주 내렸다 올려서 첫 답이 느림
```

> **Tip**: `brew services`로 ollama를 돌리면 brew가 plist를 다시 만들면서 넣어 둔 환경변수가 사라질 수 있다. 직접 만든 LaunchAgent로 띄우면 값이 유지된다.

### 2. 모델 이름은 실제 이름 그대로

처음에는 `coder`·`translate` 같은 역할 이름을 붙였다. 그런데 다른 도구 설정에서 그게 무슨 모델인지 알 수 없어서, `gemma4:12b`·`gpt-oss:20b`처럼 **ollama 이름 그대로** 바꿨다. 이름을 바꾸면 부르는 쪽(opencode·VS Code 설정)도 같이 바꿔야 한다.

### 3. 접두어는 용도에 맞게

| 용도 | 접두어 | ollama 쪽 API |
|---|---|---|
| 대화(`/v1/chat/completions`) | `ollama_chat/` — 공식 권장 | `/api/chat` |
| 자동 완성(`/v1/completions`) | `ollama/` | `/api/generate` |

### 4. "생각(thinking)"하는 모델은 느리고 빈 답처럼 보임

- 같은 질문에 생각을 켜면 30초, 끄면 5초였다.
- qwen3 계열은 `max_tokens`가 작으면 생각만 하다 끝나서 본문이 비어 온다(200 → 빈 답, 1500 → 정상).

### 5. 모델별 응답 시간

같은 짧은 질문, 모델이 이미 메모리에 올라가 있을 때 기준이다.

| 모델 | 시간 | 메모 |
|---|---|---|
| glm-ocr | 3초 | 문서 글자 뽑기 |
| qwen3-embedding:0.6b | 2초 | 임베딩 |
| gemma4:12b | 5초 | 번역도 이걸로 |
| qwen2.5-coder:14b | 6초 | 도구 호출 실패(글자로만) |
| gpt-oss:20b | 9초 | **에이전트용으로 선택** |
| qwen3-vl:8b | 15초 | 이미지 이해 |
| qwen3:14b | 22초 | 생각 켬 |

처음에는 번역 전용 모델 hy-mt2:7b(4초)도 표에 있었는데, 나중에 지웠다. 개인이 올린 이 모델은 답을 끝내지 못하고 기호를 깨뜨렸다. 같은 문장으로 비교하니 gemma4:12b가 가장 깔끔했고, qwen3:14b는 맞춤법이 한 곳 틀렸다.

### 6. 안 열리는 모델 — 500이면 ollama 로그부터

ollama 버전에 따라 새 모델을 못 여는 경우가 있다. 예를 들어 translategemma는 ollama 0.40.19에서 설정값이 없다는 오류로 열리지 않았다. LiteLLM에서는 **500 오류로만** 보이므로, 원인은 ollama 로그에서 찾아야 한다.

### 7. 관리 화면의 빨간 배너 "Environment-credential login is enabled"

환경변수로 정한 아이디·비밀번호로 로그인하고 있다는 경고다. **DB에 관리자 계정을 먼저 만든 뒤** 환경변수 로그인을 끄자. 순서를 바꾸면 관리 화면에 들어갈 수 없게 된다.

### 8. 답을 못 끝내는 모델 — `stop`을 더할 수 있지만 한계가 있다

모델이 답 뒤에 멈추지 않고 대화를 지어내면, `litellm_params.stop`에 템플릿의 「답 끝」 기호를 더해 끊을 수 있다. 이 모델을 부르는 앱 전부에 적용된다. 다만 모델이 그 기호를 **깨진 글자로** 내보내면 `stop`으로는 잡지 못한다. 자세한 과정은 [ollama 모델이 답을 안 끝내고 대화를 지어낼 때](/ai/llm/ollama-model-stop-token-template/)에 정리했다.

---

## 💻 opencode 연결하기

맥북의 opencode에서 OpenAI 호환 제공자로 붙였다. 아래는 2026-12-05 기준 opencode 문서의 형식이다.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "homellm": {
      "name": "Home LLM",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "https://llm.example.duckdns.org/v1",
        "apiKey": "{file:~/.config/opencode/homellm.key}"
      },
      "models": {
        "gpt-oss:20b": { "name": "gpt-oss 20B" },
        "gemma4:12b": { "name": "Gemma 4 12B" }
      }
    }
  }
}
```

- 파일 위치는 `~/.config/opencode/opencode.json`이다.
- 키는 `{file:…}`로 **별도 파일에서** 읽게 해서, 설정 파일에 키 값을 직접 쓰지 않는다.
- 결과: 컨텍스트를 32k로 늘린 뒤로는 파일 만들기 같은 **도구 호출이 동작**했다.

---

## 🙂 솔직한 후기 — 되긴 되는데, 기대만큼은 아니다

**게이트웨이(LiteLLM)는 제 역할을 잘 한다.** 주소 하나, 기기별 키, 모델 목록 관리가 한곳에서 끝난다.

하지만 **답의 품질은 모델이 결정한다.**

- 24GB 맥에서 편하게 돌아가는 건 20B 안팎까지다. gpt-oss:20b가 약 14GB이고, 그 밖에는 14B급 모델이다.
- 클라우드 최신 모델로 코딩하던 감각으로 쓰면 실망한다. 코딩 에이전트로는 기대만큼 나오지 않았다.
- 27B~30B 이상은 모델만 18GB가 넘어서, 24GB에서는 OS와 컨텍스트까지 버티지 못한다. **이건 게이트웨이가 아니라 메모리 문제**라서, 메모리가 큰 기기가 아니면 답이 없다.

| 메모리(통합 메모리·VRAM) | 편하게 돌아가는 크기(양자화 기준, 대략) |
|---|---|
| 16GB | 8B급 |
| 24GB | 14~20B급 |
| 32~48GB | 27~32B급 |
| 64GB 이상 | 70B급 |

> 위 표는 직접 써 본 24GB와 모델 크기를 바탕으로 한 대략적인 기준이다. 컨텍스트 길이를 늘리면 필요한 메모리도 늘어난다.

### 그래서 나눠 쓰기로

| 일 | 맡길 곳 |
|---|---|
| 번역·요약·문서 글자 뽑기·임베딩·자동 완성처럼 **작고 반복되는 일** | 로컬 모델 |
| 어려운 코딩·설계 | 클라우드 모델 |

LiteLLM이 있으면 클라우드 모델도 `model_list`에 한 줄 더해서 **같은 주소, 같은 키**로 부를 수 있다. 로컬과 클라우드를 섞어 쓰는 것, 이게 게이트웨이를 두는 진짜 이유라는 게 이번 결론이다.

---

## ❓ 자주 묻는 질문

### 모델 서버를 여러 대 두면 답이 빨라지나요?

한 질문은 서버 한 대가 처리하므로, 질문 하나의 속도는 그대로다. 동시에 여러 요청이 들어올 때 나눠 처리해서 빨라지고, 한 대가 꺼져도 다른 쪽이 답하는 효과가 있다. 큰 모델 하나를 여러 대에 나눠 올리는 건 exo·llama.cpp RPC 같은 별도 도구의 영역이고, 기기 사이 네트워크가 빨라야 의미가 있다.

### Open WebUI만으로 충분하지 않나요?

사람이 대화만 한다면 Open WebUI로 충분하다. VS Code·opencode·스크립트처럼 **프로그램이 API로 부르고**, 기기마다 키를 따로 주고, 사용량을 보고 싶다면 LiteLLM이 맞는다. 둘을 같이 쓰면 대화는 Open WebUI, API는 LiteLLM으로 역할이 나뉜다.

### OpenRouter와는 무엇이 다른가요?

OpenRouter는 여러 클라우드 모델을 한 API로 묶어 주는 **서비스**이고, LiteLLM은 **내가 직접 운영하는** 게이트웨이다. LiteLLM은 집 안의 ollama 같은 로컬 모델도 함께 묶을 수 있고, 키와 사용 기록이 내 DB에 남는다.

### ollama에 직접 붙는 것보다 느린가요?

게이트웨이를 한 번 더 거치는 만큼의 지연은 있지만, 모델이 답을 만드는 시간(수 초)에 비하면 체감하기 어렵다. 이번 구성에서는 터널 왕복까지 합쳐도 0.036초였다.

### 질문 내용이 LiteLLM DB에 저장되나요?

기본으로는 저장되지 않는다. 사용 기록에는 키·모델·토큰 수 같은 정보만 남고, 질문과 답 내용은 `store_prompts_in_spend_logs`를 켜야 남는다.

받아쓰기 요청으로 직접 확인해 봤다. `LiteLLM_SpendLogs` 테이블에서 받아쓰기 요청(call_type `atranscription`) 5건을 보니 `messages`·`response`가 모두 `{}`였다. 소리나 받아쓴 글은 남지 않고, 시각·모델·키 같은 정보만 남았다.

```sql
select model, call_type, messages, response
from "LiteLLM_SpendLogs"
where model like '%whisper%'
order by "startTime" desc
limit 5;
```

### 키가 있는데 왜 403이 나나요?

키의 `models` 목록에 그 모델이 없기 때문이다. 오류 type이 `key_model_access_denied`이면 이 경우다. 키를 `/key/update`로 고쳐 모델을 더하거나, 내 앱이라면 `all-proxy-models`로 전체를 허용하자. 반대로 연결 자체가 안 되고 응답이 없다면 키가 아니라 NetworkPolicy 같은 길 쪽 문제다.

---

## 📚 참고

- [BerriAI/litellm — GitHub](https://github.com/BerriAI/litellm) · [LICENSE](https://github.com/BerriAI/litellm/blob/main/LICENSE)
- [LiteLLM 문서](https://docs.litellm.ai/docs/)
- [LiteLLM — Proxy 시작하기](https://docs.litellm.ai/docs/simple_proxy)
- [LiteLLM — Virtual Keys](https://docs.litellm.ai/docs/proxy/virtual_keys)
- [LiteLLM — Model Access (키별 모델 제한)](https://docs.litellm.ai/docs/proxy/model_access)
- [LiteLLM — Key 인증 구조 (`all-proxy-models`·빈 목록)](https://docs.litellm.ai/docs/proxy/key_auth_arch)
- [LiteLLM — Audio Transcription](https://docs.litellm.ai/docs/audio_transcription)
- [OpenAI — Create transcription API](https://developers.openai.com/api/reference/resources/audio/subresources/transcriptions/methods/create)
- [Kubernetes — Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Kubernetes — Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [LiteLLM — Config](https://docs.litellm.ai/docs/proxy/configs)
- [LiteLLM — Ollama](https://docs.litellm.ai/docs/providers/ollama)
- [LiteLLM — Fallbacks·Reliability](https://docs.litellm.ai/docs/proxy/reliability)
- [LiteLLM — Production](https://docs.litellm.ai/docs/proxy/prod)
- [LiteLLM — Deploy](https://docs.litellm.ai/docs/proxy/deploy)
- [LiteLLM — Logging](https://docs.litellm.ai/docs/proxy/logging)
- [LiteLLM — Enterprise](https://docs.litellm.ai/docs/enterprise)
- [Ollama — Context length](https://docs.ollama.com/context-length)
- [Ollama — FAQ](https://docs.ollama.com/faq)
- [opencode — Providers](https://opencode.ai/docs/providers/)
- [Open WebUI 문서](https://docs.openwebui.com/)
