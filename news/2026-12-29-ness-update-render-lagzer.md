---
title: "NESS Update!!! — Render Video Replay, Perkembangan ness!lagzer, Leaderboard Bancho & Fitur Bot Baru"
date: 2026-12-29
category: Pembaruan
tags: [update, lagzer, lazer, render, danser, supporter, discord, bugfix]
banner: 2026-12-29-ness-update-render-lagzer.webp
preview: "Update besar akhir tahun: render video replay langsung dari Discord, perkembangan pesat ness!lagzer (cross-spectate, medal, mod Classic), leaderboard Bancho untuk supporter, serta berbagai perbaikan bug penting."
---

Halo semuanya! ✨ Menjelang pergantian tahun, osu!ness kembali membawa serangkaian pembaruan besar mulai dari fitur **render video replay**, perkembangan pesat **ness!lagzer**, integrasi Discord yang makin lengkap, hingga berbagai perbaikan bug penting. Berikut penjelasan lengkapnya!

## Ringkasan singkat

- 🎬 **Render Video Replay** langsung lewat Discord bot dengan 120 FPS, pilihan skin, resolusi, dan dua server render
- 🚀 **Update & Perkembangan ness!lagzer:** cross-spectate dengan osu!stable, medal, mod Classic, screenshot, dan seasonal background
- 🏆 **Leaderboard & Replay Bancho** di dalam game sebagai perk baru **ness!supporter**
- 🤖 **Fitur Bot Discord Baru:** `/selfrole`, `/proposal`, linking akun di dalam game, dan peningkatan command `rs`
- 🎁 **Website & Ekonomi:** bisa belikan `ness!supporter` untuk teman, Super Mode terbuka untuk publik, dan hadiah harian lebih tinggi
- 🛠️ **Perbaikan Bug:** komentar beatmap, penyimpanan skor bersamaan, toleransi spectate, dan stabilitas server

---

## 1. Perkembangan & Update ness!lagzer

Sejak peluncurannya beberapa hari lalu, **ness!lagzer** terus mendapatkan peningkatan besar agar pengalaman bermainnya semakin menyatu dengan osu!stable:

- **Cross-Client Spectate & Live Status:** Pemain **osu!stable** dan **ness!lagzer** sekarang bisa saling melihat aktivitas bermain secara langsung dan saling **spectate lintas client**! Mod yang sedang dipakai pemain dari client berbeda juga ikut tampil saat spectate.
- **Medals, Profil & Tampilan:** Medal yang sudah terbuka kini dikirim dan tampil di `ness!lagzer`, lengkap dengan tata letak profil, dukungan screenshot, dan seasonal background.
- **Skor Mod Classic & Unranked:** Skor yang dimainkan menggunakan mod **Classic** maupun mod unranked di `ness!lagzer` kini diterima dan tampil di leaderboard.
- **Hadiah Login & Chat Room:** Reward khusus `ness!lagzer` kini ditampilkan di website. Selain itu, pesan di match room langsung muncul seketika, tidak ada lagi pesan berulang di room `ness!lagzer`, dan pesan privat dipastikan tidak bocor ke room.
- **Auto-Update Lebih Stabil:** File auto-update dan preview stream `ness!lagzer` kini dilayani langsung melalui mirror/cache server agar proses unduh dan pembaruan client lebih cepat serta tahan gangguan.

---

## 2. Render Video Replay (Danser + Discord Bot)

Sekarang kalian bisa mengubah replay terbaik kalian menjadi video langsung lewat Discord bot **Sunshine**:

- **Pilihan Skor & Skin Fleksibel:** Pilih skor mana yang ingin di-render, gunakan skin default osu!ness, simpan beberapa skin favorit, atau masukkan skin langsung dari link.
- **Kualitas 120 FPS & Pilihan Resolusi:** Video secara default direkam di **120 FPS** dengan opsi resolusi yang bisa dipilih sendiri.
- **Progres Live & Hasil Instan:** Proses render bisa dipantau secara live, dan hasil akhirnya langsung tampil dengan pemutar video beserta tombol download.
- **Lebih Cepat & Akurat:** Berjalan di **dua server render** yang bisa dipilih, menampilkan PP sesuai perhitungan server osu!ness, dan proses render untuk mode `osu!standard` kini **~1/3 lebih cepat**.

---

## 3. Leaderboard & Replay Bancho (Perk ness!supporter)

Khusus untuk pemegang **ness!supporter**:

- **Leaderboard Bancho di Dalam Game:** Kalian bisa mengaktifkan opsi untuk melihat leaderboard dan rank resmi Bancho langsung dari dalam game.
- **Tonton Replay Bancho:** Tidak hanya melihat skornya, kalian juga bisa langsung menonton replay dari leaderboard Bancho tersebut.

---

## 4. Pembaruan Bot Discord (Sunshine), Website & Shidou

- **Linking Akun Discord di Dalam Game:** Tautkan akun Discord dan osu!ness dengan kode khusus yang hanya terlihat oleh kalian sendiri. Jika kode bermasalah, bot kini memberi tahu akun mana yang sedang aktif dipakai.
- **Command Baru di Discord:**
  - **`/selfrole`**: Ambil atau kelola role secara mandiri di server Discord.
  - **`/proposal`**: Fitur pengajuan/proposal langsung lewat Discord.
  - **Prefix Baru & `rs`:** Semua command kini juga mendukung prefix `;` dan `,.`, serta command `rs` sekarang menampilkan skor terakhir dari semua gamemode.
  - **Tampilan Lebih Rapi:** Bot kini memakai emoji aplikasinya sendiri (tidak lagi muncul sebagai teks mentah) dan pesan status selalu memperbarui pesan yang sama.
- **Website & Ekonomi:**
  - Sekarang kalian bisa **membelikan `ness!supporter` untuk pemain lain** (harga supporter disesuaikan menjadi **50 NESS Coin**, diimbangi dengan hadiah harian yang lebih tinggi).
  - **Super Mode** kini terbuka untuk publik, ditambah tab **Ranked Mode** di halaman profil, serta tampilan `#channel` dan logo tim di chat.
- **Shidou (Bot Duel):** Untuk permainan solo, Shidou sementara difokuskan ke `osu!standard`, sementara mode duel tetap terbuka untuk semua mode.

---

## 5. Perbaikan Bug (Bug Fixing)

- **Komentar Beatmap:** Pemain sekarang bisa menulis **1 komentar per beatmap** (sebelumnya sempat terbatas 1 komentar total), dilengkapi proteksi anti-spam.
- **Skor Bersamaan Tidak Hilang:** Jika dua pemain menyelesaikan beatmap baru di waktu yang bersamaan, kedua skornya kini tersimpan dengan aman tanpa saling menimpa.
- **Akurasi Rank, PP & Medal:**
  - Layar hasil (result screen) kini menampilkan rank beatmap yang sebenarnya.
  - PP dan rank untuk mode yang dipilih tampil dengan benar, termasuk pada map **Loved**.
  - Mencegah pemberian ulang medal di mode Relax, Autopilot, ScoreV2, dan Loved.
- **Stabilitas Spectate & Media:** Sesi spectate lebih tahan terhadap paket frame yang pendek atau tidak terbaca, serta avatar/banner otomatis di-transcode ke format yang bisa dibaca langsung oleh client game.
- **Berita & Server:** Pemuatan berita di server tidak lagi terhambat batas limit API GitHub, dan penggunaan memori build website serta game server dioptimalkan agar lebih stabil.

---

Terima kasih sudah terus bermain dan mendukung perkembangan **osu!ness**! Jika menemukan bug di `ness!lagzer`, fitur render, atau di website, silakan laporkan ke tim kami melalui Discord.

*Selamat mencoba fitur-fitur barunya dan selamat bermain!* 💜
