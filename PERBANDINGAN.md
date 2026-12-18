# Perbandingan: PRD Only dan PRD + UX Skill

Dua repo memakai PRD yang sama dan logika yang sama. Perbedaannya ada pada dokumen UX dan tampilan.

## Ringkasan

| Aspek | PRD Only | PRD + UX Skill |
|---|---|---|
| Jumlah halaman | 6 | 4 |
| Halaman | `index`, `item-terpilih`, `daftar-item`, `konfirmasi`, `pilih-bank`, `nomor-va` | `index`, `konfirmasi`, `pilih-bank`, `nomor-va` |
| Tampilan | Hitam putih | Satu warna aksen (biru), kartu bersudut 12px |
| Tanda item terpilih | Label "Terpilih" (kontras hitam) | Label "Terpilih" dengan tanda centang dan warna |
| Pesan status | Teks petunjuk pada halaman 2 | Pesan status tiap tekanan, termasuk "sudah terpilih, nominal tidak berubah" |
| Indikator tahap | Teks "Langkah n dari 5" | Teks "Langkah n dari 4" dan 4 segmen indikator |
| Total | Di bilah bawah | Di bilah bawah yang menempel (sticky) |
| Tombol lanjut belum aktif | Nonaktif tanpa keterangan | Nonaktif dengan keterangan alasan |
| Fokus keyboard | Garis biru | Garis tebal gelap, fokus kembali ke item setelah ditekan |
| Dokumen | README, CHANGELOG | README, CHANGELOG, AGENTS, UX-SPEC, DESIGN-SYSTEM, INTERACTION-SPEC, ACCEPTANCE-CRITERIA, `ux-skill/SKILL.md` |
| Logika total | Dihitung dari item terpilih | Sama |

## Yang sama
- Total dihitung dari item terpilih, jadi menekan item berulang tidak menambah nominal.
- Alur bisnis: pilih HER dan UTS, konfirmasi, pilih bank, nomor VA.

## Hasil pengujian pengguna
- **PRD Only:** diuji 10 pengguna, 10 dari 10 selesai, rata-rata 30 detik, salah tekan 0 (lihat `UX-SPEC.md`).
- **PRD + UX Skill:** belum diuji dengan pengguna, sehingga belum ada angka pembanding. Perbedaan di atas adalah perbedaan rancangan, bukan hasil uji.

## Catatan
Keduanya sama-sama belum memiliki indikator proses setelah item ditekan (temuan pengujian PRD Only).
