# 일상의 가이드 — 인스타그램 카드뉴스 시리즈

농업·소상공인·일상을 위한 인스타그램 카드뉴스 3개 시리즈, 총 30장.
HTML 템플릿 + 콘텐츠 JSON 분리 구조로, 디자인은 그대로 두고 콘텐츠만 갈아끼우면 새 시리즈가 자동 생성됩니다.

**갤러리**: https://instagram-cardnews-life.vercel.app

## 시리즈

| # | 시리즈 | 주제 | 타겟 | 출력 |
|---|--------|------|------|------|
| 01 | 농부의 하루 | 스마트폰 직거래 7단계 | 청년농부·귀농인·소규모 농가 | `output/farming/` |
| 02 | 사장님 노트 | 단골 늘리는 SNS 운영법 | 자영업자·카페·식당 | `output/smallbiz/` |
| 03 | 오늘의 작은 습관 | 월 10만 원 절약 7가지 | 직장인·1인 가구·청년 | `output/daily/` |

## 기술 스택

- **Playwright** (chromium headless) — HTML → 1080×1350 PNG 캡처
- **Pretendard Variable** — 한국어 가변 폰트
- **CSS 변수** — 디자인 토큰 (네이비/골드/아이보리)
- **Vercel** — 정적 갤러리 호스팅

## 사용법

```bash
npm install
npx playwright install chromium

# 시리즈별 생성
node scripts/generate.js content/cards-farming.json   # 농부의 하루
node scripts/generate.js content/cards-smallbiz.json  # 사장님 노트
node scripts/generate.js content/cards-daily.json     # 오늘의 작은 습관
```

출력 폴더는 입력 파일명에서 자동 도출됩니다 (`cards-XX.json` → `output/XX/`).

## 새 시리즈 추가하기

1. `content/cards-새주제.json` 작성 (10장: cover 1 + content 8 + cta 1)
2. `node scripts/generate.js content/cards-새주제.json` 실행
3. `output/새주제/`에 PNG 10장이 생성됩니다

각 카드 타입의 필수 필드는 `templates/*.html`의 `{{key}}` 자리표시자를 참고하세요.

## 카드 타입

| type | 사용 | 필수 필드 |
|------|------|----------|
| `cover` | 1번 | badge, title, subtitle, highlight |
| `content` | 2~9번 | number, subtitle, title, body |
| `cta` | 10번 | title, subtitle, homepage, email, book |

`mission`, `challenge` 타입도 추가 사용 가능 (`templates/mission.html`, `templates/challenge.html`).

## 디자인 시스템

- 네이비 `#1a2332` · 골드 `#d4af37` · 아이보리 `#f5f1e8`
- 표지·CTA = 다크 베이스 (임팩트), 본문 = 라이트 베이스 (가독성)
- 본문 카드에 `number`(시리즈 내 순번)와 `page`(전체 슬라이드 번호) 이중 인덱스

## 라이선스

MIT — 자유롭게 포크해서 본인의 타겟/톤에 맞게 콘텐츠 JSON만 교체해 사용하세요.
