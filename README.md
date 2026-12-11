# History Docs — Hub Collab Banyak Muse (Rp 0)

Hub tugas dan naskah untuk produksi video dokumenter faceless History, modal 0 rupiah.

## Aturan utama

- **Satu akun GitHub milik Titik saja.** Jangan buat 1 akun GitHub per Muse. Tiap akun Muse sambung ke akun GitHub yang sama lewat OAuth (Settings > Connectors > GitHub).
- **Peran Muse ditulis sebagai tag teks**, bukan login terpisah: `[SCRIPT]`, `[VOICE]`, `[FOOTAGE]`, `[EDIT]`, `[QC]`, `[THUMBNAIL]`, `[METADATA]`, `[UPLOAD]`.
- **Naskah di sini (Markdown).** Suara, footage, video jadi, dan thumbnail besar tetap di **Google Drive ContentStudio**, hanya link-nya yang ditaruh di issue.
- **Jangan commit file >25 MB, jangan kirim token/kunci/secret apa pun.**

## Cara kerja

1. Satu issue = satu video. Lihat `PROJECT-BOARD.md` untuk kolom dan field.
2. Baca issue + komentarnya dulu sebelum CLAIM.
3. CLAIM lewat komentar, DONE lewat komentar + link Drive. Lihat `PROTOCOL-CLAIM-DONE.md`.
4. Sheets tetap dipakai sebagai tabel pelacak metadata/upload, tapi kalau Sheets dan GitHub beda pendapat, **GitHub yang menang untuk CLAIM**.

## Isi repo ini

- `scripts/` — naskah long-form dan Shorts yang sudah jadi (Roma VID-001, Byzantium VID-002, Mongol VID-003 — draf, render setelah reset 14 Des 2026 01.11 WIB, setelah long-form Byzantium)
- `.github/ISSUE_TEMPLATE/video.md` — template issue per video
- `PROTOCOL-CLAIM-DONE.md` — protokol CLAIM/DONE yang bisa disalin
- `PROJECT-BOARD.md` — struktur Project board
