<div align="center">

<img src="public/images/logo-bun.webp" alt="Logo Yayasan Bakti Umat Nusantara" width="280">

# Yayasan Bakti Umat Nusantara (YABUN) Cabang Kubu Raya

Portal web resmi dan sistem administrasi Yayasan Bakti Umat Nusantara (YABUN) Cabang Kubu Raya & Pontianak, Kalimantan Barat. Aplikasi ini menyajikan profil lembaga, katalog program sosial, dokumentasi kegiatan, artikel program, serta pelaporan transparansi donasi.

[Website Resmi](https://yabunkuburaya.org) · [Daftar Isi](#daftar-isi) · [Instalasi Lokal](#instalasi-lokal)

[![E2E Tests](https://github.com/rikzandompay/YabunKubuRaya/actions/workflows/e2e.yml/badge.svg)](https://github.com/rikzandompay/YabunKubuRaya/actions/workflows/e2e.yml)
![PHP 8.3+](https://img.shields.io/badge/PHP-8.3%2B-777BB4?logo=php&logoColor=white)
![Laravel 13](https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white)
![Filament 3.2](https://img.shields.io/badge/Filament-3.2-FDAE4B)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)

</div>

---

## Daftar Isi

- [Ringkasan Fitur](#ringkasan-fitur)
- [Teknologi yang Digunakan](#teknologi-yang-digunakan)
- [Keamanan Aplikasi](#keamanan-aplikasi)
- [Instalasi Lokal](#instalasi-lokal)
- [Pengujian dan Kualitas Kode](#pengujian-dan-kualitas-kode)
- [Deployment](#deployment)
- [Struktur Direktori](#struktur-direktori)
- [Kontak dan Lisensi](#kontak-dan-lisensi)

---

## Ringkasan Fitur

### Portal Publik

| Halaman / Bagian | Rute | Deskripsi |
| :--- | :--- | :--- |
| Beranda & Profil Lembaga | `/` | Menampilkan Hero, sejarah singkat YABUN Cabang Kubu Raya sejak 2020, penerima manfaat, visi dan misi, legalitas lembaga (Notaris/PPAT, Dinas Sosial Kubu Raya, BAZNAS Kubu Raya), katalog program, serta program unggulan Pembangunan Rumah Tahfidz. |
| Transparansi & Rekening Donasi | `/#transparansi-donasi`, `/#donasi` | Ringkasan pemasukan dana untuk kategori Jumat Berkah, Donasi Bantuan, dan Pembangunan Pondok Tahfidz yang terhubung ke basis data melalui `FinanceSummaryService` (cache 5 menit dan invalidasi otomatis saat ada mutasi), disertai daftar rekening bank aktif, tombol salin nomor rekening, dan konfirmasi WhatsApp. |
| Galeri Kegiatan | `/galeri` | Dokumentasi foto kegiatan dengan filter kategori (`Semua`, `Jumat Berkah`, `Donasi`, `Dzikir`), pagination 12 foto per halaman, serta respons JSON untuk tab filter pada halaman beranda. |
| Artikel Program | `/artikel`, `/artikel/{slug}` | Daftar berita dan laporan kegiatan dengan pencarian kata kunci, filter kategori (`Keagamaan`, `Pendidikan`, `Sosial`), filter rentang tanggal terbit, serta artikel terkait pada halaman detail. |
| SEO & Peta Situs | `/sitemap.xml`, `/robots.txt` | Metadata Open Graph, Twitter Card, JSON-LD `Organization` dan `LocalBusiness`, serta `sitemap.xml` dinamis yang di-cache dan diperbarui otomatis saat artikel berubah. |

### Panel Admin (`/admin`)

Autentikasi admin ditangani oleh Filament (`/admin/login`) dan diarahkan ke modul administrasi terintegrasi dengan dukungan mode terang dan gelap:

| Modul | Rute | Deskripsi |
| :--- | :--- | :--- |
| Dashboard | `/admin/dashboard` | Empat kartu KPI dengan grafik sparkline SVG, grafik batang donasi (harian, mingguan, bulanan, tahunan), grafik donat proporsi kategori, daftar donatur teratas, tabel transaksi terbaru, filter periode, dan ekspor CSV (`/admin/dashboard/export`). |
| Kegiatan Foto | `/admin/galeri` | Unggah, ubah, dan hapus foto dokumentasi kegiatan beserta kategori, tanggal kegiatan, dan penanda unggulan (`is_featured`). |
| Katalog Program | `/admin/katalog` | Pengelolaan item katalog aktif dan nonaktif per program induk (Jumat Berkah, Tahsin & Tahfiz, Santunan Anak Yatim, Zakat Mal dan Fitrah, Kurban). |
| Artikel Program | `/admin/artikel` | Pengelolaan artikel, gambar header, ringkasan, status publikasi, dan filter kategori program. |
| Donatur | `/admin/donatur` | Pencatatan donatur (`individu`, `lembaga`, `anonim`), pencarian nama atau nomor HP, filter tipe dan kategori, serta riwayat transaksi donatur. |
| Manajemen Keuangan | `/admin/keuangan` | Pencatatan transaksi pemasukan dan pengeluaran per kategori dengan pembaruan saldo otomatis, filter jenis dan kategori, serta unduh laporan PDF (`/admin/keuangan/pdf`). |
| Pengaturan | `/admin/setting` | Pengaturan profil yayasan (nama, email, kontak WhatsApp, alamat, visi, misi), manajemen rekening bank donasi aktif, serta pembaruan akun dan kata sandi admin. |

---

## Teknologi yang Digunakan

| Lapisan | Teknologi |
| :--- | :--- |
| Bahasa & Framework | PHP `^8.3` (target server PHP `8.4`), Laravel Framework `^13.17` |
| Panel & Autentikasi | Filament `^3.2`, Blade Templates, paket lokal `yabun/filament-cms` |
| Frontend & Gaya | Tailwind CSS `^4.0`, Alpine.js `^3.17`, Lenis `^1.3`, Vite `^8.0` |
| Ekspor Laporan | `barryvdh/laravel-dompdf` `^3.1` (PDF), streaming CSV UTF-8 BOM |
| Basis Data | SQLite (default lokal dan pengujian), MySQL (production) |
| Pengujian & Linter | PHPUnit `^12.5`, Playwright `^1.63`, Laravel Pint `^1.27` |

---

## Keamanan Aplikasi

- Rute `/admin/*` dilindungi middleware `auth`, `AuthenticateSession`, dan `EnsureUserIsAdmin` (khusus peran `admin` atau `superadmin`), serta policy otorisasi per resource (`ArticlePolicy`, `DonaturPolicy`, `FinancialTransactionPolicy`, `GalleryPhotoPolicy`, `KatalogPolicy`, `RekeningBankPolicy`).
- `SecurityHeadersMiddleware` menyertakan header `X-Frame-Options`, `X-Content-Type-Options`, `Strict-Transport-Security`, `Referrer-Policy`, `Permissions-Policy`, `Cross-Origin-Opener-Policy`, dan `Content-Security-Policy` pada seluruh respons web dan panel admin.
- Rate limiter membatasi pencarian publik (`public-search`: 60/menit), ekspor laporan (`admin-export`: 15/menit), dan aksi pengaturan sensitif (`admin-sensitive`: 10/menit).
- Unggahan gambar dibatasi pada format `jpg`, `jpeg`, `png`, dan `webp` (maksimal 5 MB, dimensi maksimal `4096x4096`), konten HTML artikel disaring dengan `Str::sanitizeHtml`, dan sel ekspor CSV dinetralkan dari awalan formula spreadsheet.
- Aktivitas administratif sensitif dicatat ke channel log `security` (`storage/logs/security.log`), disertai enkripsi sesi pada `.env.example` dan dukungan donatur bertipe `anonim`.

---

## Instalasi Lokal

### Prasyarat

- PHP `>= 8.3` (disarankan PHP `8.4` dengan ekstensi `intl`, `mbstring`, `xml`, `ctype`, `iconv`, `pdo_sqlite`, `fileinfo`)
- Composer
- Node.js `>= 20` dan npm

### Langkah Setup

1. Clone repositori dan masuk ke direktori proyek:

   ```bash
   git clone https://github.com/rikzandompay/YabunKubuRaya.git
   cd YabunKubuRaya
   ```

2. Siapkan berkas environment dan database SQLite:

   ```bash
   cp .env.example .env
   touch database/database.sqlite
   ```

3. Pasang dependensi PHP dan JavaScript, jalankan migrasi, lalu build aset:

   ```bash
   composer run setup
   ```

   Atau jalankan secara bertahap:

   ```bash
   composer install
   php artisan key:generate
   php artisan migrate
   npm install
   npm run build
   ```

4. Buat symlink storage publik dan isi data awal lokal:

   ```bash
   php artisan storage:link
   php artisan db:seed
   ```

   > Catatan: Pada environment `local` atau `testing`, `DatabaseSeeder` membuat akun admin contoh (`admin@example.com` dengan kata sandi `password`) beserta data awal program, rekening contoh, dan galeri foto. Jangan gunakan kredensial contoh tersebut di server produksi.

5. Jalankan server pengembangan:

   ```bash
   composer run dev
   ```

   Perintah di atas menjalankan server Laravel (`php artisan serve`), queue listener, Pail log watcher, dan Vite dev server secara bersamaan. Setelah berjalan, portal publik dapat diakses di `http://127.0.0.1:8000` dan panel admin di `http://127.0.0.1:8000/admin`.

---

## Pengujian dan Kualitas Kode

### PHPUnit (Unit & Feature Tests)

Suite PHPUnit menggunakan SQLite in-memory sesuai konfigurasi pada `phpunit.xml`:

```bash
composer test
# atau
php artisan test
```

### Playwright (End-to-End Tests)

Untuk pengujian E2E secara lokal, jalankan `E2ETestSeeder` terlebih dahulu (khusus environment `local` atau `testing`) untuk menyiapkan data deterministik, lalu jalankan Playwright:

```bash
npx playwright install chromium   # jika browser Playwright belum terpasang
php artisan db:seed --class=E2ETestSeeder
npm run test:e2e
```

Untuk mode headless (tanpa membuka jendela browser):

```bash
npm run test:e2e:headless
```

### Format Kode PHP (Laravel Pint)

```bash
./vendor/bin/pint
```

---

## Deployment

Repositori ini menyertakan dua workflow GitHub Actions pada `.github/workflows/`:

- Workflow `e2e.yml` menjalankan setup aplikasi, seeding `E2ETestSeeder`, build aset Vite, dan pengujian Playwright Chromium pada setiap `push` serta `pull_request` ke branch `main` atau `master`.
- Workflow `deploy.yml` menjalankan deployment otomatis ke server VPS melalui SSH pada setiap `push` ke branch `main` (`git pull`, `composer install --no-dev --optimize-autoloader`, `php artisan migrate --force`, `php artisan optimize`, penyesuaian izin folder, dan reload `php8.4-fpm`).

Untuk environment produksi, sesuaikan konfigurasi `.env` mengikuti bagian checklist produksi di `.env.example` (atur `APP_ENV=production`, `APP_DEBUG=false`, `APP_URL=https://yabunkuburaya.org`, `SESSION_SECURE_COOKIE=true`, `TRUSTED_PROXIES`, serta koneksi MySQL).

---

## Struktur Direktori

```text
├── app/
│   ├── Filament/                # Konfigurasi pages & resources Filament
│   ├── Helpers/                 # Helper global (format_rupiah)
│   ├── Http/
│   │   ├── Controllers/         # Controller publik & modul admin (/admin/*)
│   │   └── Middleware/          # EnsureUserIsAdmin & SecurityHeadersMiddleware
│   ├── Models/                  # Eloquent models (Article, Donatur, FinancialTransaction, dll.)
│   ├── Policies/                # Policy otorisasi per resource
│   ├── Providers/               # AppServiceProvider & AdminPanelProvider
│   ├── Services/                # FinanceSummaryService & layanan admin
│   └── Support/                 # SecurityAudit logger
├── database/
│   ├── migrations/              # Skema tabel yayasan, galeri, artikel, donatur, & keuangan
│   └── seeders/                 # DatabaseSeeder, E2ETestSeeder, dan seeder modul
├── packages/yabun/filament-cms/ # Paket lokal plugin Filament CMS
├── public/                      # Aset publik, logo, favicon, dan hasil build Vite
├── resources/
│   ├── css/ & js/               # Tailwind CSS v4, Alpine.js, Lenis smooth scroll
│   └── views/                   # Template Blade portal publik & panel admin
├── routes/web.php               # Definisi rute publik, SEO, dan admin
└── tests/
    ├── Feature/                 # Pengujian fitur, modul admin, SEO, & keamanan
    ├── Unit/                    # Pengujian unit
    └── e2e/                     # Pengujian end-to-end Playwright
```

---

## Kontak dan Lisensi

**Yayasan Bakti Umat Nusantara (YABUN) Cabang Kubu Raya**  
Komplek Pondok Indah Lestari, Jln. Harmoni III Blok H4 No. 2, RT. 005/RW. 011, Desa Parit Baru, Kec. Sungai Raya, Kabupaten Kubu Raya, Kalimantan Barat 78123  
Website: [https://yabunkuburaya.org](https://yabunkuburaya.org)

Proyek ini menggunakan lisensi [MIT](https://opensource.org/licenses/MIT) sebagaimana tercantum pada `composer.json`.
