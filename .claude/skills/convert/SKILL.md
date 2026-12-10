---
name: convert
description: drafts/의 기존 md 파일(또는 폴더)을 Hugo 블로그 규칙에 맞는 글(페이지 번들)로 변환한다(모드 A). 사용자가 /convert로 직접 실행할 때만.
argument-hint: <drafts의 md 파일 또는 폴더> [이번 변환에만 적용할 추가 지시]
disable-model-invocation: true
allowed-tools: Bash(git add:*) Bash(git commit:*) Bash(git push:*) Bash(git pull:*) Bash(hugo:*) Bash(python3 .claude/skills/blog-lint/scripts/scan.py:*)
---

# /convert — 기존 md를 블로그 규칙으로 변환 (모드 A)

규칙의 기준은 저장소 루트 `CLAUDE.md`입니다. 공통 마무리 단계는 [../write/finish.md](../write/finish.md)를 따릅니다.

## 지금 상태 (실행 시점에 자동으로 채워짐)

drafts:
!`ls -1 drafts 2>/dev/null || echo "(drafts 없음)"`

기존 섹션(카테고리 = 폴더):
!`find content -name _index.md -not -path content/_index.md 2>/dev/null | sed 's#^content/##; s#/_index.md$##' | sort | tr '\n' ' ' || true`

## 인자

- `$ARGUMENTS`의 **첫 토큰 = 변환 대상**(drafts의 md 파일 또는 폴더), 그 뒤 텍스트 = **이번 변환에만 적용할 추가 지시**.
- 대상이 없거나 목록에 없으면 목록을 보여 주고 묻습니다.

## 순서

1. 대상 md를 읽습니다(폴더면 안의 md와 이미지).
2. **나누기 판단 — 변환 전에 먼저 제안하고 확인받기**: 검색 의도가 다른 주제가 둘 이상이면 글마다 제목·slug·섹션·내용을 표로 제안(같은 `series` + 내부 링크). 너무 짧은 조각은 떼지 않음. 한 글이 맞으면 이유 한 줄 후 진행.
3. 카테고리 판단 — 위 기존 섹션 우선 재사용, 없을 때만 새 섹션 + `_index.md`.
4. CLAUDE.md 규칙으로 변환: front matter(`title`·`date`·`tags`·`description`, `categories` 없음, 나눈 글이면 `series`), `##`부터 이모지 헤더, 상단 2~3문장 요약, 해라체(~이다/~한다), 코드 언어 태그, 규모별 변형은 한 곳에, `## 📚 참고`. 원문의 내용·절차·코드는 줄이지 않습니다.
5. `content/<섹션>[/<하위>]/<slug>/index.md` 페이지 번들로 생성, 이미지는 번들로 복사 후 상대경로 참조.
6. [../write/finish.md](../write/finish.md)의 마무리(lint → 보고 → 커밋 질문 → 푸시 질문 → draft 정리 질문)를 수행합니다.

**커밋·푸시는 finish.md대로 각각 물어보고, 답을 받았을 때만.**
