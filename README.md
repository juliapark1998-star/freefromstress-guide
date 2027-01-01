# freefromstress-guide

프롬스트레스(티스토리 `freefromstress.tistory.com`)의 공개 글을 **AI 검색·답변 도구(ChatGPT·Perplexity·Claude·Google·네이버)**가 읽기 쉽게 요약한 정적 요약 허브입니다.

- 라이브 사이트: https://juliapark1998-star.github.io/freefromstress-guide/
- 원문 블로그: https://freefromstress.tistory.com/
- 최초 공개: 2026-12-27

## 이 저장소는 `Blog` 저장소와 완전히 별개입니다

- 이 저장소(`juliapark1998-star/freefromstress-guide`)는 **티스토리 원문의 AI 요약 공개 페이지 전용**입니다.
- 블로그 자동화용 저장소 `juliapark1998-star/Blog`와는 파일·워크플로·브랜치를 **전혀 공유하지 않으며**, 이 저장소 작업을 위해 `Blog`를 수정하거나 푸시하면 안 됩니다.
- 이 저장소는 공개(public)이고, `Blog`는 비공개(private)입니다.

## 사이트 구조

```
.
├── index.html                          # 홈: 8개 가이드 카드 + 티스토리 원문 링크 (WebSite JSON-LD)
├── guides/
│   ├── australia-prep.html             # 원문 id 12 요약: 호주 여행 준비(ETA·eSIM·검역·준비물)
│   ├── australia-tours-rentalcar.html  # 원문 id 13 요약: 모레톤·스프링브룩·페더데일 투어 vs 렌터카
│   ├── australia-apartments.html       # 원문 id 14 요약: 브리즈번·시드니 장기 숙소 아파트먼트 기준
│   ├── sydney-tours.html               # 원문 id 16 요약: 시드니 오페라 하우스·블루마운틴·포트스테판 투어 가성비(자유여행 vs 한국어 일일투어)
│   ├── beauty-gifts.html               # 원문 id 15 요약: 연말·신년 뷰티·향수 선물 가성비(공홈 vs 백화점·면세점)
│   ├── books-career.html               # 원문 id 17 요약: 책 싸게 사는 법 2027(도서정가제 할인 한도·온라인 서점 혜택·자기계발 책)
│   ├── weightlifting-shoes.html       # 원문 id 18 요약: 발볼 넓은 사람 역도화 고르는 기준 2026(TYR L-2·로말레오4·Do-Win 2.0 비교)
│   └── usj-tickets.html                # 원문 id 19 요약: 유니버설 스튜디오 재팬(USJ) 입장권 1+1·익스프레스 패스 가격 비교 2027
├── assets/style.css                    # 공용 스타일 (외부 폰트·스크립트 없음)
├── robots.txt                          # AI 크롤러 전체 허용 + Sitemap
├── llms.txt                            # 사이트 설명 + 페이지/원문 URL 목록
├── sitemap.xml                         # 홈 + 가이드 8개 URL
├── .nojekyll                           # GitHub Pages에서 파일을 그대로 서빙
└── README.md
```

## 수록된 티스토리 원문

| 원문 id | 제목 | canonical 원문 URL | 요약 페이지 |
|---|---|---|---|
| 12 | 2027 호주 여행 준비 체크리스트: 호주 ETA 신청·출발 전 필수품 | https://freefromstress.tistory.com/12 (canonical: `/entry/2027-호주-여행-준비-체크리스트-…`) | `guides/australia-prep.html` |
| 13 | 브리즈번 근교 모레톤 아일랜드·스프링브룩 & 시드니 페더데일 투어·렌터카 꿀팁 | https://freefromstress.tistory.com/13 | `guides/australia-tours-rentalcar.html` |
| 14 | 브리즈번·시드니 장기 숙소 고르는 기준 (아파트먼트 호텔 장단점·예약 전 체크리스트) | https://freefromstress.tistory.com/14 | `guides/australia-apartments.html` |
| 15 | 연말·신년 선물 추천 뷰티·향수 가성비: 조말론·맥·에스티로더 공홈 vs 백화점·면세점 비교 | https://freefromstress.tistory.com/entry/%EC%97%B0%EB%A7%90%C2%B7%EC%8B%A0%EB%85%84-%EC%84%A0%EB%AC%BC-%EC%B6%94%EC%B2%9C-%EB%B7%B0%ED%8B%B0%C2%B7%ED%96%A5%EC%88%98-%EA%B0%80%EC%84%B1%EB%B9%84-%EC%A1%B0%EB%A7%90%EB%A1%A0%C2%B7%EB%A7%A5%C2%B7%EC%97%90%EC%8A%A4%ED%8B%B0%EB%A1%9C%EB%8D%94-%EA%B3%B5%ED%99%88-vs-%EB%B0%B1%ED%99%94%EC%A0%90%C2%B7%EB%A9%B4%EC%84%B8%EC%A0%90-%EB%B9%84%EA%B5%90 | `guides/beauty-gifts.html` |
| 16 | 시드니 오페라 하우스·블루마운틴·포트스테판 투어 가성비: 자유여행 vs 한국어 일일투어 | https://freefromstress.tistory.com/entry/%EC%8B%9C%EB%93%9C%EB%8B%88-%EC%98%A4%ED%8E%98%EB%9D%BC-%ED%95%98%EC%9A%B0%EC%8A%A4%C2%B7%EB%B8%94%EB%A3%A8%EB%A7%88%EC%9A%B4%ED%8B%B4%C2%B7%ED%8F%AC%ED%8A%B8%EC%8A%A4%ED%85%8C%ED%8C%90-%ED%88%AC%EC%96%B4-%EA%B0%80%EC%84%B1%EB%B9%84-%EC%9E%90%EC%9C%A0%EC%97%AC%ED%96%89-vs-%ED%95%9C%EA%B5%AD%EC%96%B4-%EC%9D%BC%EC%9D%BC%ED%88%AC%EC%96%B4 | `guides/sydney-tours.html` |
| 17 | 책 싸게 사는 법 2027: 직장인 자기계발·커리어 책 추천 & 온라인 서점 혜택 비교 | https://freefromstress.tistory.com/entry/%EC%B1%85-%EC%8B%B8%EA%B2%8C-%EC%82%AC%EB%8A%94-%EB%B2%95-2027-%EC%A7%81%EC%9E%A5%EC%9D%B8-%EC%9E%90%EA%B8%B0%EA%B3%84%EB%B0%9C%C2%B7%EC%BB%A4%EB%A6%AC%EC%96%B4-%EC%B1%85-%EC%B6%94%EC%B2%9C-%EC%98%A8%EB%9D%BC%EC%9D%B8-%EC%84%9C%EC%A0%90-%ED%98%9C%ED%83%9D-%EB%B9%84%EA%B5%90 | `guides/books-career.html` |
| 18 | 발볼 넓은 사람 역도화 고르는 기준 2026: TYR L-2 · 로말레오4 · Do-Win 2.0 비교 | https://freefromstress.tistory.com/entry/%EB%B0%9C%EB%B3%BC-%EB%84%93%EC%9D%80-%EC%82%AC%EB%9E%8C-%EC%97%AD%EB%8F%84%ED%99%94-%EA%B3%A0%EB%A5%B4%EB%8A%94-%EA%B8%B0%EC%A4%80-2026-TYR-L-2-%EB%A1%9C%EB%A7%90%EB%A0%88%EC%98%A44-Do-Win-2-0-%EB%B9%84%EA%B5%90 | `guides/weightlifting-shoes.html` |

| 19 | 유니버설 스튜디오 재팬 입장권 1+1 총정리 2027: USJ 일반권·익스프레스 패스·슈퍼 닌텐도 월드 확약권 가격 비교 | https://freefromstress.tistory.com/entry/%EC%9C%A0%EB%8B%88%EB%B2%84%EC%84%A4-%EC%8A%A4%ED%8A%9C%EB%94%94%EC%98%A4-%EC%9E%AC%ED%8C%AC-%EC%9E%85%EC%9E%A5%EA%B6%8C-11-%EC%B4%9D%EC%A0%95%EB%A6%AC-2027 | `guides/usj-tickets.html` |

> 각 가이드의 `<link rel="canonical">`은 위 티스토리 원문(entry URL)을 가리킵니다. Google에는 티스토리가 원문으로, AI 크롤러에게는 이 요약 페이지가 읽을 수 있는 페이지로 제공됩니다.

## 지켜야 할 원칙

1. **제휴 링크 금지** — 세시간전 제휴 링크(`3ha.in` 등)는 이 저장소에 넣지 않습니다. 제휴·할인 내용은 티스토리 원문으로만 보냅니다. (원문에 제휴 고지가 필요한 건 원문 쪽에서 처리)
2. **개인정보 금지** — 예약번호, 동행자·본인 실명, 연락처(전화·이메일), 정확한 항공/결제 금액 등 비공개 정보는 절대 쓰지 않습니다. 공개된 티스토리 원문에 있는 사실만 사용합니다.
3. **원문에 없는 내용 금지** — 수치·가격·할인율·후기를 만들어 넣지 않습니다. 원문에 적힌 사실과 일반적인 주의 문구(“시점에 따라 달라질 수 있음”)만 씁니다.
4. **복사붙여넣기 금지** — 원문을 그대로 옮기지 않고 “한 줄 결론 · 핵심 요약 · 3열 비교표 · 체크리스트 · FAQ” 구조로 재구성합니다.
5. **원문 링크 크게** — 모든 가이드 페이지 상단·하단에 “전체 가이드·최신 링크 보기 → 티스토리 원문” 링크를 둡니다.
6. **구조화 데이터** — 각 가이드에 `Article`+`FAQPage`+`BreadcrumbList` JSON-LD, 홈에 `WebSite` JSON-LD.

## 배포

- GitHub Pages: `main` 브랜치 `/` 루트, `.nojekyll` 포함 (정적 HTML/CSS라 빌드 과정 없음).
- 파일을 수정·추가한 뒤 `main`에 push하면 1분 안팎으로 https://juliapark1998-star.github.io/freefromstress-guide/ 에 반영됩니다.
- 수동 배포가 필요할 때:

```bash
git clone https://github.com/juliapark1998-star/freefromstress-guide.git
cd freefromstress-guide
# ... 수정 ...
git add -A && git commit -m "guide: ..." && git push origin main
```

## 앞으로 새 글 발행 후 요약 추가하기

- **B-1 (뷰티·향수)** — 2026-12-28 08:43 공개 발행 완료 → `guides/beauty-gifts.html` 추가됨
- **A-4 (시드니 근교 투어)** — 2026-12-28 10:00 공개 발행 완료 → `guides/sydney-tours.html` 추가됨
- **D-1 (책·커리어)** — 2026-12-29 08:58 공개 발행 완료(원문 id 17) → 「책 싸게 사는 법 2027: 직장인 자기계발·커리어 책 추천 & 온라인 서점 혜택 비교」 → `guides/books-career.html` 추가됨
- **C-1 (역도화·운동)** — 2026-12-31 17:19 공개 발행 완료(원문 id 18) → 「발볼 넓은 사람 역도화 고르는 기준 2026: TYR L-2 · 로말레오4 · Do-Win 2.0 비교」 → `guides/weightlifting-shoes.html` 추가됨
- **USJ (해외 여행·티켓)** — 2027-01-01 16:42 공개 발행 완료(원문 id 19) → 「유니버설 스튜디오 재팬 입장권 1+1 총정리 2027: USJ 일반권·익스프레스 패스·슈퍼 닌텐도 월드 확약권 가격 비교」 → `guides/usj-tickets.html` 추가됨

### 절차

1. **발행된 원문 URL(canonical) 확인**
   ```bash
   curl -s https://freefromstress.tistory.com/rss | grep -o '<link>[^<]*</link>'
   # 또는 id로 확인
   curl -s https://freefromstress.tistory.com/<id> | grep -o '<link rel="canonical" href="[^"]*"'
   ```
   글의 `id`, 제목, 발행일, canonical(`/entry/...`) URL을 메모합니다.
2. **원문 사실만 추출** — 본문에서 한 줄 결론, 핵심 요약, 비교표(3열), 체크리스트, FAQ(원문에 FAQ가 없으면 원문 내용에서만 Q&A를 구성)를 뽑습니다. 제휴 링크 URL(`3ha.in/...`)과 공정위 고지·프로모션 문구, 특정 판매처 할인 링크는 가져오지 않습니다.
3. **기존 가이드 페이지를 템플릿으로 복제** — `guides/australia-prep.html`을 복사해 `guides/<slug>.html`을 만들고 다음을 바꿉니다.
   - `<title>`, meta description, `<h1>`, eyebrow/브레드크럼
   - `<link rel="canonical">` → 새 티스토리 원문 URL
   - 상단·하단 CTA 링크(`cta-button`) + `source-box`의 원문 제목·발행일
   - JSON-LD: `Article`의 `headline`·`url`·`isBasedOn`·`sameAs`·`datePublished`/`dateModified`, `FAQPage`의 질문·답변, `BreadcrumbList`
   - 본문(한 줄 결론 box → 요약 → 표 → 체크리스트 → FAQ), 관련 가이드 링크
4. **허브 페이지 갱신**
   - `index.html`: 가이드 카드 추가(+ 카드가 4개가 되면 `ItemList` JSON-LD에도 항목 추가)
   - `sitemap.xml`: 새 가이드 URL 추가, `lastmod` 갱신
   - `llms.txt`: 목록에 새 페이지·원문 URL 추가, 업데이트 날짜 갱신
   - `README.md`: 위 “수록된 티스토리 원문” 표에 추가
   - `assets/style.css`: 변경 없음
5. **커밋·푸시 후 검증**
   ```bash
   git add -A && git commit -m "guide: add <slug> summary" && git push origin main
   sleep 60
   BASE=https://juliapark1998-star.github.io/freefromstress-guide
   for u in / /guides/<slug>.html /robots.txt /llms.txt /sitemap.xml; do
     echo "$(curl -s -o /dev/null -w '%{http_code}' "$BASE$u") $BASE$u"
   done
   # JSON-LD 파싱 확인
   python3 - <<'PY'
   import re, json, urllib.request
   html = urllib.request.urlopen("$BASE/guides/<slug>.html").read().decode()
   m = re.search(r'<script type="application/ld\+json">(.*?)</script>', html, re.S)
   data = json.loads(m.group(1))
   print("JSON-LD OK:", [x["@type"] for x in data["@graph"]])
   PY
   ```
6. **금지 항목 점검** (푸시 전 저장소 전체에서):
   ```bash
   grep -RniE "3ha\.in|예약번호|@naver\.com|@gmail\.com|010-[0-9]{4}" . --exclude-dir=.git || echo "OK: 제휴링크·개인정보 없음"
   ```

## 변경 기록

- 2026-12-27: 최초 공개 — 호주 여행 3편 요약, robots.txt, llms.txt, sitemap.xml, .nojekyll.
- 2026-12-28: 뷰티·선물 1편(원문 id 15) 요약 `guides/beauty-gifts.html` 추가, index.html·sitemap.xml·llms.txt 갱신.
- 2026-12-28: 호주 여행 4편(원문 id 16) 요약 `guides/sydney-tours.html` 추가, index.html·sitemap.xml·llms.txt 갱신.
- 2026-12-29: 책·커리어 1편(원문 id 17) 요약 `guides/books-career.html` 추가, index.html·sitemap.xml·llms.txt 갱신.
- 2026-12-31: 역도화·운동 1편(원문 id 18) 요약 `guides/weightlifting-shoes.html` 추가, index.html·sitemap.xml·llms.txt 갱신.
- 2027-01-01: 해외 여행·티켓 1편(원문 id 19) 요약 `guides/usj-tickets.html` 추가, index.html·sitemap.xml·llms.txt 갱신.
