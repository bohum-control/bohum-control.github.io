# 보험교통정리 · 최신 자료실 (GitHub Pages)

`https://bohum-control.github.io/` 로 서비스되는 보험교통정리 자료실입니다.
이 주소 하나만 열어 두면 항상 최신 버전의 자료로 자동 반영됩니다.

## 폴더 구성

| 경로 | 설명 |
| --- | --- |
| `index.html` | 자료실 포털 (메인 화면 · 카드 3개 · 개인정보 안내) |
| `guidebook.html` | 증권 가이드북 12장 웹 뷰어 (A4 세로 인쇄 / PDF 저장 전용 인쇄 CSS 포함) |
| `assets/guidebook/page-01.png` ~ `page-12.png` | 가이드북 12장 이미지 (인쇄·카톡용 PDF를 180dpi로 렌더) |
| `certificate.html` | 증권지 자동생성기 (P1·P2·P3) — `보험교통정리_PC용_증권지_자동생성기.html` 원본 + 인쇄 시 숨겨지는 `← 자료실로` 링크 |
| `disclosure.html` | 고지사항 확인 증서 자동생성기 (P11) — `보험교통정리_PC용_고지확인서_자동생성기.html` 원본 + 인쇄 시 숨겨지는 `← 자료실로` 링크 |
| `analyzer.html` | 보장분석 PDF 해석기 — PDF를 Gemini API(본인 키, 브라우저에만 저장)로 읽어 계약 요약·44개 표준 담보·잘린 특약 풀네임·약관 지급조건 정리. `샘플 보기`로 API 키 없이 화면 확인 가능. |
| `ta.html` | TA 실전 콜보드 — `downloads/ta-scripts/보험교통정리_TA_실전_콜보드.html` 원본 + 헤더 `← 자료실` 링크 |
| `files/보험교통정리_증권가이드북_12p_인쇄카톡용.pdf` | 인쇄·카톡용 PDF (A4 12쪽 · 300dpi) |
| `files/보험교통정리_증권가이드북_12p_입력용.pdf` | PC 입력용 PDF (AcroForm 입력칸 142개) |
| `files/보험교통정리_증권가이드북_12p_편집용.pptx` | 편집용 PPTX (12슬라이드) |
| `.nojekyll` | GitHub Pages의 Jekyll 처리 생략 (그대로 정적 파일로 서비스) |
| `README.md` | 이 문서 |

## 업데이트 방법

로컬 작업 폴더: **`/workspace/sites/bohum-control.github.io/`**

1. 원본 완성 파일이 있는 `downloads/policy-cover-2026-12/final/` 에서 새 버전을 받아 아래처럼 교체합니다.
   - `보험교통정리_PC용_증권지_자동생성기.html` → `certificate.html`
   - `보험교통정리_PC용_고지확인서_자동생성기.html` → `disclosure.html`
   - 가이드북 3종 → `files/` (같은 파일명으로 교체)
   - 가이드북이 바뀌면 `인쇄카톡용.pdf`를 180dpi PNG로 다시 렌더해 `assets/guidebook/page-01.png` ~ `page-12.png` 를 갱신
   - `index.html` 의 `최종 업데이트: 2026-12-31` 배지 날짜를 바꿉니다.
2. `certificate.html` · `disclosure.html` 을 새 원본으로 통째로 교체한 경우에는 `← 자료실로` 링크(`back-hub`)를 다시 넣어 줍니다. (원본 HTML 안 `.panel-head` 의 `.ph-sub` 아래 한 줄 + `</style>` 앞 CSS 한 블록)
3. 커밋·푸시하면 1~2분 안에 `https://bohum-control.github.io/` 에 자동 반영됩니다.

```bash
cd /workspace/sites/bohum-control.github.io
git add -A
git commit -m "자료 업데이트 YYYY-MM-DD"
git push
```

## 원칙

- **민감한 고객 개인정보(실제 고객 이름·병력·증권번호·주민등록번호·자택 주소·API 키 등)는 절대 커밋하지 않습니다.**
- 공개 가능한 업무 정보(브랜드명 `보험교통정리`, `@bohum_control`, 대표 연락처 010-6633-9467, 공개 홍보 링크)만 넣습니다.
- 생성기 페이지에 입력한 고객 정보는 서버로 전송되지 않고 브라우저(localStorage)에만 저장됩니다.
- `index.html` · `guidebook.html` 에는 `<meta name="robots" content="noindex,nofollow">` 가 들어 있어 검색엔진에 노출되지 않습니다.
