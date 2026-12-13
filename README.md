<p align="center">
  <img src="docs/assets/velora-logo.jpg" alt="Velora ID" width="180" />
</p>

# Velora Inventory Pro

<div align="center">

![Developer](https://img.shields.io/badge/Developer-Mahin_Utsman_Nawawi%2C_S.H.-0284c7?style=for-the-badge)
![Laravel Version](https://img.shields.io/badge/Laravel-13.x-red?style=for-the-badge&logo=laravel)
![PHP Version](https://img.shields.io/badge/PHP-%5E8.3-777BB4?style=for-the-badge&logo=php)
![License](https://img.shields.io/badge/License-Commercial_(Draft)-1d4ed8?style=for-the-badge)

</div>

---

Sistem Manajemen Inventaris (Inventory Management System) adalah aplikasi berbasis web enterprise-grade yang dirancang untuk mengelola stok barang, transaksi penjualan (POS), pembelian ke supplier, pencatatan arus kas keuangan (buku kas), serta laporan analitik secara real-time. 

Proyek ini dibangun secara khusus untuk **Velora** dan dikembangkan sepenuhnya oleh **Mahin Utsman Nawawi, S.H.** menggunakan Laravel 13, PHP 8.3, Livewire, Alpine.js, dan Tailwind CSS.

---

## Preview aplikasi dan stack

Tampilan `/login` diambil dari aplikasi lokal pada 13 Desember 2026, tanpa login atau data operasional. Integrasi eksternal dan alur setelah login belum diuji pada preview ini.

![Preview Velora Inventory Pro](docs/assets/ui-preview.png)

### Stack diagram

![Stack Velora Inventory Pro](docs/assets/stack-diagram.png)

Diagram menunjukkan dependensi yang dideklarasikan di `package.json` dan `composer.json`. Garis putus-putus menunjukkan hubungan dependensi, bukan bukti panggilan runtime atau deployment.

| Komponen | Versi/rentang pada manifest |
|---|---|
| Alpine.js | `^3.4.2` |
| Laravel | `^13.0` |
| Eloquent | `^13.0` |
| Tailwind CSS | `^3.1.0` |
| Vite | `^7.0.7` |

Lihat [hasil verifikasi preview](docs/VERIFICATION.md) dan [sumber aset diagram](docs/ASSET-SOURCES.md). Folder paket ini bernama `Velora-Inventory-Pro`; nama remote GitHub pada panduan clone mengikuti repositori asal.

## Profil Proyek & Identitas Brand

*   **Brand / Publisher:** **Velora ID** - *Your Digital Solution Partner*
*   **Website:** https://ve-lora.my.id
*   **GitHub:** https://github.com/velora-1d
*   **WhatsApp:** 085117776596
*   **Email:** velora648@gmail.com
*   **Domisili:** Bandung, Indonesia
*   **Lead Developer:** **Mahin Utsman Nawawi, S.H.**
*   **Tujuan:** Menyediakan sistem kasir (POS), ledger stok multi-gudang, pengadaan (procurement 3-way match), manajemen kerja, dan pelaporan keuangan yang modern, akurat, dan aman.

---

## Daftar Modul & Menu Sidebar

Berikut adalah daftar menu utama yang terdapat pada sidebar aplikasi beserta fungsi dan rute teknisnya:

| Grup Sidebar | Menu Utama | Deskripsi Fungsi | Rute Teknis (`route()`) |
| :--- | :--- | :--- | :--- |
| **Utama** | 📊 Dashboard | Menampilkan ringkasan analitik keuangan real-time (Penjualan, Arus Kas Bersih, Profit) serta grafik tren penjualan harian/bulanan (ApexCharts) dan peringatan stok menipis. | `dashboard` |
| **Transaksi** | 💳 POS (Kasir) | Antarmuka kasir yang responsif untuk transaksi penjualan cepat. Mendukung diskon global, kalkulasi kembalian otomatis, struk belanja, dan state keranjang belanja persisten. | `sales.create` |
| | 🧾 Daftar Penjualan | Log riwayat seluruh transaksi penjualan, detail pesanan, opsi cetak ulang invoice, dan pencarian transaksi. | `sales.index` |
| | 🛍️ Daftar Pembelian | Manajemen Purchase Order (PO) ke pemasok dan pencatatan penerimaan barang untuk memperbarui stok fisik gudang. | `purchases.index` |
| **Kontak & Rekan**| 👥 Pelanggan (Customers) | Basis data kontak pelanggan untuk pelacakan transaksi penjualan. | `customers.index` |
| | 🏢 Pemasok (Suppliers) | Rekaman data supplier guna mempermudah pemesanan stok barang. | `suppliers.index` |
| **Katalog Produk** | 📦 Produk Barang | Manajemen detail barang, stok produk, harga beli/jual, margin profit, serta unggahan gambar produk. | `products.index` |
| | 🏷️ Kategori Produk | Pengelompokan produk secara terstruktur agar pencarian dan laporan lebih efisien. | `categories.index` |
| | ⚖️ Satuan Barang | Konfigurasi ukuran kuantitas produk (misalnya: Pcs, Kilogram, Pack, Liter, Box). | `units.index` |
| **Keuangan** | 💵 Transaksi Keuangan | Pencatatan pemasukan dan pengeluaran kas manual di luar transaksi penjualan/pembelian otomatis. | `finance.transactions.index`|
| | 📂 Kategori Transaksi | Penggolongan jenis pemasukan dan pengeluaran keuangan untuk mempermudah analisis laba/rugi. | `finance.categories.index` |
| **Sistem & Akses**| 👤 Pengguna (Users) | Manajemen hak akses pengguna sistem (administrator, kasir, staff gudang). | `users.index` |
| | ⚙️ Pengaturan | Konfigurasi profil toko serta format mata uang dinamis (posisi simbol, pemisah ribuan, pemisah desimal, presisi angka) secara instan dan global. | `settings.index` |

---

## Stack Teknologi

Sistem ini didesain menggunakan teknologi terkini untuk menjamin performa dan skalabilitas tinggi:

*   **Backend Framework:** Laravel 13.x
*   **Frontend Reactivity:** Livewire + Alpine.js
*   **UI & CSS Framework:** Tailwind CSS (Desain modern terinspirasi oleh Shadcn UI)
*   **Tabel Data:** Livewire PowerGrid (Dilengkapi pencarian instan dan AJAX filter)
*   **Visualisasi Data:** ApexCharts
*   **Paket Icon:** Blade Heroicons
*   **Database:** PostgreSQL (konfigurasi bawaan proyek melalui `.env.example`)

---

## Panduan Instalasi & Setup

Ikuti langkah-langkah di bawah ini untuk memasang proyek ini di komputer lokal Anda.

### Prasyarat Sebelum Instalasi
Pastikan sistem Anda telah terpasang:
*   PHP >= 8.3
*   Composer
*   Node.js (versi LTS direkomendasikan) & NPM
*   PostgreSQL

---

### Langkah 1: Kloning Repositori
Kloning repositori proyek ini ke komputer Anda:
```bash
git clone https://github.com/velora-1d/Inventory-Management-Sietem.git
cd Inventory-Management-Sietem
```

### Langkah 2: Cara Instalasi Otomatis (Direkomendasikan)
Proyek ini menyediakan script setup otomatis di `composer.json` untuk memasang dependensi PHP, menyalin konfigurasi `.env`, membuat application key, menjalankan migrasi database, serta memasang dan membangun asset frontend:
```bash
composer run setup
```

---

### Langkah Manual (Alternatif)
Jika Anda ingin melakukan konfigurasi langkah demi langkah secara manual, silakan ikuti petunjuk berikut:

1. **Pasang Dependensi PHP:**
   ```bash
   composer install
   ```

2. **Salin File Konfigurasi Environment:**
   ```bash
   cp .env.example .env
   ```

3. **Buat Application Key:**
   ```bash
   php artisan key:generate
   ```

4. **Konfigurasi Database PostgreSQL:**
   Proyek ini menggunakan PostgreSQL sebagai konfigurasi database bawaan. Buat database dan user PostgreSQL, lalu sesuaikan nilai berikut di file `.env`:
   ```env
   DB_CONNECTION=pgsql
   DB_HOST=127.0.0.1
   DB_PORT=5432
   DB_DATABASE=inventory_db
   DB_USERNAME=inventory_user
   DB_PASSWORD=password_database_anda
   DB_SSLMODE=require
   ```
   Sesuaikan host, nama database, user, password, dan SSL mode dengan lingkungan Anda. Untuk PostgreSQL lokal tanpa SSL, gunakan `DB_SSLMODE=prefer` atau hapus pengaturan tersebut sesuai konfigurasi server.

   > **Catatan:** Untuk koneksi MySQL dengan SSL (seperti TiDB Cloud), tambahkan juga:
   > ```env
   > MYSQL_ATTR_SSL_CA=/path/ke/cacert.pem
   > ```

4b. **Konfigurasi S3 / Object Storage (Untuk Penyimpanan File & Gambar Produk):**

   Proyek ini mendukung penyimpanan file (gambar produk, media upload) menggunakan **Amazon S3** atau provider S3-compatible lainnya (seperti MinIO, Cloudflare R2, Backblaze B2, dll).

   Ubah variabel berikut di file `.env` Anda:
   ```env
   FILESYSTEM_DISK=s3

   AWS_ACCESS_KEY_ID=your_access_key_id
   AWS_SECRET_ACCESS_KEY=your_secret_access_key
   AWS_DEFAULT_REGION=ap-southeast-1
   AWS_BUCKET=nama_bucket_anda
   AWS_USE_PATH_STYLE_ENDPOINT=false
   ```

   Jika menggunakan provider **S3-compatible** (bukan AWS asli, seperti MinIO atau storage custom), tambahkan juga:
   ```env
   AWS_ENDPOINT=https://endpoint-provider-anda.com
   AWS_URL=https://endpoint-provider-anda.com/nama_bucket_anda
   AWS_USE_PATH_STYLE_ENDPOINT=true
   ```

   > **Catatan Penting:** Jika Anda **tidak** menggunakan S3, gunakan penyimpanan lokal (default) dengan konfigurasi:
   > ```env
   > FILESYSTEM_DISK=local
   > ```
   > Kemudian jalankan perintah `php artisan storage:link` untuk membuat symlink ke folder `public/storage`.

5. **Jalankan Migrasi Database dan Seed Data:**
   Perintah ini akan membuat semua tabel database dan mengisi data contoh bawaan (produk, kategori, mata uang, dan akun admin):
   ```bash
   php artisan migrate
# Opsional, hanya setelah meninjau seeder pada database demo kosong:
# php artisan db:seed
   ```

6. **Buat Symbolic Link untuk Media / Upload:**
   ```bash
   php artisan storage:link
   ```

7. **Pasang Dependensi Frontend & Compile Asset:**
   ```bash
   npm install
   npm run build
   ```

---

### Langkah 3: Menjalankan Server Pengembangan

Setelah semua terinstal, jalankan server pengembangan menggunakan perintah bawaan:
```bash
composer run dev
```
*Perintah di atas akan menjalankan Laravel Server (serve), Vite compiler, Queue listener, dan Log listener secara bersamaan menggunakan paket `concurrently`.*

Akses sistem di browser Anda melalui alamat: **`http://localhost:8000`** atau **`http://127.0.0.1:8000`**.

---

## Informasi Akun Demo / Default

Gunakan akun berikut untuk masuk ke dashboard sistem pertama kali setelah menjalankan seeder:

*   **Username / Email:** `admin` (atau `admin@admin.com`)
*   **Password:** `password`

---

## Pengujian (Testing)

Pastikan ekstensi PHP `pdo_sqlite` (untuk konfigurasi default `phpunit.xml` in-memory) atau database testing PostgreSQL/MySQL tersedia, lalu jalankan:
```bash
php artisan test
```

## Catatan Keamanan Produksi

- Gunakan `.env.example` sebagai template dan jangan pernah menyimpan `.env` asli atau kredensial ke dalam kontrol versi.
- Di lingkungan `production`, pastikan `APP_DEBUG=false`, `LOG_VIEWER_ENABLED=false` (kecuali diperlukan dengan proteksi akses), dan `SEED_DEFAULT_ADMIN_PASSWORD` diisi dengan password kuat bila menjalankan `UserSeeder`.
- Atur `VERAPAY_WEBHOOK_SECRET` / `PAKASIR_API_KEY` / `MIDTRANS_SERVER_KEY` / `XENDIT_CALLBACK_TOKEN` melalui environment variable atau Settings terenkripsi sesuai gateway aktif.

## Lisensi & Dukungan

- Ketentuan lisensi komersial (draft, menunggu persetujuan pemilik) tersedia pada [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md).
- Atribusi pustaka open-source pihak ketiga tercantum pada [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
- Dukungan & konsultasi resmi **Velora ID**:
  - Website: https://ve-lora.my.id
  - WhatsApp: 085117776596
  - Email: velora648@gmail.com
  - Domisili: Bandung, Indonesia

---

<div align="center">
  <p><b>Velora ID</b> - Your Digital Solution Partner · Bandung, Indonesia</p>
</div>

## Deployment

Bangun aset dengan `npm run build`, arahkan document root web server ke `public/`, dan atur environment produksi dengan `APP_DEBUG=false`. Siapkan ekstensi database yang sesuai, storage, queue, dan HTTPS. Terapkan migrasi melalui prosedur rilis setelah backup. Jangan gunakan akun demo untuk operasi produksi.

## Troubleshooting

- `could not find driver`: aktifkan driver PDO yang sesuai dengan `DB_CONNECTION`.
- Aset tidak termuat: jalankan build dan periksa `public/build/manifest.json` serta document root.
- Error permission: periksa hak akses `storage/` dan `bootstrap/cache/` untuk user web server.
