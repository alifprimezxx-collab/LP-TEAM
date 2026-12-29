# Point diskusi: LP TEAM MODS (per 29 Des 2026)

## Sudah ada di index.html
- Login/daftar, akun developer dan admin (sandi tidak dicatat di sini)
- Tema biru neon + hitam, menu bawah: Home, Library, Musik & Video, Komunitas, Informasi
- Pop-up saluran, banner grup chat di Home, story bulat di Home (24 jam)
- Grup chat: balas, kick/tambah, ganti profil dan warna grup, chat 24 jam, anti toxic
- Title admin (biru cyan) dan developer (ungu glossy), maks. 20 huruf
- Library: Mod Game, Aplikasi Mod, Mods FF, Config FF; upload berfoto khusus staf
- Profil: ganti nama, foto, sandi
- Notif jumlah member join (khusus staf)

## Belum selesai
- Proyek Firebase dan Realtime Database sudah dibuat; URL sudah dipasang di index.html. Rules SUDAH aktif (tes lp.json = null). Web SUDAH online di Netlify di https://ornate-swan-c86215.netlify.app (tekan Make public). Berikutnya: tes chat dua HP
- Aturan database: {"rules":{"lp":{".read":true,".write":true}}} (terbuka, hanya untuk uji coba)
- Unggah ke hosting, buka pertama kali di HP developer
- Sinkron baru diuji dengan server tiruan, belum Firebase asli
- Menu Musik & Video menunggu arahan
- Keamanan: nanti pakai Firebase Authentication

## Cara lanjut di akun lain
Unggah point.md DAN index.html versi terbaru ke chat baru.

## Bug 29 Des
- Login memuat ulang saat internet lambat: sudah diperbaiki, perlu unggah ulang index.html ke Netlify
- Story hilang setelah 15 jam, teks story diperbesar (perlu unggah ulang)
- Font disamakan dengan contoh: Anton (judul) + Figtree (teks); perlu unggah ulang
- Home dibuat mirip contoh RO TEAM MOD (perlu unggah ulang)
- Diperbaiki: error "reading t" (data Firebase berisi null) dan syntax error pemuat font. Unggah web-terbaru.zip di akun Netlify baru (tim Primezxx)
- Rencana: pindah hosting ke GitHub Pages (gratis, repo lp-team-mods, unggah index.html, Settings > Pages > main). Domain berbayar ditunda
- Jumlah download sekarang otomatis (1 akun dihitung 1 kali); perlu unggah ulang index.html
