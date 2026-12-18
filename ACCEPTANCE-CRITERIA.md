# ACCEPTANCE-CRITERIA.md

Kriteria diterima untuk prototype pembayaran UKT InfoKHS. Format: Given, When, Then.

## Nominal
- **AC-1.** Given belum ada item terpilih, when pengguna membuka halaman 1, then total tampil Rp 0.
- **AC-2.** Given HER sudah terpilih, when pengguna menekan HER empat kali, then total tetap Rp 2.900.000 dan daftar tetap satu baris.
- **AC-3.** Given HER dan UTS terpilih, when pengguna menekan salah satunya lagi, then total tetap Rp 5.800.000.
- **AC-4.** Total tidak pernah melebihi Rp 5.800.000.

## Pembedaan item
- **AC-5.** Given HER dan UTS terpilih, then daftar menampilkan dua baris terpisah, masing-masing dengan nama dan nominal.

## Umpan balik
- **AC-6.** When pengguna menekan item yang belum terpilih, then item berlabel "Terpilih" dengan tanda centang dan muncul pesan "[Item] dipilih."
- **AC-7.** When pengguna menekan item yang sudah terpilih, then muncul pesan "[Item] sudah terpilih. Nominal tidak berubah."
- **AC-8.** Given belum ada dua item terpilih, then tombol "Periksa Pilihan" nonaktif dan ada keterangan "Pilih HER dan UTS untuk melanjutkan."

## Konfirmasi dan koreksi
- **AC-9.** Given HER dan UTS terpilih, when pengguna menekan "Periksa Pilihan", then halaman konfirmasi menampilkan rincian HER, UTS, dan total Rp 5.800.000.
- **AC-10.** When pengguna menekan "Ubah pilihan", then kembali ke halaman 1 dengan pilihan sebelumnya masih tersimpan (tanpa mengulang dari awal).
- **AC-11.** When pengguna menekan "Hapus" pada satu item, then item dihapus dari daftar dan total berkurang Rp 2.900.000.

## Alur
- **AC-12.** Alur dari pilih item, konfirmasi, pilih bank, sampai nomor VA dapat diselesaikan tanpa error di browser.
- **AC-13.** Given pilihan belum lengkap, when halaman 2, 3, atau 4 dibuka langsung lewat alamat, then pengguna dialihkan ke halaman yang sesuai.

## Aksesibilitas
- **AC-14.** Semua aksi memakai elemen `<button>` dan dapat dijangkau dengan keyboard, dengan fokus yang terlihat.
- **AC-15.** Tombol dan label yang dapat ditekan memiliki tinggi minimal 44px.
- **AC-16.** Kontras teks terhadap latar minimal 4.5:1.

## Kegunaan (dari Worksheet 13)
- **AC-17.** Minimal 80% pengguna uji menyelesaikan tugas tanpa bantuan. Hasil uji versi PRD Only: 10 dari 10 pengguna selesai.
