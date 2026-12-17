# berita — News repo osu!ness

Repo ini adalah sumber berita untuk website **osu!ness** (`sunrise.local/news`).
Website membaca folder `news/` secara **realtime** langsung dari GitHub — tidak perlu rebuild/restart kontainer.

## Cara menambah berita

1. Buat folder baru di `news/` dengan nama `YYYY-MM-DD-judul-slug` (contoh: `news/2026-12-18-winter-farant/`).
2. Di dalam folder, buat file `index.md` dengan format:

```markdown
---
title: Judul Berita
date: 2026-12-18
banner: https://link-gambar-banner.jpg
preview: Satu kalimat preview yang tampil di daftar berita.
---

Isi berita lengkap (markdown) di sini.

## Sub judul

Tulis dengan **markdown** biasa.
```

3. `banner` boleh URL eksternal atau gambar di folder `banners/` repo ini (gunakan URL raw GitHub).
4. Push ke `main` → berita otomatis muncul di website dalam ±1 menit.

## Aturan

- Nama folder = slug halaman berita (harus unik, format `YYYY-MM-DD-slug`).
- `title`, `date`, `preview` wajib; `banner` opsional (tanpa banner akan pakai gambar default).
- Berita terbaru (tanggal paling besar) tampil paling atas.
