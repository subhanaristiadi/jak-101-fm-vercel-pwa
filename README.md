# JAK 101 FM · Radio Jakarta

PWA radio streaming untuk **JAK 101 FM Jakarta (101.0 MHz)**. Aplikasi berjalan sebagai jendela standalone di Vivaldi dan di-deploy otomatis lewat Vercel.

- **Live:** https://jak-101-fm.vercel.app/
- **Repo:** https://github.com/subhanaristiadi/jak-101-fm
- **Stream radio:** `https://ic2.mari.co.id:8443/jakfm`
- **Dengarkan di NOICE:** https://open.noice.id/catalog/92ef0b2b-061a-482d-bf2c-8b9fe6a49d84

## Sosial media

Pantau JAK 101 FM di sosial media:

| Platform | Akun | Tautan |
| --- | --- | --- |
| Instagram | [@jak101fm](https://www.instagram.com/jak101fm/?hl=en) | https://www.instagram.com/jak101fm/?hl=en |
| TikTok | [@jak101fm](https://www.tiktok.com/@jak101fm?lang=en) | https://www.tiktok.com/@jak101fm?lang=en |

Kedua tautan tersedia sebagai kartu dengan logo Instagram dan TikTok di halaman PWA (bagian **"Pantau JAK 101 FM di sosial media"**) dan di web Vercel, terbuka di tab baru (`target="_blank"` + `rel="noopener noreferrer"`).

## Fitur

- Pemutar siaran langsung dengan kontrol volume, mute, stop, dan coba lagi saat koneksi terputus.
- Kartu sosial media dengan logo resmi Instagram dan TikTok yang mengarah ke akun `@jak101fm`.
- Tampilan radio retro yang dirapikan: casing receiver, layar frekuensi dengan efek scanline, needle yang bergerak saat menyambung, dan indikator animasi saat siaran diputar. Responsif untuk jendela PWA, ponsel, dan layar pendek.
- Font self-hosted (Barlow dan IBM Plex Mono) di folder `fonts/`, jadi tampilan tetap sama dan bisa dipakai offline.
- Installable PWA: `manifest.webmanifest` dengan mode `standalone`, ikon 192/512/maskable, dan `apple-touch-icon`.
- Service worker (`sw.js`) untuk app-shell yang bisa dibuka saat offline (termasuk font dan ikon). Request lintas origin (stream radio dan tautan NOICE/media sosial) tidak disentuh cache.
- Tanpa build step dan tanpa dependensi — cukup file statis.

## Struktur

| File | Keterangan |
| --- | --- |
| `index.html` | Halaman aplikasi (HTML, CSS, dan JavaScript inline) |
| `manifest.webmanifest` | Manifest PWA (nama, ikon, warna tema) |
| `sw.js` | Service worker app-shell (`jak101fm-shell-v2`) |
| `vercel.json` | Header HTTP untuk `sw.js`, manifest, ikon, dan font |
| `icons/` | Ikon PNG 192, 512, maskable 512, dan apple-touch-icon |
| `fonts/` | Font WOFF2 self-hosted: Barlow (500/700/800) dan IBM Plex Mono (500/600/700) |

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
