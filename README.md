# Toko Jhofan's — Jual & Servis Jam

[![Live](https://img.shields.io/badge/Live-jam.meyzel.my.id-157347?style=for-the-badge)](https://jam.meyzel.my.id/)
[![HTTPS](https://img.shields.io/badge/HTTPS-Let's_Encrypt-157347?style=for-the-badge)](https://jam.meyzel.my.id/)
[![Stack](https://img.shields.io/badge/Stack-HTML_%2B_CSS-111214?style=for-the-badge)](#teknologi)

Website company profile untuk **Toko Jhofan's Jual & Servis** — toko jam keluarga di Sleman, Yogyakarta. Satu halaman, tanpa backend: pengunjung melihat katalog, menemukan masalah jamnya, lalu chat WhatsApp.

**🌐 Live: [jam.meyzel.my.id](https://jam.meyzel.my.id/)**

## Yang ada di situs

| Seksi | Isi |
| --- | --- |
| Hero | Bukti dulu: buka hari ini, ganti baterai mulai Rp5.000, garansi — + foto toko asli |
| Fakta | Rp5.000 · 5–15 menit · 08.00–20.00 · garansi |
| Katalog | Jam tangan laki-laki, perempuan, anak, dan jam dinding |
| Servis | Ubin yang menamai masalahnya: baterai, tali & kaca, mesin, jam dinding, jam otomatis |
| Langkah | Bawa jam → periksa & estimasi gratis → diservis, ambil |
| Kata pelanggan | Ringkasan ulasan Google Maps / Wheree |
| Tentang | Cerita toko + foto etalase asli |
| FAQ | Biaya, lama servis, garansi |
| Lokasi | Alamat, jam buka, WhatsApp, peta Google Maps |

Satu aksi utama di mana-mana: **Chat WhatsApp** (11 tautan `wa.me`).

## Fakta toko — terverifikasi

- **Nama:** Servis Jam Jhofan (juga dikenal Toko Jhofan's Jual & Servis)
- **Alamat:** Jl. Godean No. Km 7, Sidomoyo, Kec. Godean, Kabupaten Sleman, DI Yogyakarta 55264
- **Jam buka:** setiap hari, 08.00–20.00 WIB
- **WhatsApp:** [0851-0021-6749](https://wa.me/6285100216749) — dikonfirmasi pemilik toko
- **Servis:** ganti baterai mulai Rp5.000, kebanyakan servis selesai 5–15 menit, bergaransi

Sumber: Google Maps + Wheree, diverifikasi 2026-12-01.

## Desain

**"Bengkel presisi yang ramah"** — putih `#ffffff`, abu lembut `#f5f5f4`, tinta `#111214`, satu aksi hijau WhatsApp `#157347` (kontras 5.87:1). Tipografi Space Grotesk (display) + Inter (body). Elemen khas: garis "tick" seperti penanda menit pada dial jam. Tanpa gradien, tanpa emoji, tanpa label ALL-CAPS. Detail lengkap di [`docs/design.md`](docs/design.md).

## Teknologi

- HTML + CSS murni — tanpa JavaScript, tanpa backend, tanpa form
- Google Fonts (Space Grotesk + Inter) + embed Google Maps resmi
- Responsif: dicek 1440px (desktop) dan 390px (HP) — 0 overflow, 0 gambar rusak

## Struktur

```text
index.html          # seluruh halaman
styles.css          # token desain + semua gaya
images/             # foto yang dipakai situs
images-asli/        # foto asli toko (sumber asli, dari Google Maps / Wheree)
docs/design.md      # brand sheet + pattern library
RAB-Website-Toko-Jam-Jhofans.xlsx   # estimasi biaya domain + server
```

## Foto

- **Foto toko asli:** `images/toko-hero.jpg` (depan toko, crop + enhancement dari foto asli) dan `images/toko-1.jpg` (etalase tali jam, hasil AI-enhance dari foto asli). Kredit di footer: "Foto toko: Google Maps / Wheree".
- **Foto katalog masih contoh** (dari web, disimpan lokal, berlabel "Foto contoh") — akan diganti foto asli produk.

## Yang masih butuh data asli

1. Foto asli produk/jam untuk katalog
2. Daftar merk yang dijual (saat ini hanya "berbagai merk")
3. Harga contoh per produk

## Deploy

- **VPS:** `/var/www/toko-jam/`, Nginx `jam.meyzel.my.id`, HTTPS via Let's Encrypt (live 2026-12-01)
- **Deploy:** `rsync` file ke VPS → `chmod 644` (file) / `755` (dir) → `nginx -t && systemctl reload nginx`
- **Catatan:** rsync dengan trailing slash di sumber supaya isi `images/` tidak mendarat di root.

## Verifikasi

- Screenshot + cek overflow Chromium lokal (file://) 2026-12-01: 0 overflow di 1440 dan 390, 6/6 gambar termuat, hero terlihat di layar pertama.
- Artefak pengujian lokal (bukan bug live): Google Fonts + iframe Maps diblokir proxy egress VM, jadi di screenshot lokal keduanya tampak gagal dimuat — di perangkat sungguhan keduanya termuat normal.
