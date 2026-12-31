# Dany Teknik

Halaman profil (landing page) sederhana untuk **Dany Teknik**, jasa service TV LCD, LED, Plasma & OLED di Grogol Petamburan, Jakarta Barat.

Situs ini berupa satu file HTML statis tanpa proses build, tanpa framework, dan tanpa dependensi yang perlu di-install.

## Fitur

- **Header sticky** dengan nama usaha dan tombol "Hubungi WA".
- **Hero section** berisi judul layanan, deskripsi singkat, banner logo, dan dua tombol aksi (konsultasi WhatsApp dan lihat lokasi).
- **Daftar layanan**: ganti backlight LED, servis mainboard & power, dan penanganan semua merek TV.
- **Lokasi & jam operasional**: alamat lengkap, jam buka, nomor telepon, tombol salin alamat, dan tombol chat WhatsApp.
- **Responsif** untuk ponsel maupun desktop (Tailwind CSS via CDN).

## Struktur Berkas

| Berkas | Keterangan |
| --- | --- |
| `index.html` | Seluruh halaman: markup, styling, dan satu fungsi JavaScript (`salinAlamat()`). |
| `dany_logo_s.jpeg` | Banner logo yang dipakai di hero section (800 × 450). |
| `dany_logo.jpeg` | Versi resolusi penuh dari logo, saat ini belum dipakai di halaman. |
| `favicon.jpg` | Ikon tab browser (512 × 512): siluet TV putih di atas gradasi biru sesuai warna hero. |

## Menjalankan Secara Lokal

Buka `index.html` langsung di browser, atau jalankan server statis sederhana:

```bash
python3 -m http.server 8000
```

Lalu buka <http://localhost:8000>.

Butuh koneksi internet karena Tailwind CSS dan Font Awesome dimuat dari CDN.

## Kustomisasi

- **Nomor WhatsApp**: ganti nomor `6287789252666` pada seluruh tautan `https://wa.me/...`, serta nomor yang tampil di bagian kontak dan hero.
- **Alamat**: ubah teks di elemen `#alamat-teks` (teks ini juga yang disalin tombol "Salin Alamat").
- **Jam buka**: ubah pada bagian "Jam Buka" di section `#lokasi`.
- **Logo**: ganti berkas `dany_logo_s.jpeg` dengan gambar baru (rasio 16:9 paling sesuai) atau ubah atribut `src` pada tag `<img>` di hero section.

## Teknologi

- HTML5 + JavaScript vanilla
- [Tailwind CSS](https://tailwindcss.com/) (CDN, `cdn.tailwindcss.com`)
- [Font Awesome 6](https://fontawesome.com/) (CDN)
