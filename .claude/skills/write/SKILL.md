---
name: write
description: drafts/<폴더>의 notes.md·refs.md·이미지를 종합해 Hugo 블로그 글(페이지 번들)을 작성한다(모드 B). 사용자가 /write로 직접 실행할 때만.
argument-hint: <draft폴더> [이번 글에만 적용할 추가 지시]
disable-model-invocation: true
allowed-tools: Bash(git add:*) Bash(git commit:*) Bash(git push:*) Bash(git pull:*) Bash(hugo:*) Bash(python3 .claude/skills/blog-lint/scripts/scan.py:*)
---

# /write — 참고 자료 종합해 새 글 작성 (모드 B)

규칙의 기준은 저장소 루트 `CLAUDE.md`입니다(front matter·헤더·SEO/AEO·이미지·시리즈). 공통 마무리 단계는 [finish.md](finish.md)를 따릅니다.

## 지금 상태 (실행 시점에 자동으로 채워짐)

drafts 폴더:
!`ls -1 drafts 2>/dev/null || echo "(drafts 없음)"`

기존 섹션(카테고리 = 폴더):
!`find content -name _index.md -not -path content/_index.md 2>/dev/null | sed 's#^content/##; s#/_index.md$##' | sort | tr '\n' ' ' || true`

## 인자

- `$ARGUMENTS`의 **첫 토큰 = draft 폴더명**, 그 뒤 텍스트 = **이번 글에만 적용할 추가 지시**(톤·강조점·이미지 등).
- 예: `/write tls-cert-multicluster 이미지도 넣고 톤은 캐주얼하게`
- 폴더명이 없거나 위 drafts 목록에 없으면, 목록을 보여 주고 어느 것인지 묻습니다.

## 순서

1. `drafts/<폴더>/`의 `notes.md`(작성 지시·메모), `refs.md`(참고 URL), 이미지 파일을 읽습니다.
2. **나누기 판단 — 쓰기 전에 먼저 제안하고 확인받기**
   - 검색 의도가 다른 주제가 둘 이상이면(예: "문제 해결기"와 "도구 비교") 글을 나눕니다. 한 글 = 한 주제(제목·상단 요약·FAQ가 선명해야 SEO/AEO에 유리).
   - 나눌 때: 글마다 제목 후보·slug·섹션·담을 내용·들어갈 이미지를 표로 보여 주고, 같은 `series` 이름과 글 사이 내부 링크를 제안합니다.
   - 너무 짧아지는 조각(본문 몇 단락)은 떼지 않고 관련 글의 한 섹션으로 둡니다.
   - 한 글이 맞으면 그 이유를 한 줄로 말하고 진행합니다. notes에 나누기 지시가 있으면 그대로 따릅니다.
3. refs.md의 URL을 읽어 핵심을 분석하고, 여러 소스를 **종합 재구성**(단순 복사·번역 금지). 빠졌거나 오래된 내용은 웹 검색으로 보충합니다.
4. 카테고리(폴더)를 내용 기준으로 판단 — 위 기존 섹션을 우선 재사용, 더 맞는 분류가 없을 때만 새 섹션 + `_index.md`(`title: "표시명"`).
5. CLAUDE.md 규칙으로 작성:
   - front matter `title`·`date`·`tags`(소문자 5~10)·`description`(150~160자). **`categories` 없음**. 나눈 글이면 `series: "이름"` + 같은 섹션에 배치(순서 = date).
   - `#` 금지, `##`부터 이모지 헤더. 상단 2~3문장 요약, 정의 우선·질문형 소제목·표·`## ❓ 자주 묻는 질문`·`## 📚 참고`.
   - 코드블록 언어 태그 필수. 규모별 변형은 한 곳에 모아 서술.
   - notes에 **공개하면 안 되는 값**(실제 도메인·공인 IP·계정·기기 이름 등) 지시가 있으면 예시 값으로 바꿉니다. 지시가 없어도 비밀번호·토큰·키처럼 보이는 값은 넣지 않고 사용자에게 알립니다.
6. `content/<섹션>[/<하위>]/<slug>/index.md` 페이지 번들로 생성. 이미지는 번들 폴더로 **복사(cp)** 후 상대경로 `![설명](파일명)` (drafts는 .gitignore라 번들로 옮겨야 발행됨).
7. [finish.md](finish.md)의 마무리(lint → 보고 → 커밋 질문 → 푸시 질문 → draft 정리 질문)를 수행합니다.

**커밋·푸시는 finish.md대로 각각 물어보고, 답을 받았을 때만.**
