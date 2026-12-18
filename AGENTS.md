# AGENTS.md

Panduan untuk AI agent yang bekerja di repo ini (versi PRD + UX Skill).

## Konteks proyek
Prototype web pembayaran UKT InfoKHS dengan dua item, HER dan UTS (masing-masing Rp 2.900.000). Masalah awal: menekan item berulang menambah nominal, dan HER dan UTS menyatu dalam satu baris. Detail ada di `README.md` (PRD).

## Baca dulu (urutan)
1. `README.md`: PRD
2. `UX-SPEC.md`: spesifikasi UX
3. `DESIGN-SYSTEM.md`: warna, tipografi, komponen
4. `INTERACTION-SPEC.md`: perilaku dan status tiap halaman
5. `ACCEPTANCE-CRITERIA.md`: kriteria diterima
6. `ux-skill/SKILL.md`: prinsip UX dan daftar periksa

## Struktur
- `index.html`, `konfirmasi.html`, `pilih-bank.html`, `nomor-va.html`: 4 halaman
- `app.js`: logika dan pilihan antar halaman (sessionStorage)
- `style.css`: gaya, mengikuti `DESIGN-SYSTEM.md`
- `CHANGELOG.md`: catatan perubahan
- `PERBANDINGAN.md`: perbandingan PRD Only dan PRD + UX Skill

## Aturan kerja
1. Total pembayaran selalu dihitung dari item terpilih. Jangan mengubah ini.
2. Ubah sedikit demi sedikit, satu prinsip UX per perubahan.
3. Setiap perubahan dicatat di `CHANGELOG.md` beserta alasannya.
4. Bahasa antarmuka: Bahasa Indonesia, istilah UKT, HER, UTS.
5. Jangan menambah dependensi. Tetap HTML, CSS, dan JavaScript biasa.
6. Warna, ukuran, dan komponen baru harus didaftarkan dulu di `DESIGN-SYSTEM.md`.
7. Perilaku baru harus ditulis di `INTERACTION-SPEC.md` dan punya kriteria di `ACCEPTANCE-CRITERIA.md`.

## Menjalankan
Buka `index.html` di browser, atau jalankan `python3 -m http.server` lalu buka `http://localhost:8000`.

## Selesai berarti
Semua kriteria di `ACCEPTANCE-CRITERIA.md` terpenuhi dan alur dari pilih item sampai nomor VA berjalan tanpa error.
