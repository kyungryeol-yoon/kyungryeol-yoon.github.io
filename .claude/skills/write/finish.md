# 공통 마무리 (/write·/convert)

글(들)을 만든 뒤 아래를 순서대로 합니다.

## 1. lint 자동 실행

만든 번들 폴더마다 실행합니다.

```bash
python3 .claude/skills/blog-lint/scripts/scan.py content/<섹션>/<slug>
```

- 🔴 ERROR·🟠 WARN이 **방금 만든 글**에서 나오면 바로 고치고 다시 실행해 0건을 확인합니다(내가 만든 글이라 확인 없이 고쳐도 됨).
- 다른 기존 글의 문제는 고치지 말고 보고만 합니다.
- 🔵 INFO는 참고만.

## 2. 보고

- 만든 파일 경로(= URL), 복사한 이미지, 새로 만든 섹션(`_index.md`)이 있으면 함께.
- 나눈 글이면 series 이름과 글 순서.
- lint 결과(고친 것 포함)를 한 줄로.

## 3. 커밋 질문

- 보고 끝에 묻습니다: "이 글을 커밋할까요?" — **그렇다고 답할 때만** 진행.
- 먼저 빌드 확인(실패하면 커밋하지 않고 보고):

```bash
hugo --gc --minify --quiet --destination "$(mktemp -d)"
```

- **방금 만든 것만** 올립니다 — 글 번들 폴더(이미지 포함)와 새로 만든 섹션 `_index.md`. `git add -A`·`git add .` 금지(사용자가 따로 고치던 파일이 섞임).

```bash
git add content/<섹션>/<slug> [content/<새섹션>/_index.md]
git commit -m "content: <글 제목 핵심>"          # 여러 편이면 "content: <시리즈명> 1~N편"
```

- 메시지 형식은 기존 기록을 따름(`content: …`, 테마 수정은 `feat(theme)`/`style(theme)`).

## 4. 푸시(배포) 질문

- 커밋 후 따로 묻습니다: "푸시해서 블로그에 배포할까요?" — 푸시하면 GitHub Actions가 바로 공개 배포하므로 **반드시 한 번 더 확인**.
- 그렇다고 하면:

```bash
git push origin main
```

- 거절되면(원격이 앞서 있음) **강제 푸시 금지** — `git pull --rebase origin main` 후 충돌이 없을 때만 다시 푸시, 충돌이 있으면 멈추고 보고.
- 푸시 후 배포 확인 방법 안내: GitHub Actions(`hugo.yml`) 실행 결과, 몇 분 뒤 글 URL.

## 5. draft 정리 질문

- 그 draft의 내용이 **모두** 글로 옮겨졌으면 묻습니다: "`drafts/<폴더>`를 휴지통으로 옮길까요?"
- **사용자가 그렇다고 답할 때만** 옮깁니다. 영구 삭제(`rm`) 금지, 휴지통으로:

```bash
mv drafts/<폴더> ~/.Trash/<폴더>-$(date +%Y%m%d)
```

- 나눈 글 중 일부만 썼으면 남은 주제를 알려 주고 draft는 그대로 둡니다.
