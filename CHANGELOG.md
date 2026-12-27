# Catatan perubahan

## v1.0.1 (27 Desember 2026)

- **Versi web via GitHub Pages:** aplikasi bisa dibuka langsung di <https://oail-itera.github.io/itera-atmospheric-seeing-tools/>, selain diunduh sebagai berkas HTML.
- **Pemberitahuan privasi:** pita di bawah judul menyatakan bahwa citra tidak diunggah ke mana pun dan semua perhitungan berjalan lokal di browser. README memuat bagian "Privasi" yang menjelaskannya lebih rinci.
- **Footer:** tautan versi web dan kode sumber, serta keterangan "Pengolahan lokal" yang menggantikan "Untuk penggunaan lokal saja".
- **Nomor versi** kini tampil di footer aplikasi.
- **Metadata sitasi** (`CITATION.cff`) memuat URL repositori, URL versi web, dan versi 1.0.1.

Tidak ada perubahan pada metode perhitungan; hasil seeing identik dengan v1.0.0.

## v1.0.0 (21 Desember 2026)

Rilis pertama.

- Membaca FITS, TIFF 16-bit, PNG, dan JPG, dengan parameter otomatis dari header FITS.
- Mendukung sensor warna mentah (Bayer/CFA): kanal hijau terinterpolasi atau superpiksel 2×2.
- Deteksi jejak otomatis, penggabungan segmen, dan penambahan jejak manual.
- Seeing dari lebar jejak, dari goyangan centroid, dan gabungan keduanya, dengan koreksi zenit dan r₀.
- Preset sensor ZWO dan teleskop OAIL.
- Ekspor CSV per jejak, semua jejak, dan ringkasan.
