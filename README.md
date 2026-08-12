# 📢 Sistem Pengaduan UMB

**Sistem Pengaduan UMB** adalah aplikasi berbasis web yang digunakan untuk membantu mahasiswa menyampaikan laporan atau pengaduan terkait fasilitas dan layanan kampus.

Aplikasi menyediakan sistem pengaduan berbasis tiket, upload foto pendukung, tracking status pengaduan, notifikasi email, serta dashboard administrator untuk mengelola dan memantau seluruh laporan.

---

## ✨ Features

### 👨‍🎓 Mahasiswa

* Melihat daftar kategori fasilitas
* Membuat pengaduan
* Mengisi detail pengaduan
* Mengunggah foto sebagai bukti
* Mendapatkan nomor tiket otomatis
* Melakukan tracking pengaduan
* Melihat status pengaduan
* Menerima notifikasi perubahan status melalui email

### 👨‍💼 Administrator

* Login administrator
* Dashboard statistik pengaduan
* Melihat seluruh pengaduan
* Melihat detail pengaduan
* Filter dan pencarian pengaduan
* Mengubah status pengaduan
* Monitoring pengaduan berdasarkan periode
* Notifikasi email ketika terdapat pengaduan baru
* Notifikasi kepada mahasiswa ketika status pengaduan berubah

---

## 🔄 Application Flow

```text
Mahasiswa
    │
    ▼
Landing Page
    │
    ▼
Pilih Kategori Fasilitas
    │
    ▼
Form Pengaduan
    │
    ├── Data Mahasiswa
    ├── Detail Pengaduan
    ├── Lokasi
    └── Foto
    │
    ▼
Submit Pengaduan
    │
    ├──────────────► Database
    │
    ├──────────────► Email Administrator
    │
    ▼
Nomor Tiket
    │
    ▼
Tracking Pengaduan
    │
    ▼
Status
    │
    ├── Pending
    ├── Diproses
    └── Selesai
```

---

## 🛠️ Tech Stack

### Backend

* PHP
* Laravel 10
* Laravel Sanctum
* Composer

### Frontend

* Blade Template
* HTML5
* CSS3
* JavaScript
* Vite

### Database

* MySQL

### Development Tools

* PHPUnit
* Laravel Pint
* Laravel Tinker
* Laravel Sail

---

## 📁 Project Structure

```text
pengaduan/
│
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Admin/
│   │   │   ├── FasilitasController.php
│   │   │   ├── LandingController.php
│   │   │   └── PengaduanController.php
│   │   │
│   │   └── Middleware/
│   │       └── AdminAuth.php
│   │
│   ├── Mail/
│   ├── Models/
│   └── Providers/
│
├── bootstrap/
├── config/
│
├── database/
│   ├── factories/
│   ├── migrations/
│   └── seeders/
│
├── public/
│   └── images/
│
├── resources/
│   ├── css/
│   ├── js/
│   └── views/
│       ├── admin/
│       ├── emails/
│       ├── layouts/
│       └── pengaduan/
│
├── routes/
│   ├── api.php
│   ├── channels.php
│   └── web.php
│
├── storage/
├── tests/
│
├── artisan
├── composer.json
├── composer.lock
├── package.json
├── package-lock.json
└── vite.config.js
```

---

## 🗃️ Database

Aplikasi menggunakan beberapa tabel utama.

### `fasilitas_categories`

Menyimpan kategori fasilitas yang dapat dipilih mahasiswa ketika membuat pengaduan.

Contoh kategori:

* Fasilitas Umum
* Ruang Kelas
* Laboratorium
* Perpustakaan
* Teknologi & IT
* Kantin
* Keamanan
* Kesehatan Kampus
* Olahraga & UKM
* Administrasi
* Lainnya

### `pengaduans`

Menyimpan seluruh data pengaduan.

Informasi yang disimpan meliputi:

* Nomor tiket
* Kategori fasilitas
* Nama mahasiswa
* NIM
* Email
* Judul pengaduan
* Deskripsi
* Lokasi
* Foto
* Status
* Waktu pengaduan

### Status Pengaduan

```text
pending
    │
    ▼
diproses
    │
    ▼
selesai
```

---

## 🎫 Ticket System

Setiap pengaduan mendapatkan nomor tiket secara otomatis.

Format:

```text
PGD-YYYYMMDD-XXXX
```

Contoh:

```text
PGD-20260812-0001
```

Nomor tiket digunakan mahasiswa untuk melakukan tracking pengaduan.

---

## 📧 Email Notification

Aplikasi memiliki sistem notifikasi email.

### Pengaduan Baru

Ketika mahasiswa membuat pengaduan:

```text
Mahasiswa
    │
    ▼
Submit Pengaduan
    │
    ├── Simpan ke Database
    │
    └── Kirim Email ke Admin
```

### Perubahan Status

Ketika administrator mengubah status pengaduan, mahasiswa akan mendapatkan email pemberitahuan.

---

## 🔐 Admin Authentication

Administrator memiliki halaman login sendiri:

```text
/admin/login
```

Setelah berhasil login, administrator dapat mengakses:

```text
/admin/dashboard
/admin/pengaduan
```

Sistem menggunakan custom middleware:

```text
AdminAuth
```

untuk melindungi halaman administrator.

---

## 📊 Admin Dashboard

Dashboard menyediakan informasi seperti:

* Total pengaduan
* Pengaduan pending
* Pengaduan diproses
* Pengaduan selesai
* Statistik pengaduan berdasarkan periode
* Monitoring perkembangan pengaduan

---

## 🚀 Installation

### Requirements

Pastikan environment sudah memiliki:

* PHP >= 8.1
* Composer
* Node.js
* npm
* MySQL
* Git

---

### 1. Clone Repository

```bash
git clone https://github.com/your-username/Sistem-Pengaduan-UMB.git
```

Masuk ke directory:

```bash
cd Sistem-Pengaduan-UMB
```

---

### 2. Install PHP Dependencies

```bash
composer install
```

---

### 3. Install Frontend Dependencies

```bash
npm install
```

---

### 4. Setup Environment

Copy `.env.example` menjadi `.env`:

```bash
cp .env.example .env
```

Untuk Windows:

```bash
copy .env.example .env
```

Kemudian sesuaikan konfigurasi database dan mail pada `.env`.

**Jangan pernah commit file `.env` ke repository.**

---

### 5. Generate Application Key

```bash
php artisan key:generate
```

---

### 6. Setup Database

Buat database MySQL terlebih dahulu, kemudian konfigurasi:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nama_database
DB_USERNAME=root
DB_PASSWORD=
```

Jalankan migration:

```bash
php artisan migrate
```

Jika ingin menggunakan data awal dari seeder:

```bash
php artisan db:seed
```

atau:

```bash
php artisan migrate --seed
```

---

### 7. Setup Storage

Buat symbolic link storage:

```bash
php artisan storage:link
```

---

### 8. Build Frontend

Untuk development:

```bash
npm run dev
```

Untuk production:

```bash
npm run build
```

---

### 9. Run Application

Jalankan Laravel development server:

```bash
php artisan serve
```

Kemudian buka:

```text
http://127.0.0.1:8000
```

---

## ⚙️ Environment Configuration

Beberapa konfigurasi penting yang perlu diatur pada `.env`:

```env
APP_NAME="Sistem Pengaduan UMB"
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=
DB_USERNAME=
DB_PASSWORD=

MAIL_MAILER=
MAIL_HOST=
MAIL_PORT=
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_ENCRYPTION=
MAIL_FROM_ADDRESS=
MAIL_FROM_NAME="${APP_NAME}"

ADMIN_EMAIL=
```

Gunakan nilai sebenarnya hanya pada file `.env` lokal/server.

---

## 🧪 Testing

Menjalankan seluruh test:

```bash
php artisan test
```

Atau menggunakan PHPUnit:

```bash
./vendor/bin/phpunit
```

---

## 🧹 Code Formatting

Project menggunakan Laravel Pint.

Jalankan:

```bash
./vendor/bin/pint
```

---

## 📦 Production

Sebelum melakukan deployment ke production, pastikan:

```bash
composer install --optimize-autoloader --no-dev
npm run build
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

Pastikan juga:

* `APP_ENV=production`
* `APP_DEBUG=false`
* database production sudah dikonfigurasi
* mail server sudah dikonfigurasi
* storage sudah memiliki permission yang benar
* `.env` tidak masuk repository
* `vendor/` tidak perlu di-commit
* `node_modules/` tidak perlu di-commit

---

## 🔒 Security

Beberapa file dan directory sengaja tidak dimasukkan ke Git:

```text
.env
/vendor/
/node_modules/
/storage/logs/
/public/build/
```

File `.env` dapat berisi informasi sensitif seperti:

* Database credentials
* Mail credentials
* API keys
* Application secrets

**Jangan meng-upload `.env` ke repository publik.**

Jika credential pernah terlanjur masuk ke Git history, credential tersebut sebaiknya segera di-rotate.

---

## 🗺️ Future Improvements

Beberapa pengembangan yang dapat dilakukan:

* Role & permission administrator
* REST API yang lebih lengkap
* Pagination dan advanced filtering
* Export laporan ke Excel/PDF
* Dashboard analytics yang lebih interaktif
* Real-time notification
* WhatsApp notification
* Riwayat perubahan status
* Audit log administrator
* Peningkatan validasi upload
* Automated testing yang lebih lengkap
* Docker deployment
* CI/CD menggunakan GitHub Actions

---

## 📄 License

Project ini dikembangkan untuk kebutuhan Sistem Pengaduan UMB.

Lisensi dapat disesuaikan dengan kebijakan institusi atau pemilik project.

---

## 👨‍💻 Author

Developed by **Satriyo M. Iqbal**

---

## 🙏 Acknowledgements

Project ini dibangun menggunakan ekosistem open-source Laravel dan berbagai package PHP/JavaScript yang mendukung proses pengembangan aplikasi web.
