# Toko Jhofan's — Brand sheet & design doc (REDESIGN 3, 2026-12-01)

Dibuat mengikuti **pro-design** (brand dulu, pattern library, satu momen gerak,
verification loop 1440 + 390, maks 2 putaran) dan **ux-designer**
(satu aksi dominan, hirarki, kontras AA, target sentuh, tanpa dinding teks).
Skill baru yang dipakai: `pro-design`, `ux-designer` (dipasang 2026-12-01 atas
permintaan user setelah 3 versi sebelumnya dinilai masih jelek).

## Brand sheet

- **Nama:** Toko Jhofan's Jual & Servis (Maps: Servis Jam Jhofan)
- **Suara (satu kalimat):** Langsung, jujur, hangat-lokal — toko jam keluarga
  yang menjawab dulu sebelum menjual.
- **Warna (token CSS):** putih `#ffffff`, abu lembut `#f5f5f4`, tinta
  `#111214`, redup `#55585e`, garis `#e6e6e8`, aksi hijau WhatsApp `#157347`
  (kontras 5.87:1), aksi lembut `#e7f4ec`, gelap `#111214`.
- **Tipografi:** Space Grotesk 500/700 (display — teknis, presisi jam) +
  Inter 400/500/600/700 (body). Satu keluarga display, bukan serif klasik.
- **Elemen khas:** garis "tick" seperti penanda menit pada dial jam —
  dipakai di logo (lingkaran + tick) dan garis aksen 48×4px di atas judul seksi.
- **Yang ditolak (pro-design):** krem + serif + terakota (itu versi 3 yang
  ditolak user), near-black + aksen asam, gradien ungu, kartu bulat identik
  berbayang sama, label ALL-CAPS di atas setiap judul, satu kata headline
  beda warna.

## Pattern library (tiap seksi + alasan)

- Hero: **proof-led + product-shot-led** — bukti dulu (buka hari ini,
  baterai Rp5.000, garansi), satu janji, SATU tombol WhatsApp, foto toko
  asli besar. Di HP foto naik ke atas agar layar pertama bukan dinding teks.
- Pita fakta: angka tanpa kartu (bukan grid kartu) — Rp5.000 / 5–15 menit /
  08.00–20.00 / garansi.
- Katalog: kartu foto besar + tautan WA per item (pola retail yang familier).
- Servis: **ubin yang menamai masalahnya** ("is my problem on this list?"
  dalam 5 detik) + 1 ubin CTA "Masalah lain?"; harga jujur tanpa daftar harga.
- Langkah: 3 langkah bernomor — urutan nyata (bawa → periksa & estimasi
  gratis → diservis, ambil).
- Kata pelanggan: 3 kutipan ringkasan ulasan (bukan angka saja).
- Tentang: foto etalase asli + cerita generasi.
- FAQ: 3 pertanyaan (biaya, lama, garansi) tepat di atas CTA akhir.
- Lokasi: alamat + jam + WA + peta.
- Penutup: **satu momen kaya** — panel tinta gelap dengan tombol WA besar.

## Motion

Satu momen: animasi masuk hero 600ms ease-out, bertahap. Sisanya hanya
transisi hover/fokus 150ms. `prefers-reduced-motion` menonaktifkan semua.

## Verification loop

Putaran 1 (2026-12-01): screenshot 1440 + 390 via Playwright Firefox,
cek overflow/teks terpotong/kontras/gambar rusak/kesalahan console/fokus
keyboard/hero di layar pertama — diperiksa langsung oleh pembangun sendiri
(bukan laporan agen lain), lalu perbaiki satu batch. Putaran 2: konfirmasi
sekali. Maks 2 putaran, lalu berhenti.

## Polish 3 (2026-12-01)

Putaran verifikasi sendiri (Chromium lokal, file:// — proxy VM memblokir
Google Fonts/Maps, jadi peta di screenshot lokal tampak rusak; itu artefak
lokal, bukan bug live). Temuan yang diperbaiki satu batch:
- Proof pill HP: titik hijau sempat terdampar sendirian di barisnya sendiri
  (flex-wrap). Sekarang dot inline dengan teks, membungkus natural 2 baris.
- Pita fakta HP kecil (≤480px): tadinya 1 kolom, 4 baris tinggi dengan celah
  besar — boros scroll. Sekarang tetap grid 2×2 (angka 21px, celah 16px),
  semua angka muat satu baris.
- Lokasi: alamat tertulis 2× (paragraf di bawah judul + baris Alamat).
  Paragraf di bawah judul dihapus; alamat tinggal 1× di baris Alamat.
- Katalog: kalimat "akan dipasang sebelum situs ini live resmi" sudah
  kedaluwarsa (situs live sejak 1 Des) → "foto asli produk toko akan
  dipasang menyusul".
- Bukan bug (jangan diperbaiki): header sticky yang tampak menimpa ubin
  servis di screenshot elemen adalah artefak screenshot, dan peta yang
  tampak rusak di screenshot lokal adalah proxy VM, bukan bug live.
Hasil putaran konfirmasi: 0 overflow di 1440 dan 390, 6/6 gambar termuat,
hero terlihat di layar pertama.
