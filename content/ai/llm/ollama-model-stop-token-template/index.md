---
title: "ollama 모델이 답을 안 끝내고 대화를 지어낼 때 — 템플릿의 stop 토큰 확인과 한계"
date: 2026-12-08
tags: [ollama, stop token, modelfile, chat template, litellm, hy-mt2, local llm, troubleshooting]
description: "ollama 모델이 번역문 뒤에 멈추지 않고 이상한 기호와 함께 대화를 혼자 지어낼 때, ollama show로 템플릿의 답 끝 표시와 stop 파라미터를 맞춰 보는 법, LiteLLM에 stop을 더해 본 결과, 설정으로는 못 고치는 경우와 모델 교체 판단까지 정리한다."
---

ollama 모델이 답을 마친 뒤에도 멈추지 않고 `<｜hy_User…` 같은 기호를 내며 다음 대화까지 **혼자 지어내는** 일이 있다. 이 글에서는 `ollama show`로 템플릿의 「답 끝 표시」와 `stop` 파라미터를 맞춰 보는 법, LiteLLM에 `stop`을 더해 본 결과, 그리고 설정만으로는 못 고치는 경우를 다룬다. 결론부터 말하면 `stop`은 모델이 **정상적인 기호**를 낼 때만 잡을 수 있고, 기호 자체가 깨져 나오면 모델을 바꾸는 수밖에 없었다.

---

## 🧩 무슨 일이 있었나 — 번역 뒤에 대화를 지어내는 모델

번역 전용 모델 `maternion/hy-mt2:7b`를 [LiteLLM](/ai/llm/litellm-ai-gateway-guide/) 게이트웨이를 거쳐 영상 자막 번역에 붙였다. ollama 서버는 다른 맥 미니에서 돌고 있다.

이 모델은 텐센트의 번역 모델 Hy-MT2(1.8B·7B·30B-A3B)를 `maternion`이라는 개인 계정이 ollama에 올린 것이다. 설명 글은 텐센트 모델 카드를 옮겨 왔지만 **공식 업로드는 아니다**.

증상은 이랬다.

- 번역문 뒤에서 멈추지 않고 `<｜hy_User…` 같은 기호와 함께 **사용자·모델 대화를 혼자 이어 씀**
- 그 사이 글자가 깨져 나옴
- 한 줄씩 보내면 번역 대신 **문장에 대답**하는 경우도 있음

---

## 🔍 원인 확인 — ollama show로 템플릿과 stop 보기

모델이 언제 멈출지는 **템플릿의 답 끝 표시**와 **`stop` 파라미터**가 정한다. 채팅 모델은 답을 마치면 템플릿에 정해진 특수 기호(토큰)를 내고, ollama는 그 기호가 `stop` 목록에 있으면 생성을 끊는다. 둘이 어긋나면 모델은 답을 끝냈다고 표시했는데 ollama는 계속 생성한다.

먼저 템플릿과 파라미터를 본다.

```bash
# Modelfile 형태로 TEMPLATE·PARAMETER 보기
ollama show maternion/hy-mt2:7b --modelfile

# 파라미터만 / 템플릿만
ollama show maternion/hy-mt2:7b --parameters
ollama show maternion/hy-mt2:7b --template
```

API로는 `/api/show`가 같은 내용을 준다. 응답의 `template`·`parameters`·`model_info` 필드를 보면 된다.

```bash
curl -s http://localhost:11434/api/show \
  -d '{"model": "maternion/hy-mt2:7b"}' | jq -r '.parameters, .template'
```

이번 모델에서 나온 내용을 줄이면 다음과 같다.

| 항목 | 값 |
|---|---|
| `PARAMETER stop` | `<｜hy_place▁holder▁no▁8｜>` **하나뿐** |
| 템플릿 — 사용자 차례 | `<｜hy_User｜>{{ .Content }}` |
| 템플릿 — 답 차례 | `<｜hy_Assistant｜>{{ .Content }}<｜hy_place▁holder▁no▁2｜>` |
| 템플릿 — 마지막 메시지가 아닐 때 | `<｜hy_place▁holder▁no▁8｜>` |
| 그 밖 | 아키텍처 `hunyuan-dense`, `tokenizer.ggml.eos_token_id: 3`, 컨텍스트 262144 |

템플릿을 보면 모델이 답을 끝내며 내는 표시는 `no▁2`다. 그런데 `stop`에는 `no▁8`만 있다. 그래서 모델이 `no▁2`를 내도 ollama는 멈추지 않고, 모델은 템플릿에서 배운 대로 다음 `<｜hy_User｜>` 차례까지 지어낸다.

> **Tip**: 개인이 올린 모델을 받을 때는 `ollama show <모델> --modelfile`부터 보자. 템플릿의 「답 차례」 끝에 붙는 기호가 `PARAMETER stop`에 들어 있는지 확인하면 이런 문제를 미리 알 수 있다.

---

## 🛠️ stop을 더하는 세 곳 — 요청·게이트웨이·Modelfile

`stop`은 세 군데에서 더할 수 있다. 어디에 넣느냐에 따라 적용 범위가 다르다.

| 넣는 곳 | 적용 범위 | 방법 | 이번 시험 |
|---|---|---|---|
| ① 요청마다 | 그 요청 하나 | OpenAI 방식 `stop` / ollama `options.stop` | 안 함 |
| ② 게이트웨이(LiteLLM) | LiteLLM을 거치는 앱 전부 | `litellm_params.stop` | **함** |
| ③ Modelfile로 새 모델 | 그 ollama를 쓰는 모든 곳(Open WebUI 포함) | `PARAMETER stop` 여러 줄 → `ollama create` | 안 함(문서로만 확인) |

### ① 요청마다 넣기

ollama API에서는 `options` 안에 `stop` 배열을 넣는다.

```bash
curl -s http://localhost:11434/api/chat -d '{
  "model": "maternion/hy-mt2:7b",
  "messages": [{"role": "user", "content": "Translate into Korean: Oh, really?"}],
  "stream": false,
  "options": {
    "stop": ["<｜hy_place▁holder▁no▁2｜>", "<｜hy_User｜>"]
  }
}'
```

OpenAI 호환 주소(`/v1/chat/completions`)를 쓰는 앱이면 본문의 `stop` 필드에 같은 목록을 넣는다.

### ② LiteLLM 게이트웨이에 넣기 — 이번에 한 방법

LiteLLM `config.yaml`의 `litellm_params`에는 `litellm.completion()`이 받는 파라미터를 그대로 적을 수 있다. 그래서 `stop`을 여기에 두면 이 모델을 부르는 모든 앱에 붙는다.

```yaml
model_list:
  - model_name: hy-mt2:7b
    litellm_params:
      model: ollama_chat/maternion/hy-mt2:7b
      api_base: http://ollama.example.local:11434
      stop:
        - "<｜hy_place▁holder▁no▁2｜>"   # 템플릿의 답 끝 표시
        - "<｜hy_User｜>"                # 다음 사용자 차례가 시작되면 끊기
        - "<｜hy_place▁holder▁no▁8｜>"   # 원래 있던 값
```

LiteLLM은 OpenAI로 보낼 때 `stop`을 4개까지만 남기므로, 다른 곳으로 옮겨 쓸 것까지 생각해 꼭 필요한 기호만 넣었다.

### ③ Modelfile로 stop을 더한 모델 만들기 — 해 보지 않음

Modelfile에서는 `PARAMETER stop`을 **여러 줄** 쓰면 멈춤 표시를 여러 개 둘 수 있다. 원래 모델을 `FROM`으로 받아 새 이름으로 만들면 된다.

```dockerfile
FROM maternion/hy-mt2:7b
PARAMETER stop "<｜hy_place▁holder▁no▁8｜>"
PARAMETER stop "<｜hy_place▁holder▁no▁2｜>"
PARAMETER stop "<｜hy_User｜>"
```

```bash
ollama create hy-mt2-fixed:7b -f ./Modelfile
ollama show hy-mt2-fixed:7b --parameters   # stop이 세 줄인지 확인
```

> ⚠️ ③은 ollama 문서로 방법만 확인했고 직접 해 보지는 않았다. 아래에서 보듯 이번 모델은 기호 자체가 깨져 나와서, ③을 해도 결과는 ②와 같을 가능성이 크다.

---

## 🧪 결과 — 한 줄은 멈추고, 여러 줄은 실패

②를 적용하고 같은 모델에 다시 보냈다.

**한 줄**: 「Oh, really?」 → 「네, 정말이에요.」로 끝났다. `finish_reason`은 `stop`, 10토큰이었다. **멈춤은 제대로 됐다.**

**세 줄 묶음**: 이번에는 실패했다.

```text
그건 무었인가요?
<｜hy_User､hy_Assistant｜>그게 무엇인지 이미 말했잖아요.
<｜hy-Assistantｰ｜>그럼 집에 가요.
```

모델이 특수 기호를 **가운데 글자가 바뀐 형태**(`hy_User､hy_Assistant`, `hy-Assistantｰ`)로 내보냈다. `stop`은 문자열이 정확히 같아야 끊기므로, 깨진 기호는 그냥 지나간다. 「무었인가요」 같은 오타도 섞였다.

여기서 알 수 있는 것은 하나다. **`stop`은 정상 기호만 잡는다.** 모델이 특수 토큰을 한 덩어리 기호가 아니라 여러 글자로 쪼개 낸다면, 어떤 설정으로도 잡을 수 없다.

> ⚠️ 이 업로드본이 왜 기호를 깨뜨리는지는 확인하지 못했다. GGUF 변환이나 양자화, 토크나이저 처리 과정의 문제일 수 있다고 짐작만 한다.

---

## 🔁 같은 문장, 다른 모델

번역 지시와 「번호를 유지하라」는 지시를 같게 두고 모델만 바꿔 보냈다.

| 모델 | 결과 |
|---|---|
| hy-mt2:7b | 깨진 기호 섞임, 오타 |
| gemma4:12b | 1. 어떤 거예요? / 2. 이미 말했어요. / 3. 집에 가요. — 깔끔 |
| qwen3:14b | 1. 어느 것이예요?(맞춤법 틀림) / 2. 이미 말했잖아요. / 3. 우리 집으로 가자. |

걸린 시간은 70초대였는데, 모델을 메모리에 새로 올리는 시간까지 들어간 값이라 비교에는 쓰지 않았다. 같은 모델을 이어서 부르면 훨씬 빠르다.

결국 hy-mt2는 지우고(`ollama rm maternion/hy-mt2:7b`) 번역도 gemma4:12b로 돌렸다. `ollama rm`은 휴지통 없이 바로 지우지만, 필요하면 `ollama pull`로 다시 받으면 된다.

---

## ✅ 정리 — 개인 업로드 모델을 쓸 때 볼 것

| 확인할 것 | 방법 |
|---|---|
| 답 끝 표시가 `stop`에 있나 | `ollama show <모델> --modelfile`로 TEMPLATE의 답 차례 끝 기호와 `PARAMETER stop` 비교 |
| 멈춤 표시로 끝났나, 길이로 잘렸나 | OpenAI 방식 응답의 `finish_reason`(`stop` / `length`), ollama는 `done_reason` |
| 원본이 권하는 사용법 | 원본 모델 카드의 프롬프트·생성 파라미터 |
| 기호가 깨져 나오나 | 깨지면 설정으로 못 고침 → 다른 업로드본이나 공식본으로 교체 |

원본 Hy-MT2 모델 카드는 번역 프롬프트로 「Translate the following text into `{target_lang}`. Note that you should only output the translated result without any additional explanation:」 뒤에 원문을 붙이는 형식을 권한다. 7B 생성 파라미터는 `temperature 0.7`, `top_p 0.6`, `top_k 20`, `repetition_penalty 1.05`다. 한 줄씩 보낼 때 번역 대신 대답하는 증상이 있었다면 이 프롬프트 형식부터 맞춰 볼 만하다. 다만 이번에는 시험하기 전에 모델을 바꿨다.

---

## ❓ 자주 묻는 질문

### stop을 넣었는데도 모델이 안 멈추는 이유는 뭔가요?

모델이 내는 문자열이 `stop` 목록과 **정확히** 같지 않기 때문이다. 템플릿에 적힌 답 끝 기호를 넣었는지 먼저 보고, 응답 원문에서 기호가 깨져 나오는지 확인하자. 이번처럼 기호 가운데 글자가 바뀌어 나오면 `stop`으로는 잡을 수 없다.

### 요청·LiteLLM·Modelfile 중 어디에 넣는 게 좋나요?

부르는 쪽이 여럿이면 한 곳에서 고치는 편이 낫다. LiteLLM을 거치는 앱만 쓴다면 `litellm_params`에, Open WebUI처럼 ollama에 바로 붙는 도구까지 고치려면 Modelfile로 새 모델을 만드는 쪽이 범위가 넓다. 요청마다 넣는 방법은 시험할 때 쓰기 좋다.

### finish_reason이 length면 무슨 뜻인가요?

멈춤 표시를 만나지 못하고 **최대 길이에 걸려 잘렸다**는 뜻이다. 답 끝 기호가 `stop`에 없을 때 흔히 이렇게 끝난다. `stop`이면 멈춤 표시(또는 EOS)로 정상 종료한 것이다.

### 같은 모델의 다른 업로드본은 괜찮을까요?

알 수 없다. 업로드한 사람마다 변환·양자화·템플릿이 다르다. 받은 뒤 `ollama show --modelfile`로 템플릿과 `stop`을 보고, 여러 줄 입력으로 짧게 시험해 보는 것이 가장 빠르다.

---

## 📚 참고

- [Ollama — Modelfile 문서 (TEMPLATE·PARAMETER stop)](https://docs.ollama.com/modelfile)
- [Ollama — API 문서 (`/api/show`, `options`)](https://github.com/ollama/ollama/blob/main/docs/api.md)
- [LiteLLM — 입력 파라미터 (`stop`)](https://docs.litellm.ai/docs/completion/input)
- [LiteLLM — Proxy config.yaml (`litellm_params`)](https://docs.litellm.ai/docs/proxy/configs)
- [ollama.com — maternion/hy-mt2 (이번에 쓴 개인 업로드본)](https://ollama.com/maternion/hy-mt2)
- [Hugging Face — tencent/Hy-MT2-7B 모델 카드](https://huggingface.co/tencent/Hy-MT2-7B)
- 관련 글: [LiteLLM이란? — 여러 LLM을 API 주소 하나로 묶는 AI 게이트웨이](/ai/llm/litellm-ai-gateway-guide/)
- 관련 글: [Mac Mini M4 환경에서 Ollama 설치 및 관리 가이드](/ai/llm/mac-mini-m4-ollama-install-guide/)
