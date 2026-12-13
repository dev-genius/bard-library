# 교범 서고 (BARD)

- `index.html` — 교범 목록·PDF 열람 + 용어사전(31개)
- PDF: MILMAN Supabase 공개 버킷 `manuals`
- `lexicon/` — 옵시디언 04_Lexicon 노트 복사본 (`index.json`은 목록)
- `.github/workflows/keepalive.yml` — Supabase 무료 플랜 자동 정지 방지(3일마다 manuals 버킷 조회)

## 용어 추가
1. `lexicon/`에 `용어.md` 넣기
2. `lexicon/index.json`에 `{"file":"용어","ko":"한글명","aliases":[...]}` 한 줄 추가
