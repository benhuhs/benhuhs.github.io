# benhuhs.log

https://benhuhs.github.io

테마 없이 직접 만든 Jekyll 블로그. GitHub Pages 기본 빌드로 배포.

## 글 쓰기

1. `_drafts/template.md`를 복사
2. 카테고리 폴더 안에 `_posts/<slug>/2026-11-21-제목.md` 형식으로 저장 (예: `_posts/ctf/2026-11-21-제목.md`)
3. 머리말의 `category`를 저장한 폴더와 같은 slug로 지정

폴더는 정리용이고, 글이 어느 카테고리에 보일지는 머리말의 `category`로 정해진다.

| slug | 카테고리 |
| --- | --- |
| dev | 개발 |
| ctf | CTF / Wargame |
| bugbounty | Bug Bounty |
| techdocs | 블로그 / 기술문서 |
| paper | 논문 / 컨퍼런스 |
| contest | 공모전 / 자격증 |
| security-news | 보안이슈 |

## 구조

- `_data/categories.yml` 카테고리 이름·설명
- `_layouts/` 홈, 카테고리, 글, 일반 페이지 틀
- `assets/css/style.css` 색상·글꼴은 맨 위 `:root` 변수에서 변경
- `about.html` 소개 페이지
