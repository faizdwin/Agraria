# Ruang Agraria

Blog statis berbahasa Indonesia tentang kajian konflik agraria, penguasaan tanah, reforma agraria, dan keadilan sosial.

## Menjalankan lokal
Buka `index.html` di browser. Tidak membutuhkan instalasi atau build tools.

## Deploy ke GitHub Pages
1. Buat repository baru di GitHub.
2. Unggah `index.html` dan `README.md` ke root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses deploy. GitHub akan menampilkan URL website di halaman Pages.

## Mengubah konten
Artikel ditulis dalam array `articles` di bagian `<script>` pada `index.html`. Setiap artikel memiliki `id`, `cat`, `date`, `time`, `title`, `desc`, dan `body`.
Kategori yang tersedia: `Konsep`, `Kebijakan`, `Studi kasus`, dan `Metode`.

## Catatan editorial
- Angka konflik 2024 pada halaman utama merujuk pada pemantauan Konsorsium Pembaruan Agraria (KPA), bukan sensus seluruh sengketa tanah di Indonesia.
- Bedakan data, interpretasi, dan opini. Periksa sumber asli sebelum mengutip atau memperbarui angka.
- Artikel studi kasus saat ini berupa kerangka analisis umum, bukan klaim temuan lapangan pada lokasi tertentu.

## Sumber awal
- KPA, Catatan Akhir Tahun 2024: https://www.kpa.or.id/2025/01/adakah-reforma-agraria-di-bawah-komando-prabowo/
- Sistem Monitoring Konflik Agraria KPA: https://monitoringkonflik.kpa.or.id/data/2024.html
- TAP MPR RI No. IX/MPR/2001: https://jdihn.go.id/files/2098/2001tapmprIX.pdf
- Ribot, J.C. & Peluso, N.L. (2003), “A Theory of Access”, Rural Sociology 68(2), 153–181. DOI: https://doi.org/10.1111/j.1549-0831.2003.tb00133.x
