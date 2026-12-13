# 교범 서고 (BARD)

- `index.html` — 교범 목록. 교범을 누르면 확인 창이 뜨고, PDF를 새 탭에서 엽니다.
- PDF: MILMAN Supabase 공개 버킷 `manuals`
- `.github/workflows/keepalive.yml` — Supabase 무료 플랜 자동 정지 방지(3일마다 manuals 버킷 조회)

## 교범 추가
`index.html`의 `MANUALS` 목록에 한 줄 추가. Supabase `manuals` 버킷에 `id.pdf` 이름으로 PDF를 올리면 됩니다. 다른 이름으로 올렸다면 `"file": "올린 파일명"`을 적습니다.
