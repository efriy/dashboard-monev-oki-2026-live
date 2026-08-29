# Dashboard Monev OKI - GitHub Pages + Google Sheets

## Format tab Google Sheets
Buat tab `Dashboard_Bulanan` dengan header: `Bulan | RPD | Realisasi | Status_RPD`.
Buat tab `Dashboard_Kegiatan` dengan header: `ID | RO | Subkomponen | Akun | Pagu | Realisasi | Kualitas | Tindak_Lanjut`.

## Google Cloud
1. Buat project Google Cloud dan aktifkan Google Sheets API.
2. Buat service account dan unduh key JSON.
3. Bagikan spreadsheet ke email service account sebagai Viewer.

## GitHub
1. Upload seluruh isi paket ke root repository.
2. Settings > Secrets and variables > Actions > New repository secret.
3. Nama secret: GOOGLE_SERVICE_ACCOUNT_JSON. Nilai: seluruh isi file JSON service account.
4. Tambahkan Repository variables:
   - SPREADSHEET_ID = 1oZSTyFjqSsPjd8I6-cSjoTBu_2l9qj9LRFSkv0m8P8E
   - MONTHLY_RANGE = Dashboard_Bulanan!A1:D100
   - ACTIVITIES_RANGE = Dashboard_Kegiatan!A1:H1000
5. Settings > Actions > General > Workflow permissions > Read and write permissions.
6. Actions > Sinkronisasi Google Sheets > Run workflow untuk uji awal.
7. Settings > Pages > Deploy from a branch > main / root.

Workflow berjalan setiap 15 menit (menit 07,22,37,52) dan dapat dijalankan manual. Dashboard memuat ulang data setiap 5 menit saat terbuka.

PERINGATAN: Jika GitHub Pages bersifat publik, data/dashboard.json juga publik. Gunakan hanya data yang aman dipublikasikan atau GitHub Enterprise Cloud Pages privat.
