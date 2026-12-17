# Expedisi Bangrizal

Aplikasi operasional expedisi mandiri dengan penyimpanan lokal di perangkat.

## Menu
- Ringkasan
- Master Data: pelanggan, area, kendaraan, driver
- Surat Jalan
- Invoice (satu atau beberapa SJ)
- Pembayaran pelanggan (catat nominal aktual diterima; pajak hanya estimasi)
- BOP Expedisi
- Penyaluran Dana
- Laporan dan cetak
- Backup / pemulihan JSON

## Penyimpanan
- Data disimpan di browser/perangkat yang digunakan.
- Tidak memakai Supabase dan tidak tersinkron ke GasPos atau BMS.
- Data versi baru menggunakan penyimpanan terpisah agar tidak menerapkan perhitungan dan data dari aplikasi lama.
- Unduh backup secara berkala. Untuk memindahkan data ke perangkat lain, gunakan fitur Backup dan Pulihkan.

## Menjalankan
Aktifkan GitHub Pages: Settings → Pages → Deploy from a branch → branch `main` → folder `/(root)`.
