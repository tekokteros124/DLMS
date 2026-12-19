# DLMS – halaman kontrol Bluetooth

Satu halaman statis (`index.html`) yang mengontrol alat DLMS lewat **Web Bluetooth**.

## Isi folder
- `index.html` – halaman utama (HTML + CSS + JS dalam satu file)
- `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png` – agar bisa dipasang seperti aplikasi dan dibuka offline

## Pasang di GitHub Pages
1. Buat repositori baru di GitHub (mis. `dlms`), publik.
2. Unggah **semua isi folder ini** ke root repositori (bukan folder `dlms-web` di dalamnya).
3. Repositori → **Settings → Pages** → *Build and deployment*: Source = **Deploy from a branch**, Branch = **main**, folder **/ (root)** → Save.
4. Tunggu 1–2 menit. Alamatnya: `https://NAMA-GITHUB-ANDA.github.io/dlms/`
5. Buka alamat itu di Chrome / Edge, tekan **Sambungkan**, pilih **DLMS**.

## Memakai
- Di alat: PENGATURAN > KONTROL = **BLE** (bawaan).
- Android / Windows / macOS / Linux: **Chrome atau Edge**. iPhone / iPad: aplikasi **Bluefy**. Safari dan Firefox tidak mendukung Web Bluetooth.
- Jangan pasangkan alat lewat pengaturan Bluetooth sistem; pilih langsung dari daftar di halaman.
- Offline: buka halaman sekali saat ada internet. Setelah itu browser menyimpannya; BLE sendiri tidak memerlukan internet.
- Pembaruan: unggah `index.html` baru ke repositori; muat ulang halaman (kadang dua kali) untuk mengambil versi baru.
