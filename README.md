# JAK 101 FM · Radio Jakarta

PWA radio streaming untuk **JAK 101 FM Jakarta (101.0 MHz)**. Aplikasi berjalan sebagai jendela standalone di Vivaldi dan di-deploy otomatis lewat Vercel.

- **Live:** https://jak-101-fm.vercel.app/
- **Repo:** https://github.com/subhanaristiadi/jak-101-fm
- **Stream radio:** `https://ic2.mari.co.id:8443/jakfm`
- **Dengarkan di NOICE:** https://open.noice.id/catalog/92ef0b2b-061a-482d-bf2c-8b9fe6a49d84

## Fitur

- Pemutar siaran langsung dengan kontrol volume, mute, stop, dan coba lagi saat koneksi terputus.
- Installable PWA: `manifest.webmanifest` dengan mode `standalone`, ikon 192/512/maskable, dan `apple-touch-icon`.
- Service worker (`sw.js`) untuk app-shell yang bisa dibuka saat offline. Request lintas origin (stream radio dan tautan NOICE) tidak disentuh cache.
- Tanpa build step dan tanpa dependensi — cukup file statis.

## Struktur

| File | Keterangan |
| --- | --- |
| `index.html` | Halaman aplikasi (HTML, CSS, dan JavaScript inline) |
| `manifest.webmanifest` | Manifest PWA (nama, ikon, warna tema) |
| `sw.js` | Service worker app-shell (`jak101fm-shell-v1`) |
| `vercel.json` | Header HTTP untuk `sw.js`, manifest, dan ikon |
| `icons/` | Ikon PNG 192, 512, maskable 512, dan apple-touch-icon |

## Instal di Vivaldi

1. Buka https://jak-101-fm.vercel.app/ di Vivaldi.
2. Klik ikon **Install** di sisi kanan address bar, lalu klik **Install**.
3. PWA akan terbuka sebagai jendela aplikasi standalone dan shortcut-nya ditambahkan ke Desktop serta Start Menu.

## Pengembangan lokal

```powershell
python -m http.server 8765 --bind 127.0.0.1
# lalu buka http://localhost:8765/
```

Service worker membutuhkan `localhost` atau HTTPS.

## Deployment

Repo ini terhubung ke project Vercel **`jak-101-fm`** (tim `rachman-ai1`). Setiap push ke branch `main` otomatis membuat deployment production di https://jak-101-fm.vercel.app/.

Pengaturan Vercel: Framework Preset `Other`, tanpa build command, root directory `.` (file statis di root repo).
