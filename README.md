# 강남 다미아 (江南ダミア / Gangnam Damia) GitHub Pages 안내 사이트

일본어·영어·중국어(간체) 여행자를 위한 **강남 다미아** 안내/가이드 정적 사이트 패키지입니다.
빌드 도구(npm 등) 없이 HTML·CSS가 한 파일에 들어 있어서, 이 폴더를 그대로 GitHub에 올리면 끝납니다.
각 언어 페이지는 `https://privatenote.kr/ja/`, `/en/`, `/zh/` 공식 페이지로 바로 연결됩니다.

## 파일 구성

| 파일 | 용도 |
|---|---|
| `index.html` | 다국어 허브(언어 선택 + 공식 페이지 바로가기 + 연락처) |
| `ja/index.html` | 일본어 「ソウル江南ナイトライフ＆プライベートKTV クイックガイド」 |
| `en/index.html` | 영어 "Gangnam Nightlife & Private KTV Quick Guide" |
| `zh/index.html` | 중국어 간체 「首尔江南夜生活与私人KTV速览指南」 |
| `sitemap.xml` | 사이트맵 (4개 URL + hreflang) |
| `robots.txt` | 크롤링 허용 + 사이트맵 주소 |

포함된 공통 정보(검증된 것만): 상호 `강남 다미아 / 江南ダミア / Gangnam Damia`, 영업시간 `18:00–05:00`, 위치 `서울 강남역 도보권 · 역삼동`, 프라이빗 KTV. 고객 연락처는 LINE `aaa1492`, Telegram `https://t.me/woojung24`, WeChat `karaoke6974`, 전화 `+82 10-4574-4231` 4개뿐입니다.
**가격·금액은 어느 페이지에도 없습니다.** 요금은 "인원·도착 시간·주류 선택에 따라 달라지며 메시지 문의 시 확정 안내"로만 적혀 있으니, 이 문구를 가격표로 바꾸지 마세요.

---

## 3분 배포: GitHub Pages 올리기

1. **저장소 만들기** — GitHub 오른쪽 위 `+` → **New repository**.
   - 이름: `gangnam-damia-guide` (원하는 이름 가능. 단, 아래 3번의 URL과 같아야 함)
   - 공개: **Public** 선택 → **Create repository**.
2. **파일 올리기** — 새 저장소 화면의 **uploading an existing file** 링크를 누르고, 이 폴더(`gangnam-damia-guide`) **안의 내용물 전체**(`index.html`, `ja/`, `en/`, `zh/`, `sitemap.xml`, `robots.txt`, `README.md`)을 드래그해서 올린 뒤 **Commit changes**.
   - 폴더 구조(`ja/index.html` 등)가 그대로 유지돼야 합니다. 웹 업로드가 폴더를 안 잡으면 아래 git 방법을 쓰세요.
   ```bash
   cd gangnam-damia-guide
   git init
   git add .
   git commit -m "Add Gangnam Damia guide site"
   git branch -M main
   git remote add origin https://github.com/<본인아이디>/gangnam-damia-guide.git
   git push -u origin main
   ```
3. **Pages 켜기** — 저장소 **Settings → Pages** → *Build and deployment*에서
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / `/ (root)` → **Save**
   - 1~2분 뒤 위쪽에 `Your site is live at https://<본인아이디>.github.io/gangnam-damia-guide/` 주소가 뜹니다.
4. **주소 확인** — `https://<본인아이디>.github.io/gangnam-damia-guide/`, `.../ja/`, `.../en/`, `.../zh/` 네 주소를 열어 확인합니다.

> 저장소 이름을 `<본인아이디>.github.io`로 만들면 사용자 사이트가 되어 주소가 `https://<본인아이디>.github.io/`가 되고, `robots.txt`도 정식으로 동작합니다. 이 경우 아래 치환 시 경로(`/gangnam-damia-guide/`)를 빼고 `https://<본인아이디>.github.io/`로 바꿉니다.

---

## 배포 후 꼭 할 일: 플레이스홀더 주소 치환

지금 모든 파일에는 아래 가짜 주소가 들어 있습니다(검색엔진 canonical·hreflang·og:url·구조화 데이터·사이트맵용).

```
https://gangnam-damia.github.io/
```

저장소가 살아나면 아래 두 값을 **전체 파일에서 한 번에 찾아 바꾸기** 하세요.

| 찾을 값 | 바꿀 값 |
|---|---|
| `YOUR-GITHUB-USER` | 본인 GitHub 아이디 |
| `gangnam-damia-guide` | 저장소 이름 (URL 경로와 같게) |

- 바꿔야 할 파일: `index.html`, `ja/index.html`, `en/index.html`, `zh/index.html`, `sitemap.xml`, `robots.txt` (총 6개).
- VS Code 라면 폴더를 열고 `Ctrl/Cmd + Shift + H` → 찾기에 `YOUR-GITHUB-USER`, 바꾸기에 아이디 → **Replace All**, 이어서 `gangnam-damia-guide`도 같은 방법으로.
- 셸에서 한 번에:
  ```bash
  # macOS
  sed -i '' 's/YOUR-GITHUB-USER/<아이디>/g; s/gangnam-damia-guide/<저장소이름>/g' index.html ja/index.html en/index.html zh/index.html sitemap.xml robots.txt
  # Linux
  sed -i 's/YOUR-GITHUB-USER/<아이디>/g; s/gangnam-damia-guide/<저장소이름>/g' index.html ja/index.html en/index.html zh/index.html sitemap.xml robots.txt
  ```
- 바꾼 뒤 다시 커밋/푸시하면 1~2분 안에 반영됩니다.

### 검색 노출 마무리

- **Google Search Console** → URL 접두어 방식으로 `https://<아이디>.github.io/<저장소이름>/` 속성 추가 → **Sitemaps**에 `sitemap.xml` 제출.
  - 프로젝트 페이지(`/<저장소이름>/`)에서는 루트의 `robots.txt`를 크롤러가 읽지 않으므로, 검색 콘솔에 사이트맵을 직접 넣는 것이 확실합니다.
- 공개 후 각 페이지에서 `Ctrl+U`(소스 보기)로 `YOUR-GITHUB-USER`가 남아 있지 않은지 확인하세요.

---

## 수정할 때 참고

- **연락처·영업시간 변경**: 4개 HTML에서 해당 숫자/ID를 모두 검색해 바꿉니다. WeChat 복사 버튼은 `data-gd-copy="karaoke6974"`, 토스트 문구, 표시 문구, JSON-LD(구조화 데이터)까지 같이 확인.
- **공식 주소 변경**: `https://privatenote.kr/ja/`, `/en/`, `/zh/` 링크를 검색해 교체.
- **가격은 넣지 않기**: 페이지·메타·구조화 데이터 어디에도 금액을 넣지 않습니다.
- **디자인**: 색·버튼 등 공통 스타일은 각 HTML `<head>` 안 `<style>`에 그대로 들어 있습니다(외부 CSS/폰트 요청 없음).
- **HTML 검증**: `tidy -errors -q index.html` 등으로 태그 균형을 확인할 수 있습니다.
