# Berita osu!ness

Isi halaman `/info` dan kartu berita di beranda. Website membaca repo ini langsung dari
branch `main`, jadi berita baru tampil beberapa menit setelah di-push, tanpa build ulang.

## Struktur

```
news/       satu file .md untuk satu berita, dalam bahasa Indonesia
news/en/    terjemahannya, nama file sama (juga de, es, fr, ja, ru, uk, zh-CN)
banners/    gambar banner, namanya sama dengan nama berita
TEMPLATE.md contoh isi, salin dari sini
```

## Menambah berita

1. Salin `TEMPLATE.md` ke `news/TAHUN-BULAN-TANGGAL-judul-singkat.md`,
   misalnya `news/2026-12-31-event-tahun-baru.md`.
2. Simpan banner di `banners/2026-12-31-event-tahun-baru.webp`
   (rasio 3579 x 710, WebP atau JPG, sebaiknya di bawah 500 KB).
3. Isi bagian atas file, tulis beritanya, lalu push ke `main`.

Setiap update punya halaman baru dengan judul dan banner sendiri. Jangan menambahkan update baru
ke berita yang sudah terbit, dan jangan memakai ulang banner lama.

### Terjemahan

Simpan terjemahan di folder bahasanya dengan nama file yang sama. Bagian atasnya cukup `title`,
`category`, dan `preview`; tanggal, tag, dan banner diambil dari berita aslinya. Kalau terjemahan
belum ada, website memakai versi Inggris, lalu versi Indonesia. Jadi versi `en` paling penting.

Nama file tanpa `.md` menjadi alamat berita (`/news/2026-12-31-event-tahun-baru`). Pakai huruf,
angka, dan tanda hubung saja, dan jangan diganti setelah terbit supaya tautan lama tetap jalan.

## Bagian atas file

| Kolom | Wajib | Isi |
|---|---|---|
| `title` | ya | Judul berita |
| `date` | ya | `TAHUN-BULAN-TANGGAL`, menentukan urutan berita |
| `category` | tidak | Misalnya `Pengumuman`, `Pembaruan`, `Event`. Bawaan: `Berita` |
| `tags` | tidak | Satu baris, misalnya `[pp, rework]` |
| `banner` | tidak | Nama file di `banners/`. Tanpa ini dipakai gambar bawaan |
| `preview` | tidak | Ringkasan satu kalimat. Tanpa ini dipakai baris pertama berita |

Beranda menampilkan 4 berita terbaru, sisanya ada di halaman `/info`. Judul utama diambil dari
`title`, jadi mulai isi berita dari `##`.
