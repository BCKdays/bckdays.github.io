# uisung1.github.io

백의성(@uisung1)의 개인 홈페이지입니다. GitHub Pages로 `https://uisung1.github.io/` 에서 열립니다.

## 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 페이지 전체 (내용 + 스타일이 한 파일에 들어 있습니다) |
| `.nojekyll` | GitHub Pages가 파일을 그대로 올리도록 하는 빈 파일 |

## 고치는 법

거의 모든 수정은 `index.html` 하나로 끝납니다.

- **글 내용** — `<main>` 안의 각 `<section>` 문단을 고치면 됩니다. `About`, `Interests`, `Projects`, `Links` 순서입니다.
- **이름·한 줄 소개** — `<header class="hero">` 안의 `<h1>`, `<p class="handle">`, `<p class="intro">`.
- **색·간격·글꼴** — 파일 위쪽 `<style>` 의 `:root` 변수만 바꾸면 전체에 반영됩니다. (`--bg`, `--text`, `--accent`, `--maxw` 등)
- **다크 모드** — 기기 설정을 따르며, 색은 `@media (prefers-color-scheme: dark)` 안에서 따로 지정합니다.
- **프로젝트 카드** — `Projects` 섹션의 `<article class="card">` 를 복사해 늘리거나 지우면 됩니다.
- **링크 추가** — `Links` 섹션의 `<li>` 를 복사해 `href` 만 바꾸면 됩니다.

## 반영 방법

수정한 파일을 이 저장소의 `main` 브랜치에 올리면 1분 안에 사이트에 반영됩니다.

## 참고

- 페이지에 전화번호, 생년월일, 주소 같은 개인정보는 넣지 않았습니다. 공개 페이지이므로 필요할 때만 직접 추가하세요.
- 저장소는 공개(public)입니다. GitHub Pages 무료 사용 조건이기도 합니다.
