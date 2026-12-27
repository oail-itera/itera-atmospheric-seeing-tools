# Itera Atmospheric Seeing Tools

Alat web untuk menghitung **seeing atmosfer** dari citra *star trail*: teleskop dibiarkan diam (tanpa tracking) sehingga bintang melintas dan meninggalkan jejak. Lebar jejak dan goyangan centroidnya diukur, lalu dikonversi menjadi seeing (FWHM, detik busur), seeing terkoreksi ke zenit, dan parameter Fried r₀.

Dikembangkan untuk Observatorium Astronomi Itera Lampung (OAIL), Institut Teknologi Sumatera.

Versi web: <https://oail-itera.github.io/itera-atmospheric-seeing-tools/> · Repositori: <https://github.com/oail-itera/itera-atmospheric-seeing-tools>

![Tampilan aplikasi](docs/screenshot.jpg)

## Menjalankan

Ada dua cara memakai aplikasi ini. Keduanya identik dan sama-sama mengolah citra **hanya di browser Anda**.

| Cara | Langkah |
|---|---|
| **Web** | Buka <https://oail-itera.github.io/itera-atmospheric-seeing-tools/>, lalu unggah citra. |
| **Unduh (luring)** | Unduh berkas HTML dari halaman [Releases](https://github.com/oail-itera/itera-atmospheric-seeing-tools/releases), buka dengan Chrome, Edge, atau Firefox, lalu unggah citra. |

### Privasi: citra tidak diunggah ke mana pun

Walaupun dibuka dari GitHub Pages, aplikasi ini **tidak mengirim citra atau hasil perhitungan ke server mana pun**. GitHub hanya mengirimkan berkas `index.html` ke browser Anda. Setelah itu, membaca FITS/TIFF/PNG/JPG, mendeteksi jejak, fitting, dan membuat CSV semuanya berjalan di komputer Anda. Aplikasi ini tidak memakai server, basis data, akun, cookie, atau analitik.

Koneksi internet hanya dipakai untuk memuat font (Google Fonts) dan, saat membuka TIFF, pustaka pembacanya (UTIF.js dari jsDelivr). Permintaan itu hanya mengambil kode dan font, tanpa data Anda. Tanpa internet, aplikasi tetap berjalan dengan font sistem, dan berkas FITS, PNG, serta JPG tetap bisa dibuka.

Riwayat perubahan ada di [`CHANGELOG.md`](CHANGELOG.md).

## Fitur

- Membaca **FITS** (BITPIX 8/16/32/−32/−64), **TIFF 16-bit**, PNG, dan JPG.
- **Parameter otomatis dari header FITS:** `XPIXSZ`, `XBINNING`, `FOCALLEN`, `APTDIA`/`FOCRATIO`, `DEC`/`OBJCTDEC`, `CENTALT`/`OBJCTALT`/`AIRMASS`, `EXPTIME`, `BAYERPAT`, `ROWORDER`, `SATURATE`, serta kondisi cuaca (`WINDSPD`, `CLOUDCVR`, `HUMIDITY`).
- **Sensor warna mentah (Bayer/CFA):** kanal hijau diinterpolasi pada resolusi penuh, atau superpiksel 2×2.
- **Deteksi jejak otomatis:** analisis komponen utama, penyaringan arah dominan, dan penggabungan segmen yang terputus. Jejak juga bisa ditambah atau dihapus secara manual.
- **Fit Gauss + latar** (Levenberg–Marquardt) pada profil yang tegak lurus jejak, di setiap langkah sepanjang jejak.
- **Tiga estimasi seeing:** dari lebar jejak, dari goyangan centroid (tilt), dan gabungan keduanya (eksposur panjang). Ada juga koreksi airmass ke zenit dan r₀ pada 500 nm.
- **Preset** sensor (ZWO ASI2600MM Pro, ASI533MM Pro, ASI533MC Pro) dan teleskop (GSO 10″ RC f/8, Askar 80PHQ f/5,7, OZT ALTS 1200/152).
- **Ekspor CSV:** per jejak (data per sampel), semua jejak, dan ringkasan.

## Metode singkat

| Besaran | Rumus |
|---|---|
| Laju drift | `v = 15,041″/s · cos δ`, dengan posisi sepanjang jejak sebagai waktu `t = s / v` |
| Skala piksel | `206,265 · ukuran_piksel(µm) · binning / fokus(mm)` ″/px |
| Seeing dari lebar | `FWHM = 2,3548 σ`, lalu difraksi `1,03 λ/D` dan FWHM instrumen dikurangkan secara kuadratur |
| Seeing dari goyangan | `σ² = 0,17 (λ/D)² (D/r₀)^(5/3)`, `ε = 0,98 λ/r₀` |
| Gabungan | `σ_LE² = σ_lebar² + σ_goyang²` |
| Koreksi zenit | `ε_zenit = ε · X^(−3/5)` (airmass Kasten–Young) |

Batasan, sampling, dan sumber galat dijelaskan di bagian *Metode dan batasan* di dalam aplikasi.

## Mengaktifkan GitHub Pages (untuk pengelola)

1. Buka **Settings → Pages** di repositori ini.
2. Pada **Build and deployment**, pilih *Source*: **Deploy from a branch**, branch **main**, folder **/ (root)**, lalu **Save**.
3. Tunggu beberapa menit sampai alamat <https://oail-itera.github.io/itera-atmospheric-seeing-tools/> aktif.

GitHub Pages gratis untuk repositori publik. Setiap commit ke `main` otomatis memperbarui versi web.

## Cara mengutip

Bila hasil dari alat ini dipakai dalam publikasi atau laporan:

> Tim Pengembang Itera Atmospheric Seeing Tools (2026). *Itera Atmospheric Seeing Tools*. Observatorium Astronomi Itera Lampung, Institut Teknologi Sumatera.

Metadata sitasi tersedia di [`CITATION.cff`](CITATION.cff).

## Kredit

Dikembangkan oleh Tim Pengembang Itera Atmospheric Seeing Tools di Observatorium Astronomi Itera Lampung, Institut Teknologi Sumatera, dengan bantuan Claude Opus 5.5 (Anthropic).

Rujukan metode dan perangkat lunak pihak ketiga tercantum di [`CREDITS.md`](CREDITS.md).

## Lisensi

Kode sumber dirilis di bawah [lisensi MIT](LICENSE).

**Logo ITERA** (`assets/logo-itera.png`, dan versi yang disematkan di `index.html`) adalah milik Institut Teknologi Sumatera dan **tidak** termasuk dalam lisensi MIT. Bila Anda membuat turunan aplikasi ini di luar ITERA, hapus atau ganti logonya.
