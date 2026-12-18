# DESIGN-SYSTEM.md

Sistem desain prototype pembayaran UKT InfoKHS (nilai diambil dari `style.css`).

## Prinsip
Sederhana, satu warna aksen, status tidak hanya dibedakan lewat warna (ada teks dan tanda centang), area sentuh minimal 44px.

## Warna

| Token | Nilai | Pemakaian |
|---|---|---|
| `--bg` | `#ffffff` | Latar kartu dan halaman |
| `--page` | `#f3f4f6` | Latar di luar kolom aplikasi |
| `--fg` | `#111827` | Teks utama |
| `--muted` | `#4b5563` | Teks pendukung, harga, label |
| `--line` | `#cbd5e1` | Garis dan batas |
| `--accent` | `#1d4ed8` | Item terpilih, tombol utama, status, indikator tahap |
| `--accent-soft` | `#eff4ff` | Latar item terpilih, catatan, kartu VA |

## Tipografi
Font sistem: `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`.

| Elemen | Ukuran | Bobot |
|---|---|---|
| Judul halaman (h1) | 22px | Normal tebal browser |
| Label langkah | 13px, huruf kapital | Normal |
| Nama item | 18px | 700 |
| Harga item, teks bantu | 14px | Normal |
| Total | 22px | Tebal |
| Nomor VA | 26px | 700 |
| Teks isi | 16px, tinggi baris 1,5 | Normal |

## Tata letak
- Lebar kolom aplikasi maksimal 440px, dipusatkan.
- Jarak isi halaman 20px, jarak antar blok 16px, jarak antar kartu 12px.
- Bilah bawah (total dan tombol) menempel di bawah layar (sticky).

## Komponen

| Komponen | Spesifikasi |
|---|---|
| Kartu item | Batas 2px `--line`, sudut 12px, tinggi minimal 64px. Saat terpilih: batas dan label berwarna `--accent`, latar `--accent-soft` |
| Label status item | Batas 2px `--accent`, teks `--accent`, sudut 8px, tinggi minimal 44px. Saat terpilih: latar `--accent`, teks putih, tanda centang |
| Tombol utama | Latar `--accent`, teks putih, sudut 10px, tinggi minimal 48px |
| Tombol sekunder | Latar putih, teks dan batas `--accent` |
| Tombol nonaktif | Latar `#e5e7eb`, teks `#4b5563`, batas `#9ca3af` |
| Tombol Hapus | Batas 2px `--line`, sudut 8px, tinggi minimal 44px |
| Kotak (box) | Batas 1px `--line`, sudut 12px, padding 14px 16px |
| Catatan | Latar `--accent-soft`, batas 1px `--accent`, sudut 10px |
| Indikator tahap | 4 segmen, garis atas 4px. Selesai dan saat ini berwarna `--accent`, belum `--line` |
| Pesan status | Teks `--accent`, tebal, di bawah daftar item |
| Fokus keyboard | Garis 3px `#111827`, jarak 2px |

## Aksesibilitas
- Kontras teks minimal 4.5:1.
- Semua aksi memakai elemen `<button>`.
- Pesan status memakai `role="status"` dan `aria-live="polite"`.
- Status item dibaca lewat `aria-pressed`.
