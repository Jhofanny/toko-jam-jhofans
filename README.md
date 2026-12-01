# Toko Jhofan's Jual & Servis — Website

Company profile + katalog statis untuk toko jam keluarga di Sleman.
**Status: LIVE di https://jam.meyzel.my.id/ (HTTPS, Let's Encrypt).**

## Fakta toko (terverifikasi dari Google Maps + Wheree)
- Nama: Servis Jam Jhofan (juga dikenal Toko Jhofan's Jual & Servis)
- Alamat: Jl. Godean No. Km 7, Sidomoyo, Kec. Godean, Kabupaten Sleman, DI Yogyakarta 55264
- Koordinat: -7.773578, 110.316125 — masih aktif
- Jam buka: setiap hari 08:00–20:00 WIB
- Ulasan agregat (Wheree/Maps): ganti baterai mulai Rp5.000, kebanyakan servis selesai 5–15 menit, harga terjangkau, ada garansi servis — ditampilkan sebagai ringkasan di seksi "Kata pelanggan", bukan kutipan per orang.
- WhatsApp toko (dikonfirmasi user 2026-12-01): 0851-0021-6749 → semua tombol WhatsApp (11 tautan) ke https://wa.me/6285100216749 dengan teks pembuka. Nomor Maps yang lain (+62 877-3886-4544) TIDAK dipakai.

## Desain (REDESIGN 2, 2026-12-01 — lihat `docs/design.md`)
Editorial premium ala brand jam: putih + batu + tinta + satu aksen oxblood
kalem `#6e2b26`; Fraunces (display serif) + Inter (body). Hero editorial
judul penuh + foto toko asli besar; satu seksi servis gelap. Tanpa gradien,
tanpa emoji, tanpa label ALL-CAPS. Desain sebelumnya (kertas hangat +
kuningan, lalu putih + hijau pekat + Plus Jakarta Sans) sudah dibuang total.

## Struktur
- `index.html` — hero editorial, keunggulan, katalog, servis (gelap), kata pelanggan, tentang (foto asli etalase), lokasi (embed Maps), kontak
- `images-asli/` — foto asli toko hasil unduhan dari Google Maps/Wheree (sumber asli); `images/toko-1.jpg` + `images/toko-2.jpg` adalah salinannya yang dipakai situs
- `styles.css` — token desain baru (lihat `docs/design.md`)
- `images/` — foto CONTOH dari web (lihat bawah)

## Foto ASLI toko (dari Google Maps / Wheree)
| File | Isi |
|---|---|
| `images/toko-2.jpg` | Foto depan toko — plang kuning "TOKO JAM JHOFAN'S JUAL & SERVIS JAM", Jl. Godean Km 7.5 (dipakai sebagai HERO) |
| `images/toko-1.jpg` | Etalase kaca penuh tali jam (dipakai di seksi Tentang) |

Kredit di footer: "Foto toko: Google Maps / Wheree".

## Foto contoh — WAJIB diganti foto asli sebelum dianggap selesai penuh
Foto diambil dari pencarian web dan disimpan lokal (bukan hotlink):

| File | Sumber | Keterangan |
|---|---|---|
| `hero.jpg` | s.ecrater.com (listing jam tangan) | Jam tali emas, dial hitam |
| `pria.jpg` | threadcurve.com | Jam tangan pria |
| `wanita.webp` | ae01.alicdn.com | Jam tangan perempuan emas |
| `anak.jpg` | th-live-02.slatic.net | Jam tangan anak |
| `dinding.jpg` | gadgetreview.com | Koleksi jam dinding |
| `servis.jpg` | timekeepersclayton.com | Tukang jam memperbaiki mesin |

Tiap kartu katalog berlabel "Foto contoh"; footer juga menyatakan foto produk masih contoh.

## Yang masih butuh data asli dari user
1. Foto asli produk/jam (ganti foto contoh di katalog — foto toko sudah asli)
2. Daftar merk yang dijual (saat ini hanya "berbagai merk")
3. Harga contoh per produk (sengaja tidak ditulis — tidak ada datanya)

## Deploy
- VPS: `/var/www/toko-jam/`, Nginx `jam.meyzel.my.id`, HTTPS Let's Encrypt (certbot `--redirect`, live 2026-12-01)
- Deploy: `rsync -avz --delete -e "ssh -i ~/.ssh/id_ed25519" ./ root@209.97.169.72:/var/www/toko-jam/` lalu `chmod 644` file / `755` dir, `nginx -t && systemctl reload nginx`
- Perhatian: rsync harus dengan trailing slash di sumber supaya isi `images/` tidak mendarat di root.

## Verifikasi
- Playwright audit lokal (file://) 2026-12-01: 0 horizontal overflow di mobile 390px/tablet/desktop, 0 a11y violation, 0 gambar/tautan rusak, LCP good, CLS 0. Satu target ketuk kecil awal (tautan nomor telepon hero 22px) diperbaiki jadi 36px; hitungan "1" yang tersisa di audit adalah elemen tersembunyi (nav di HP / tombol mengambang di desktop).
- Error di audit hanya artefak pengujian lokal: Google Fonts + iframe Maps diblokir proxy egress VM, stylesheet file:// diblokir CORS (di perangkat sungguhan keduanya termuat normal).
- Screenshot: `~/workspace/crosscheck-toko-jam-2026-12-01/redesign-2/`

## Skill yang dipakai
- frontend-design: arah editorial "meja tukang jam", token, layout, prinsip
- unslop: audit tells SaaS-card kit di desain lama, arah baru dari dunia produk
- impeccable: mode Persuade, redesign (bukan polish) — DESIGN.md diganti total
- better-ui: radius bersarang, hover hanya `@media (hover: hover)`, tekan .96/150ms, outline gambar oklch
- ponytail: statis tanpa JS/backend — tanpa dependensi baru
- webapp-testing + playwright-browser: audit + screenshot 390px/desktop
- claude-security: situs statis — tanpa form, tanpa input user, tanpa secret, tanpa backend; satu-satunya konten eksternal adalah Google Fonts + iframe Maps resmi. Tidak ada temuan.
