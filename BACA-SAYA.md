# Teka-Teki Silang: paket PWA

Isi folder ini siap diunggah apa adanya ke hosting statis (HTTPS wajib).

```
index.html              game lengkap
manifest.webmanifest    nama, ikon, tampilan layar penuh potret
sw.js                   service worker untuk mode offline
fonts/manrope.woff2     font tersemat (tidak butuh internet)
icons/                  ikon aplikasi
.well-known/assetlinks.json   hanya dipakai kalau membuat APK (lihat bawah)
.nojekyll               supaya GitHub Pages ikut menyajikan folder .well-known
```

## 1. Unggah ke hosting gratis

**GitHub Pages**
1. Buat repositori baru di GitHub, lalu unggah seluruh isi folder ini (bukan folder pembungkusnya). Pastikan `.nojekyll` dan `.well-known` ikut terunggah.
2. Buka Settings > Pages, pilih branch `main` dan folder `/ (root)`, lalu simpan.
3. Tunggu beberapa menit. Alamatnya berbentuk `https://namamu.github.io/nama-repo/`.

**Alternatif:** Netlify atau Cloudflare Pages. Keduanya bisa menerima folder ini langsung lewat unggah atau seret-lepas.

## 2. Pasang di HP
- **Android (Chrome):** buka alamatnya, ketuk menu titik tiga, pilih "Instal aplikasi" atau "Tambahkan ke Layar Utama".
- **iPhone (Safari):** ketuk Bagikan, lalu "Tambahkan ke Layar Utama".

Buka sekali saat online. Setelah itu game bisa dimainkan tanpa internet.

## 3. Mengubah isi game
Setelah mengedit `index.html`, naikkan angka versi di baris pertama `sw.js` (misalnya `tts-v1` menjadi `tts-v2`) lalu unggah ulang. Pemain mendapat pembaruan saat membuka game dua kali.

## 4. Membuat APK (opsional, Android)
1. Buka pwabuilder.com, masukkan alamat game-mu, lalu "Package for stores" dan "Generate Package" di bagian Android.
2. Biarkan PWABuilder membuat kunci tanda tangan baru. Simpan berkas kunci dan catatan fingerprint-nya.
3. Ambil file `.apk` dari zip hasilnya, kirim ke HP, lalu pasang. Android akan meminta izin "pasang dari sumber tak dikenal".
4. Agar bar alamat browser tidak muncul di dalam aplikasi: isi `.well-known/assetlinks.json` dengan package name dan SHA-256 fingerprint kuncimu, lalu unggah ulang situsnya.
