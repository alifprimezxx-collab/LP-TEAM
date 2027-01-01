# Point diskusi: LP TEAM MODS (per 29 Des 2026)

## Sudah ada di index.html
- Login/daftar, akun developer dan admin (sandi tidak dicatat di sini)
- Tema biru neon + hitam, menu bawah: Home, Library, Musik & Video, Komunitas, Informasi
- Pop-up saluran, banner grup chat di Home, story bulat di Home (15 jam)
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
- Repo: https://github.com/alifprimezxx-collab/LP-TEAM ; alamat web nanti: https://alifprimezxx-collab.github.io/LP-TEAM/ (status Pages belum dicek)

## 1 Jan 2027
- Ditambah: Panel Developer (Profil), kategori APK Berguna / Chit MLBB / Room Wangi MLBB / Config MLBB (versi opsional), musik YouTube dengan pop-up kotak, Beranda/Cari/Pustaka
- Belum: poster lagu seperti di rekaman, daftar lagu trend (baru 1 lagu)
- Perlu unggah index.html baru ke GitHub
- Layar musik dibuat ulang mirip rekaman (layar penuh, X kiri atas, Beranda/Cari/Pustaka, gambar lagu, pemutar kecil). Cari lagu: tanpa kunci = cuplikan 30 detik; lagu penuh butuh kunci YouTube Data API di Panel Developer
- Animasi GSAP, Motion, Lenis diterapkan ke judul, kartu, dan ketikan (perlu unggah ulang)
- Ditambah pembuat poster lagu (Musik > Buat poster lagu); perlu unggah ulang
- Panel Developer jadi pop-up + pengaturan pop-up saluran (judul, teks, tombol, link, gambar, matikan); perlu unggah ulang
- Kotak "Ubah tampilan" (tombol 🎨 melayang, khusus developer), perubahan langsung tersimpan; perlu unggah ulang
- Kotak ubah tampilan diperkecil
- Kotak ubah tampilan bisa digeser (pegang judulnya)

## RINGKASAN UNTUK LANJUT DI AKUN LAIN
- File utama: index.html terbaru (unggah bersama point.md ke chat baru)
- Repo: github.com/alifprimezxx-collab/LP-TEAM ; web: alifprimezxx-collab.github.io/LP-TEAM/
- Database: https://lp-team-mods-default-rtdb.asia-southeast1.firebasedatabase.app
- Sandi akun tidak dicatat di sini
- Belum dipastikan: Pages aktif, chat dua HP, putar YouTube, cari lagu dengan internet asli
- Sekarang: membuat YouTube API key

## Tutorial API key
1. Chrome > menu titik tiga > centang Situs desktop
2. https://console.cloud.google.com/apis/library/youtube.googleapis.com?project=lp-team-mods > Enable
3. https://console.cloud.google.com/apis/credentials?project=lp-team-mods > Create credentials > API key > salin (diawali AIza)
4. Edit key: Websites > https://alifprimezxx-collab.github.io/* ; API restrictions > YouTube Data API v3 > Save
5. Web > login developer > tombol melayang > Kunci YouTube API > tempel > Simpan tampilan
- Kotak merah "Script error" dihapus; perlu unggah ulang index.html
- Ditambah: Tools by Lippxyz (game dino + kostum, IQC generator), latar biru tua gradasi. Belum: IGC, Katakata IG (GIF, tunggu contoh), WQ; perlu unggah ulang
- Menu Informasi diganti Tools; IQC dibuat ulang mirip contoh (7 menu, hitam/putih, miring); emoji iPhone dimuat dari emoji-datasource-apple (jsDelivr); perlu unggah ulang
- IQC miring disamakan dengan contoh (5 menu), status bar iPhone, font Inter, emoji ada cadangan sumber; perlu unggah ulang
- Tombol Tools di Home (bawah grup chat) dihapus; Tools tetap di menu bawah; perlu unggah ulang
- IQC style miring memakai foto contoh sebagai template (ganti teks, emoji, jam); jaringan 4G/5G/LTE/WIFI/Kosong; sinyal 0-4, baterai 0-100; perlu unggah ulang
- IGC Generator (miring/normal dari foto contoh; nama, foto, teks, balasan, menit bisa diganti; cap "parodi"); perlu unggah ulang
- IGC normal: baris orang di luar (nama, catatan, foto) bisa diisi sendiri; perlu unggah ulang
- IGC miring juga punya baris nama teman di atas; perlu unggah ulang
- Kolom IGC dipisah: KITA (story luar), ORANG YANG DIBALAS (nama sama di dalam dan bulatan tengah), TEMAN LAIN; perlu unggah ulang
- Katakata IG (Tools): teks Squeeze, Jump/Pop/Diam, shimmer, warna, latar, emoji iPhone, unduh GIF; perlu unggah ulang
- Katakata IG disamakan: font condensed Sofia Sans Extra Condensed 800, huruf besar-kecil asli, kilap garis miring, jump miring; perlu unggah ulang
- WallpaperV1 (Tools): ubah nama, warna latar, gradasi, warna tulisan, unduh PNG; perlu unggah ulang. Pengguna merasa Katakata versi sebelumnya lebih bagus
- WQ (Tools): dua gambar dasar, ubah teks dan nama kecil, unduh PNG; perlu unggah ulang

- Nick FF (Tools): gaya FF Referensi dan Emas Kuat (pilihan awal), maks. 20 huruf, tanpa emoji, 4 foto lobi + foto sendiri, unduh PNG; teks di tengah papan, gradasi emas, Roboto Condensed (mirip, bukan font resmi FF), bisa unggah .ttf/.otf; perlu unggah ulang
- Chat: stiker dari foto (tombol 🩵), link Sticker.ly (impor manual), notifikasi bersuara (nada buatan, bisa diganti; hanya saat web terbuka), foto profil grup bisa dibesarkan; perlu unggah ulang
- Chat: kirim foto (📷), layar penuh dengan tombol <, animasi pesan dimatikan supaya tidak bergerak sendiri; perlu unggah ulang
- Belum dites di HP: Nick FF, stiker, foto, notifikasi, scroll chat, layar penuh
- Catatan keamanan: aturan database masih terbuka, jangan kirim foto pribadi sebelum pakai Firebase Authentication
- Tools: Downloader Media (TikTok/YouTube/Instagram). TikTok: proses langsung via API publik tikwm.com, dapat MP4 tanpa watermark (tombol unduh bisa cuma buka tab baru, tergantung HP). YouTube & Instagram: tombol redirect ke situs luar (Yt1s, SnapInsta) dengan link terisi otomatis, proses download lanjut di situs itu, bukan di web sendiri. Belum dites; API pihak ketiga bisa berubah/berhenti sewaktu-waktu
- Notifikasi chat (pop-up + suara) sudah dibuat dari awal; sejauh ini belum dilaporkan ada bug, baru dipastikan arah kerjanya (hanya aktif selagi web kebuka, tidak saat app di-minimize/terkunci)
