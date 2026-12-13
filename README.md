# 교범 서고 (BARD)

- `index.html` — 교범 목록. 교범을 누르면 확인 창이 뜨고, PDF를 새 탭에서 엽니다.
- PDF: MILMAN Supabase 공개 버킷 `manuals` (DOD Dictionary는 이 저장소의 `pdf/`에 있음)
- `.github/workflows/keepalive.yml` — Supabase 무료 플랜 자동 정지 방지(3일마다 manuals 버킷 조회)

## 교범 추가
`index.html`의 `MANUALS` 목록에 한 줄 추가. Supabase에 올린 PDF는 `id`가 파일명(`id.pdf`), 저장소에 올린 PDF는 `"url": "pdf/파일.pdf"`를 적습니다.
