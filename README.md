# 교범 서고 (BARD)

- `index.html` — 교범 목록. 교범을 누르면 확인 창이 뜨고, PDF를 새 탭에서 엽니다.
- `pdf/` — 교범 PDF (파일명 = 목록의 `id` + `.pdf`)
- `.github/workflows/keepalive.yml` — MILMAN Supabase 무료 플랜 자동 정지 방지(3일마다 manuals 버킷 조회). 이 사이트는 더 이상 Supabase를 쓰지 않음.

## 교범 추가
1. `pdf/`에 `id.pdf` 이름으로 PDF 넣기 (한 파일 100MB 이하)
2. `index.html`의 `MANUALS` 목록에 `{"id": "...", "number": "...", "title": "...", "category": "...", "desc": "..."}` 한 줄 추가
