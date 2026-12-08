# Danau Lestari Trail Run 2026

Landing page statis untuk **Danau Lestari Trail Run 2026** — event trail running
penutup tahun di Danau Lestari, Pekanbaru.

Tagline: **"Berlari Bersama, AMANkan Alam selamanya"**

## Fakta event

| | |
|---|---|
| Penyelenggara | Pemerintah Kota Pekanbaru — Dispora Kota Pekanbaru |
| Race Day | Minggu, 27 Desember 2026 |
| Lokasi | Danau Lestari, Pekanbaru |
| Kategori | 10KM Trail Run — Umum Putra & Umum Putri |
| Harga tiket | Rp 100.000 per peserta |
| Kuota | 1.000 peserta |
| Pendaftaran | 11–20 Desember 2026 (atau lebih awal bila kuota penuh) |
| Race Pack Collection | 26 Desember 2026 |
| Launching | 10 Desember 2026 |

## Race pack

Jersey resmi, medali finisher, BIB + timing, water station, trek 10KM terukur.

## Isi repo

```
index.html                 halaman utama (HTML, CSS, JS terpisah)
css/style.css              seluruh gaya
js/main.js                 countdown, accordion, scroll
assets/images/             foto hero & komunitas
assets/logos/              logo Aman, Dispora, Kolaborasi, Pekanbaru
```

Tidak perlu build. Buka `index.html` langsung, atau unggah ke hosting statis.

## Catatan teknis

- **Font dari Google Fonts** (Kaushan Script, Outfit, Plus Jakarta Sans) —
  dimuat lewat `<link>`, butuh internet. Kalau venue tanpa internet, font
  perlu dilokalkan.
- **Tombol "Daftar Sekarang" mengarah ke `https://jelatix.com`** — belum ke
  halaman event spesifik. Perlu diganti begitu URL pendaftaran tersedia.
- Palet: hijau limau `#d4ff70`, hijau muda `#f4ffe0`, krem `#f5efe6`,
  magenta `#ec1c79` / `#ff4d9d` / `#db136d`, kuning `#fde047` / `#fef08a`.

## Deploy

Hosting statis apa pun. Di CloudPanel: buat site PHP kosong, arahkan root ke
folder repo, tidak perlu konfigurasi tambahan.
