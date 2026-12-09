# WHATIFSS — WhatIf Sim Studio (PWA)

Aplikasi web installable untuk memproduksi video vertikal **9:16
(1080×1920)** siap upload ke Instagram Reels & TikTok. Simulasi 100 agen
dengan saldo yang berubah tiap bulan, lengkap dengan event kejutan, HUD
live, kartu akhir, dan audio synth — semuanya dibuat di perangkat, tanpa
akun, tanpa server, tanpa API berbayar. Bisa di-install dan bekerja
offline.

Skenario bawaan: **100 warung kopi vs franchise raksasa** — 100 warung
kecil bertahan 12 bulan sementara franchise kopi gede buka di seberang
jalan.

Port dari `whatif-sim-studio` v2 (logika simulasi tidak diubah), dengan
rebrand penuh mengikuti brand kit WHATIFSS: Obsidian `#0A0A0A`, Muted
Lime `#A3B86C`, Bone White `#F2F0E9`, Concrete `#777777`.

## Menjalankan lokal

```bash
cd whatifss-pwa
python3 -m http.server 8323
```

Buka **http://localhost:8323** di Chrome/Edge. Jangan dibuka lewat
`file://` — `scenario.json` dimuat lewat `fetch` dan service worker
butuh origin http(s).

## Deploy ke GitHub Pages

Repo yang disarankan: **`whatifss`** (akun `itzmarr`) → URL
`https://itzmarr.github.io/whatifss/`. Upload seluruh isi folder ini ke
root repo (branch `main`), lalu aktifkan Pages (Settings → Pages →
Deploy from a branch → `main` / root). Tidak ada build step.

> Catatan: `start_url` dan `scope` memakai `"."` (relatif), jadi PWA
> tetap installable walau di-host di subpath seperti `/whatifss/`.

## File

| File | Isi |
|---|---|
| `index.html` | Aplikasi lengkap (HTML + CSS + JS), port dari whatif-sim-studio v2 |
| `scenario.json` | Skenario bawaan (warung kopi, 12 bulan) |
| `manifest.json` | Manifest PWA (nama, ikon, warna, display standalone) |
| `sw.js` | Service worker, cache `whatifss-v1` (naikkan versinya kalau file berubah) |
| `icons/` | Ikon 192/512, favicon 128, apple-touch-icon, maskable 512 |
| `assets/` | Simbol W + lockup WHATIFSS (SVG dari brand kit) |
| `fonts/` | Poppins 400/600/700/800 + IBM Plex Mono 400/500/600 (woff2, lokal) |

## Cara pakai

1. **Skenario** — edit JSON di panel kanan, klik **Terapkan Skenario**.
   Kalau ada yang salah, aplikasi menunjukkan field mana yang bermasalah.
   **Load Default** mengembalikan skenario bawaan.
2. **Simulasi** — ▶ Main / ⏸ Jeda / ↺ Reset. Kecepatan **1×/2×/4×**;
   estimasi durasi video tampil otomatis.
3. **Rekam** — klik **● Record & Download Video**. Simulasi di-reset,
   lalu canvas (60fps) + audio direkam. Berhenti otomatis setelah kartu
   akhir tampil 4 detik, lalu file langsung terunduh (`.webm`; `.mp4`
   kalau browser mendukung).
4. Garis **safe-zone** (atas 160px, bawah 280px, pojok kanan-bawah) hanya
   tampil di preview — tidak ikut terekam. Checkbox **mute** mematikan
   audio.
5. **Install** — tombol “↓ Install Aplikasi” muncul di header saat
   browser menawarkan instalasi (Chrome/Edge desktop & Android). Di iOS,
   pakai Share → Add to Home Screen.

## Format scenario.json

| Field | Arti |
|---|---|
| `title` | Judul besar 2 baris (`\n` = ganti baris) |
| `subtitle` | Subjudul kecil di bawah judul |
| `endingQuestion` | Pertanyaan penutup di kartu akhir (pancing komentar) |
| `months` | Total bulan simulasi (1–240, default 12) |
| `seed` | Angka seed — seed + skenario yang sama = hasil yang sama persis |
| `agentCount` | Jumlah agen (10–400, default 100) |
| `initialBalance` | `{min, max}` saldo awal tiap agen (Rp) |
| `income` | `{base, variance}` omzet bulanan (Rp) |
| `expense` | `{base, variance}` biaya operasional bulanan (Rp) |
| `safeThreshold` | Saldo di bawah ini = MEPET (Rp) |
| `target` | Saldo target akhir (Rp) |
| `fallThreshold` | Saldo ≤ ini (negatif) = TUMBANG |
| `events[]` | `{month, title, text, effect}` |

Jenis `effect`: `income` (sekali +Rp), `expense` (sekali −Rp),
`raise` (permanen +Rp/bulan), `inflate` (permanen +%), `noincome`
(bulan itu pemasukan 0), `cut` (permanen −Rp/bulan).

## Warna agen (di canvas)

- **Hijau** — aman (saldo ≥ batas aman, termasuk yang capai target)
- **Kuning** — mepet (saldo di bawah batas aman)
- **Merah** — minus / utang (saldo < 0)
- **Abu-abu** — tumbang (saldo ≤ batas jatuh; berhenti bergerak,
  tenggelam pelan)

Warna-warna ini sengaja dipertahankan dari tema Dark Modern Telemetry
asli supaya status tiap agen tetap gampang dibedakan; aksen UI (tombol,
progress bar, kicker, garis safe-zone) memakai Muted Lime sesuai brand
kit.

## Audio

100% Web Audio API, tanpa file suara. Tick tiap bulan, pop saat event,
drop pelan saat ada agen tumbang, chime saat simulasi selesai. Audio
menyala setelah klik pertama (aturan autoplay browser).

## Catatan teknis

- Tanpa framework, tanpa CDN, tanpa request eksternal saat runtime.
  Font Poppins + IBM Plex Mono dibundel sebagai woff2 lokal.
- Glow agen memakai sprite offscreen yang di-render sekali (bukan
  `shadowBlur` per frame) supaya 60fps tetap ringan.
- Simulasi memakai delta-time dan RNG ber-seed (`mulberry32`), jadi
  kecepatan konsisten saat direkam dan hasil bisa diulang.
- MediaRecorder: fallback mimeType `vp9/opus → vp8/opus → webm → mp4`,
  bitrate video ±14 Mbps.
- Service worker: precache app shell (`whatifss-v1`), navigasi
  network-first dengan fallback ke index cache, `scenario.json`
  network-first, aset lain cache-first + update di background.
