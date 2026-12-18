# INTERACTION-SPEC.md

Perilaku interaksi prototype (mengikuti `app.js`).

## Penyimpanan status
Pilihan item dan bank disimpan di `sessionStorage` dengan kunci `infokhs-ukt-state`, sehingga terbawa antar halaman selama tab terbuka.

## Aturan umum
- Total dihitung dari item yang terpilih, bukan dari jumlah tekanan. Maksimal Rp 5.800.000.
- Format nominal: `Rp 2.900.000`.
- Nomor VA di prototype adalah contoh (`1234 5678 9012 3456`).

## Halaman 1: Pilih Item (`index.html`)

| Kejadian | Hasil |
|---|---|
| Halaman dibuka | Dua kartu item (HER, UTS) tampil dengan label "Pilih". Daftar terpilih kosong, tampil "Belum ada item yang dipilih.", total Rp 0. Tombol "Periksa Pilihan" nonaktif. Keterangan: "Pilih HER dan UTS untuk melanjutkan." |
| Tekan item yang belum dipilih | Item berlabel "Terpilih" dengan tanda centang. Baris baru masuk ke daftar. Total bertambah. Pesan: "[Item] dipilih." |
| Tekan item yang sudah dipilih | Tidak ada perubahan daftar dan total. Pesan: "[Item] sudah terpilih. Nominal tidak berubah." |
| Tekan "Hapus" pada baris daftar | Item dibatalkan, total berkurang. Pesan: "[Item] dihapus dari daftar." Fokus kembali ke kartu item |
| HER dan UTS terpilih | Tombol "Periksa Pilihan" aktif. Keterangan: "HER dan UTS sudah dipilih." |
| Tekan "Periksa Pilihan" | Pindah ke `konfirmasi.html` |

Setelah menekan item, fokus keyboard tetap pada item itu.

## Halaman 2: Konfirmasi (`konfirmasi.html`)

| Kejadian | Hasil |
|---|---|
| Halaman dibuka | Rincian HER, UTS, dan total. Catatan: "Pilihan Anda: HER dan UTS, masing-masing satu kali." |
| Tekan "Ubah pilihan" | Kembali ke `index.html` dengan pilihan tetap tersimpan |
| Tekan "Pilih Bank" | Pindah ke `pilih-bank.html` |

## Halaman 3: Pilih Bank (`pilih-bank.html`)

| Kejadian | Hasil |
|---|---|
| Halaman dibuka | Tiga pilihan: Bank BNI, Bank BRI, Bank Mandiri. Total tetap terlihat |
| Tekan salah satu bank | Bank disimpan, pindah ke `nomor-va.html` |
| Tekan "Kembali ke Konfirmasi" | Kembali ke `konfirmasi.html` |

## Halaman 4: Nomor VA (`nomor-va.html`)

| Kejadian | Hasil |
|---|---|
| Halaman dibuka | Nama bank, nomor VA contoh, rincian HER, UTS, dan total |
| Tekan "Selesai, kembali ke awal" | Pilihan dihapus, kembali ke `index.html` |

## Penjaga alur
- Halaman 2, 3, atau 4 dibuka sebelum HER dan UTS dipilih: dialihkan ke `index.html`.
- Halaman 4 dibuka sebelum memilih bank: dialihkan ke `pilih-bank.html`.

## Belum diimplementasikan (catatan dari pengujian)
- Indikator proses ("Memproses...") setelah item ditekan. Pada pengujian 10 pengguna, 2 orang menekan item dua kali karena tidak ada indikator.
