# Bengkel Cat & Body Repair Rudi

Website profil, katalog layanan, dan portfolio untuk **Bengkel Cat & Body Repair Rudi** — bengkel cat dan body repair mobil & motor di Batang, Jawa Tengah. Dibangun sebagai satu aplikasi Laravel fullstack (Blade + admin panel) dan di-deploy ke Vercel.

**Live:** https://www.bengkelrudi.my.id

## Fitur

### Publik
- **Home** — hero, preview layanan, portfolio terbaru, tentang bengkel, lokasi (Google Maps lazy-load), CTA WhatsApp.
- **Layanan** — daftar layanan + halaman detail dengan kisaran harga dan portfolio terkait.
- **Portfolio** — galeri hasil pengerjaan dengan foto before/process/after dan video, halaman detail per proyek.
- **Tentang & Kontak** — informasi bengkel dan tombol konsultasi WhatsApp.
- **SEO** — meta per halaman, `sitemap.xml` dinamis, `robots.txt`, Google Search Console verification.

### Admin (`/admin`)
- Login dengan JWT yang disimpan di cookie HttpOnly + logout blacklist.
- CRUD layanan (aktif/nonaktif, harga, detail).
- CRUD portfolio: banyak gambar per proyek, urutan gambar, upload video, publish/unpublish.
- Upload gambar langsung ke Cloudinary (signed upload) + pembersihan media orphan.
- Manajemen akun admin & site settings (khusus `SUPER_ADMIN`).

## Tech Stack

- **Laravel 10** (PHP ^8.1), Blade, server-side validation
- **Tailwind CSS** + **Vite**
- **PostgreSQL** (Supabase)
- **Cloudinary** untuk penyimpanan gambar/video
- **php-open-source-saver/jwt-auth** untuk autentikasi admin
- **Vercel** (`vercel-php@0.9.0`) sebagai hosting

## Menjalankan Secara Lokal

Prasyarat: PHP 8.1+, Composer, Node.js 18+, database PostgreSQL.

```bash
git clone <repo-url> && cd portofolio-bengkel-rudi
composer install
npm install

cp .env.example .env
php artisan key:generate
```

Isi variabel wajib di `.env`:

| Variabel | Keterangan |
|----------|------------|
| `DB_*` | Koneksi PostgreSQL (Supabase) |
| `ADMIN_INITIAL_PASSWORD` | Password super admin awal, **wajib** saat migration pertama |
| `JWT_SECRET` | Isi dengan `php artisan jwt:secret` |
| `CLOUDINARY_URL` / `CLOUDINARY_CLOUD_NAME` / `CLOUDINARY_API_KEY` / `CLOUDINARY_API_SECRET` | Kredensial Cloudinary |

Lalu:

```bash
php artisan migrate
npm run build   # atau: npm run dev
php artisan serve
```

Buka http://localhost:8000. Panel admin di `/admin/login`.

Membuat super admin tambahan:

```bash
php artisan admin:create-super
```

Membersihkan upload Cloudinary yang tidak terpakai:

```bash
php artisan media:prune-orphans
```

## Deploy ke Vercel

Konfigurasi sudah tersedia di `vercel.json` (runtime `vercel-php`, entry `api/index.php`).

1. Import repo ke Vercel.
2. Set environment variables yang sama seperti `.env` (production: `APP_ENV=production`, `APP_DEBUG=false`, `APP_URL=https://www.bengkelrudi.my.id`, `LOG_CHANNEL=stderr`, `SESSION_SECURE_COOKIE=true`).
3. `APP_CONFIG_CACHE`, `APP_ROUTES_CACHE`, `VIEW_COMPILED_PATH`, dll. sudah diarahkan ke `/tmp` lewat `vercel.json`.

## Testing

```bash
php artisan test
```

## Struktur Proyek

```
app/
  Http/Controllers/Frontend/   # halaman publik
  Http/Controllers/Admin/      # panel admin (layanan, portfolio, user, settings)
  Http/Middleware/             # AdminJwt, SuperAdmin
  Models/                      # Service, Portfolio, PortfolioImage, SiteSetting, User, MediaUpload
  Services/CloudinaryService.php
  Console/Commands/            # admin:create-super, media:prune-orphans
database/migrations/           # skema tabel + admin awal
resources/views/               # Blade (pages, admin, layouts)
routes/web.php                 # semua route publik & admin
```

## Dokumentasi

- [`PRD.md`](PRD.md) — kebutuhan produk & arsitektur
- [`TIMELINE.md`](TIMELINE.md) — rencana pengerjaan
- [`CHECKLIST.md`](CHECKLIST.md) — checklist fitur
- [`docs/baseline-audit.md`](docs/baseline-audit.md) — audit baseline

## Lisensi

Kode proyek ini dibuat untuk Bengkel Cat & Body Repair Rudi. Framework Laravel berlisensi MIT.
