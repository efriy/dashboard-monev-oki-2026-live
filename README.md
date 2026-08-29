# Dashboard OKI - Seluruh Sheet Google Sheets

Paket ini membaca semua sheet yang terlihat dari workbook Google Sheets. Sheet baru akan ikut dibaca otomatis jika memiliki header yang dikenali.

## Instalasi singkat
1. Upload seluruh isi paket ke root repository GitHub.
2. Buat Google Cloud service account, aktifkan Google Sheets API, dan bagikan workbook sebagai Viewer ke email service account.
3. Repository > Settings > Secrets and variables > Actions > New repository secret:
   - Nama: GOOGLE_SERVICE_ACCOUNT_JSON
   - Nilai: seluruh isi key JSON service account
4. Tambahkan Repository variable:
   - SPREADSHEET_ID = 1oZSTyFjqSsPjd8I6-cSjoTBu_2l9qj9LRFSkv0m8P8E
5. Settings > Actions > General > Workflow permissions > Read and write permissions.
6. Actions > Sinkronisasi Seluruh Google Sheets > Run workflow.
7. Settings > Pages > Deploy from branch > main > root.

## Header yang dikenali
Bulan, RO/Uraian RO, Subkomponen/Uraian Subkomponen/Kegiatan, Akun/Kode Akun, Pagu/Anggaran, RPD/Target RPD, Realisasi/Real/Actual, Status RPD, Kualitas, Tindak Lanjut.

PENTING: GitHub Pages publik membuat data/dashboard.json publik. Gunakan hanya untuk data yang boleh dipublikasikan, atau gunakan GitHub Enterprise Cloud Pages privat.
