# Berkontribusi ke MyKos

MyKos adalah platform pencarian dan booking kos open source untuk mahasiswa
dan pemilik kos kecil, dibangun dengan Laravel. Kontribusi pertama sangat
disambut — proyek ini memang dimaksudkan sebagai pintu masuk mahasiswa ke
open source.

## Menjalankan di lokal

Syarat: PHP 8.2 atau lebih baru dan Composer. Database memakai SQLite,
jadi tidak perlu memasang MySQL.

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve
```

Buka http://127.0.0.1:8000. Akun demo untuk tiga peran (penyewa, pemilik,
admin) ada di README, semua passwordnya `password`.

## Sebelum mengirim perubahan

```bash
php artisan test
```

Semua pengujian harus lolos. Kalau menambah fitur, tambahkan pengujian
fiturnya di `tests/Feature/`.

## Cara berkontribusi

1. Buka issue dulu untuk perubahan besar, supaya arahnya disepakati.
2. Fork repo ini, buat branch dari `main`.
3. Satu pull request untuk satu perubahan. Jelaskan apa yang berubah dan
   kenapa, dalam Bahasa Indonesia atau Inggris.
4. Pastikan tidak ada data pribadi, kredensial, atau file `.env` yang ikut
   ter-commit.

## Area yang paling butuh bantuan

- Pembayaran online (saat ini booking berhenti di kode booking dan status)
- Unggah foto kos (saat ini foto memakai URL)
- Notifikasi WhatsApp/email untuk booking masuk
- Aksesibilitas peta listing dan dokumentasi Inggris

## Lisensi

Dengan berkontribusi, kamu setuju kontribusimu dilisensikan di bawah
[MIT License](LICENSE).
