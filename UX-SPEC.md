# UX-SPEC.md

Spesifikasi UX prototype pembayaran UKT InfoKHS. Sumber: Worksheet 5 sampai 9, 12, dan 13.

## 1. Pengguna
Mahasiswa aktif UMM yang pernah membayar HER dan UTS sekaligus lewat InfoKHS dan memperoleh nomor VA. Persona (nama samaran): **Raka**.
- Goal: membayar UKT sampai memperoleh VA dengan benar, yakin pilihan dan total sesuai.
- Behavior: memeriksa total berkali-kali, mengulang proses bila ragu atau salah tekan.
- Pain point: HER dan UTS sulit dibedakan, tidak ada tanda pilihan masuk, takut salah bayar.

## 2. Masalah utama
1. Nominal bertambah saat item yang sama ditekan berulang (observasi penulis: 4 kali tekan menjadi Rp 11.600.000).
2. HER dan UTS menyatu dalam satu baris (U1, U2, U4, U5 pada kuesioner terbuka).
3. Tidak ada umpan balik bahwa pilihan sudah masuk, sehingga pengguna ragu dan mengulang dari awal.

## 3. Kebutuhan UX

| Insight | Kebutuhan pengguna | Persyaratan UX |
|---|---|---|
| Nominal bertambah | Nominal tidak berubah karena tekanan berulang | Nominal tiap item tetap Rp 2.900.000, total maksimal Rp 5.800.000 |
| Item menyatu | Membedakan HER dan UTS | Satu baris per item (nama dan nominal) |
| Tidak ada umpan balik | Kepastian pilihan tercatat | Status "Terpilih" dan pesan status segera setelah ditekan |
| Ragu dan mengulang | Yakin pilihan dan total benar | Halaman konfirmasi dan opsi ubah pilihan tanpa mengulang dari awal |

Prioritas: nominal tidak berubah dan tanda terpilih = tinggi. Item terpisah serta konfirmasi dan koreksi = sedang.

## 4. Struktur informasi dan alur
Pilih Item → Konfirmasi → Pilih Bank → Nomor VA (4 halaman).

Layar pemilihan item (sebelumnya 3 layar pada versi PRD Only) digabung menjadi satu halaman, karena tiga layar itu hanya menampilkan isi yang sama dengan daftar yang bertambah. Alasan: menghindari layar yang tidak perlu.

## 5. Prinsip UX yang dipakai
Rincian ada di `ux-skill/SKILL.md`: umpan balik status, pencegahan kesalahan, pembedaan item, konfirmasi dan kendali, tanpa layar berlebih, aksesibilitas, bahasa konsisten.

## 6. Hasil pengujian kegunaan (versi PRD Only)
10 pengguna, 3 tugas: 10 dari 10 selesai, rata-rata 30 detik (21 sampai 38 detik), salah tekan 0. Temuan: 2 dari 10 menekan item dua kali karena tidak ada indikator proses; 1 pengguna menyebut BCA tidak ada di pilihan bank (keterbatasan prototype); 1 komentar bahwa tampilan hitam putih.
Versi PRD + UX Skill belum diuji dengan pengguna.

## 7. Backlog
- Indikator proses setelah item ditekan.
- Pilihan bank disesuaikan dengan bank di InfoKHS asli.
- Uji kegunaan versi PRD + UX Skill dengan tugas yang sama.

## 8. Dokumen terkait
`DESIGN-SYSTEM.md`, `INTERACTION-SPEC.md`, `ACCEPTANCE-CRITERIA.md`, `PERBANDINGAN.md`.
