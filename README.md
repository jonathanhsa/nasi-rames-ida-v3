# 🍔 Kantin Ida Farida - Sistem Pemesanan Makanan & POS Online

Sistem pemesanan makanan berbasis web (Web-Based Food Ordering & Point-of-Sale System) yang dirancang khusus untuk operasional Kantin Ida Farida. Sistem ini memadukan kemudahan pemesanan mandiri oleh pelanggan (secara online) dengan panel manajemen admin dan fitur POS (Point of Sale) untuk transaksi offline di kasir.

Aplikasi ini dibangun menggunakan framework modern **Laravel 11**, database **MySQL**, dan integrasi peta interaktif **Leaflet** serta payment gateway **Duitku** untuk memudahkan transaksi nontunai (QRIS & Virtual Account).

---

## 🌟 Fitur Utama

### 1. Panel Pelanggan (Customer Facing)
*   **Katalog Menu Interaktif**: Menampilkan menu makanan, minuman, dan snack dengan pencarian instan dan filter kategori.
*   **Peta Pengiriman Leaflet**: Penentuan lokasi pengantaran menggunakan peta interaktif dengan penanda (marker) seret-lepas (drag-and-drop).
*   **Kalkulasi Ongkir & Jarak Otomatis**: Sistem secara otomatis menghitung jarak dari koordinat kantin dan menetapkan ongkos kirim sesuai batas radius maksimal (2 km).
*   **Integrasi Pembayaran Nontunai**: Pembayaran digital aman menggunakan QRIS dan Virtual Account yang didukung oleh **Duitku Payment Gateway**.
*   **Pelacakan Pesanan Real-Time**: Status pesanan dapat dipantau dari dapur hingga diantar ke lokasi (`Dibuat` ➔ `Diantar` ➔ `Sampai` ➔ `Selesai`).
*   **Invoice Digital**: Halaman cetak invoice otomatis bertuliskan status pembayaran "LUNAS" (watermark) setelah pembayaran diverifikasi oleh webhook Duitku.
*   **Mode Gelap/Terang (Dark/Light Mode)**: Desain UI modern dengan dukungan tema yang nyaman untuk mata.
*   **Widget Chat Support**: Membantu memfasilitasi komunikasi cepat pelanggan dengan layanan kantin.

### 2. Panel Admin & Kasir (POS)
*   **Dashboard Statistik**: Grafik ringkas tentang total pesanan masuk, akumulasi pendapatan (Rupiah), serta total pelanggan terdaftar.
*   **Point of Sale (POS) Kasir**: Fitur kasir fisik offline yang memudahkan admin memasukkan pesanan pelanggan walk-in secara langsung ke dalam sistem dengan pengurangan stok otomatis.
*   **Manajemen Menu**: Modul CRUD lengkap untuk mengelola menu, mengedit harga, menyesuaikan stok, dan mengunggah gambar menu.
*   **Manajemen Status Pesanan**: Kemudahan mengupdate status pesanan (proses masak, pengiriman, hingga selesai).
*   **Manajemen Pengguna**: Mengelola akses administrator (promosi/demosi status admin) dan menghapus akun pengguna.

---

## 🛠️ Teknologi yang Digunakan

*   **Backend Framework**: [Laravel 11](https://laravel.com/) (PHP ^8.2)
*   **Frontend**: Vanilla HTML5, CSS Variables (Custom Modern UI, Glassmorphism, animations), & Javascript (ES6)
*   **Asset Bundler**: [Vite](https://vitejs.dev/)
*   **Peta & Geopolygon**: [Leaflet.js](https://leafletjs.com/) (OpenStreetMap API)
*   **Payment Gateway**: [Duitku API V2](https://www.duitku.com/)
*   **Database**: MySQL / MariaDB

---

## 📋 Persyaratan Sistem

Untuk menjalankan proyek ini di lingkungan lokal Anda, pastikan telah memenuhi persyaratan berikut:

*   **PHP**: Versi 8.2 atau lebih tinggi
*   **Database**: MySQL 8.0+ atau MariaDB 10.4+
*   **Composer**: Versi 2.0+
*   **Node.js & NPM**: Node 18.x atau lebih tinggi
*   **Web Browser**: Chrome, Firefox, Safari, atau Edge versi terbaru

---

## 🚀 Langkah-langkah Instalasi Lokal

Ikuti langkah-langkah di bawah ini untuk menjalankan aplikasi di komputer lokal Anda:

1.  **Clone atau Unduh Proyek**:
    ```bash
    git clone https://github.com/username/kantin-ida-farida.git
    cd kantin-ida-farida
    ```

2.  **Instalasi Dependensi PHP & Javascript**:
    ```bash
    composer install
    npm install
    ```

3.  **Salin File Konfigurasi Lingkungan (`.env`)**:
    ```bash
    cp .env.example .env
    ```

4.  **Generate Application Key**:
    ```bash
    php artisan key:generate
    ```

5.  **Konfigurasi Database & Environment**:
    Buka file `.env` di text editor pilihan Anda dan sesuaikan konfigurasi koneksi database serta variabel penting lainnya. (Lihat petunjuk konfigurasi aman di bawah).

6.  **Jalankan Migrasi & Database Seeder**:
    Perintah ini akan membuat semua tabel database yang diperlukan sekaligus mengisi data menu default dan akun demo.
    ```bash
    php artisan migrate --seed
    ```

7.  **Menjalankan Server Lokal**:
    Jalankan server Laravel dan compiler frontend Vite secara paralel:
    ```bash
    # Di terminal 1:
    php artisan serve

    # Di terminal 2:
    npm run dev
    ```
    Aplikasi Anda sekarang dapat diakses secara lokal di [http://127.0.0.1:8000](http://127.0.0.1:8000).

---

## 🔐 Panduan Konfigurasi Lingkungan (`.env`)

> [!WARNING]
> Jangan pernah memasukkan file `.env` asli Anda ke dalam repositori publik (GitHub). Pastikan file `.env` terdaftar di `.gitignore` agar kredensial sensitif Anda tidak bocor ke publik.

Berikut adalah struktur variabel konfigurasi di dalam file `.env` beserta petunjuk pengisiannya yang aman:

### 1. Konfigurasi Aplikasi & Database Dasar
```env
APP_NAME=KantinFarida
APP_ENV=local                  # Ubah ke 'production' saat dideploy di live server
APP_DEBUG=true                 # Ubah ke 'false' di lingkungan produksi untuk keamanan
APP_URL=http://127.0.0.1:8000  # Sesuaikan dengan domain / URL live server Anda

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=kantinfarida_db
DB_USERNAME=your_db_username   # Contoh: root
DB_PASSWORD=your_db_password   # Masukkan password database Anda (kosongkan jika bawaan XAMPP)
```

### 2. Konfigurasi Lokasi Kantin & Ongkir
Pengaturan koordinat dan nama kantin untuk kalkulasi peta Leaflet:
```env
CANTEEN_NAME="Kantin Ibu Ida"
CANTEEN_LATITUDE=-6.168417       # Koordinat lintang lokasi kantin utama
CANTEEN_LONGITUDE=106.834167     # Koordinat bujur lokasi kantin utama
CANTEEN_MAX_DELIVERY_KM=2        # Radius maksimal pengantaran (km)
```

### 3. Konfigurasi Integrasi Duitku (Sensitif)
Bagian ini mengatur koneksi dengan layanan payment gateway. **Ganti nilai-nilai di bawah dengan kredensial asli Anda saat di-deploy**:
```env
DUITKU_MERCHANT_CODE=DSXXXXX     # Dapatkan Kode Merchant dari Dashboard Portal Merchant Duitku
DUITKU_API_KEY=your_api_key_here  # Dapatkan API Key unik dari Portal Duitku
DUITKU_ENV=sandbox               # Gunakan 'sandbox' untuk testing, atau 'production' untuk live payment
DUITKU_CALLBACK_URL=http://domain-anda.com/callback # Endpoint webhook Duitku untuk memproses transaksi sukses
DUITKU_RETURN_URL=http://domain-anda.com/           # Halaman tujuan pengguna setelah pembayaran sukses
```

---

## 👥 Akun Akses Demo (Default Seeds)

Jika Anda menjalankan migrasi database beserta seeder (`php artisan migrate --seed`), Anda dapat masuk menggunakan akun demo bawaan berikut:

| Peran (Role) | Alamat Email | Kata Sandi (Password) |
|---|---|---|
| **Administrator** | `admin@ibuida.com` | `password` |
| **Pelanggan Umum** | `user@test.com` | `password` |

---

## 📄 Lisensi

Aplikasi Kantin Ida Farida dilisensikan di bawah lisensi [MIT License](LICENSE).
