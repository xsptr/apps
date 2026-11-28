# Unnecessary Effort.
Could've been a text. — Website statis, tanpa backend, database, analytics, cookies, atau local storage. Respons hanya hidup dalam memori selama halaman terbuka. Hosting dapat memiliki log akses sendiri.

## Deploy GitHub Pages
1. Ekstrak ZIP. Upload **isi folder** (index.html, favicon.svg, assets, README.md, .nojekyll) ke root repository GitHub.
2. Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save.
3. Buka URL Pages yang ditampilkan oleh GitHub. Jika repository sudah memiliki website, gunakan subfolder tersendiri dan buka URL subfoldernya.

## Edit
- assets/js/config.js: nama penerima (opsional), aktivitas aktif, jadwal, suara, confetti.
- assets/js/dialogues.js: pembuka, disclaimer, undangan, 20 dialog per aktivitas, penutup.
- assets/css: tampilan, animasi, responsive.
- assets/js/app.js: scene dan ilustrasi SVG inline; effects.js: suara sintetis dan confetti; mischief.js: pengacakan dialog tanpa pengulangan dalam satu siklus.

## Interaksi
Pilih aktivitas, lalu setuju, minta alasan lain, ganti aktivitas, atau akhiri. Teasing berulang atas pilihan pengguna. Penolakan mengakhiri pengalaman. Tidak ada pengiriman respons. Klik logo 5 kali atau maskot untuk Easter egg. Suara default off.

## Kompatibilitas
Target iPhone 11 (414 × 896 CSS px), Safari dan WhatsApp in-app browser. Safe area, 100dvh dengan fallback 100vh, scroll pada layar pendek, reduced motion, tanpa dependensi eksternal. Menggunakan font sistem dan Georgia, ilustrasi inline dan audio Web Audio API. Tidak perlu unduh aset tambahan. Preview link menggunakan metadata judul/deskripsi; tampilan preview bergantung pada WhatsApp. Tiket hanya ilustrasi, bukan reservasi nyata.

## Access code
Default: `082026`. Edit `passcode` in `assets/js/config.js` as a quoted numeric string (leading zeros supported). Reload requires the code again; no storage. This is a client-side visual gate, not authentication: source code and assets remain publicly readable on GitHub Pages. Neutral title, icon and metadata remain in place even after unlocking. Existing cached link previews may persist.
