# ☕ Toko Pemilihan Biji Kopi

Aplikasi e-commerce sederhana untuk penjualan biji kopi nusantara, dibangun dengan PHP Native dan MySQL. Platform ini menghubungkan petani kopi (Seller) dengan penikmat kopi (Buyer).

![Home Page](assets/screenshots/home.png)

## 📸 Screeenshots

<div style="display: flex; gap: 10px;">
  <img src="assets/screenshots/login.png" alt="Login Page" width="45%">
  <img src="assets/screenshots/seller_dashboard.png" alt="Seller Dashboard" width="45%">
</div>

## ✨ Fitur Utama

- **Multi-Role User**:
  - **Admin**: Validasi pendaftaran seller.
  - **Seller**: Mengelola produk (CRUD) dan melihat penjualan.
  - **Buyer**: Melihat katalog, pencarian, keranjang belanja, dan checkout.
- **Manajemen Produk**: Upload gambar, set harga, stok, dan deskripsi kopi (Roast Level, Acidity).
- **Proses Transaksi**: Checkout sederhana dan riwayat pembelian.
- **Desain Responsif**: Antarmuka modern menggunakan CSS native.

## 🛠️ Teknologi

- **Backend**: PHP (Native)
- **Database**: MySQL
- **Frontend**: HTML5, CSS3 (Modern UI)
- **Server**: Apache (via XAMPP)

## 🚀 Instalasi

1. **Clone/Download** repositori ini.
2. Pindahkan folder proyek ke dalam direktori `htdocs` pada instalasi XAMPP Anda.
   ```
   C:\xampp\htdocs\toko pemilihan biji kopi
   ```
3. Nyalakan **Apache** dan **MySQL** melalui XAMPP Control Panel.
4. Buka browser dan akses:
   ```
   http://localhost/toko%20pemilihan%20biji%20kopi/setup_db.php
   ```
   Halaman ini akan otomatis membuat database `toko_kopi`, tabel yang diperlukan, dan data dummy awal.
5. Setelah setup selesai, akses aplikasi utama di:
   ```
   http://localhost/toko%20pemilihan%20biji%20kopi/index.php
   ```

## 🔑 Akun Default (Demo)

Gunakan akun berikut untuk mencoba aplikasi setelah menjalankan `setup_db.php`:

| Role | Username | Password |
|------|----------|----------|
| **Admin** | `admin` | `admin` |
| **Seller** | `seller` | `seller` |
| **Buyer** | `buyer` | `buyer` |

## 📂 Struktur Folder

- `/admin` - Halaman khusus admin (validasi seller)
- `/seller` - Dashboard dan manajemen produk untuk seller
- `/assets` - Gambar dan resource statis
- `koneksi.php` - Konfigurasi koneksi database
- `setup_db.php` - Script inisialisasi database
