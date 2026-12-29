# Muhammad Sa'id Milady — Fotografi, Video Editing & Front-End Development

Portofolio pribadi saya berisi foto, video, dokumentasi kegiatan sekolah, dan proyek pengembangan web. Di balik setiap karya, saya bercerita tentang pilihan yang saya buat saat memotret, menyunting video, atau merancang tampilan.

- **Nama** — Muhammad Sa'id Milady
- **NIM** — 263040097
- **Kelas** — B
- **Live Website** — [Kunjungi portofolio](https://saidmiladyy.github.io/itw2025-project1-263040097/)
- **GitHub Repository** — [saidmiladyy/itw2025-project1-263040097](https://github.com/saidmiladyy/itw2025-project1-263040097)

## Deskripsi

Saya membuat situs satu halaman ini untuk Project 1 mata kuliah Internet dan Teknologi Web di Program Studi Teknik Informatika, Universitas Pasundan.

Sejak SMP, saya tertarik pada fotografi, penyuntingan video, dan pemrograman. Saat mendokumentasikan acara sekolah, misalnya, saya bisa memperlihatkan besarnya kerumunan lewat foto dari atas atau menonjolkan gerakan tangan para siswa lewat bingkai yang lebih rapat. Kedua sudut pandang itu bisa dilihat dalam karya _Satu Lingkaran_ dan _Serentak_.

Saat membangun portofolio ini, saya belajar menata karya dalam galeri yang bisa disaring berdasarkan kategori. Situs ini juga menjadi proyek front-end yang saya tampilkan di galeri.

## Section Website

- **Home / Hero** — Perkenalan singkat sebagai mahasiswa Teknik Informatika Universitas Pasundan angkatan 2026, foto profil, dan tautan menuju pengalaman.
- **About** — Latar belakang saya sebagai lulusan SMAN 5 Karawang, minat di bidang visual dan pemrograman, serta cita-cita menjadi pengembang gim.
- **Experience** — Pengalaman memotret, menyunting video, dan menjadi bagian dari tim dokumentasi sekolah.
- **Projects** — Galeri sembilan karya yang terdiri dari tiga proyek fotografi, tiga video, dua foto dokumentasi, dan satu proyek front-end.
- **Contact** — Informasi kontak, ketersediaan untuk kolaborasi dan pekerjaan lepas, serta formulir pesan.

## Teknologi

- HTML5 untuk menyusun struktur halaman, formulir, dan pemutar video.
- CSS3 untuk mengatur tata letak, animasi, filter galeri, dan tampilan detail proyek.
- Google Fonts untuk memuat jenis huruf Poppins.

Situs ini menggunakan HTML dan CSS tanpa JavaScript maupun kerangka kerja CSS.

## Desain

- **Palet warna** — Latar utama `#161616`, panel `#2B2B2B`, teks putih `#FFFFFF`, serta aksen merah tua `#7D0000` dan merah terang `#C90606`.
- **Alasan pemilihan warna** — Latar gelap memberi ruang bagi warna foto dan video. Aksen merah menandai nama, tombol, dan kategori yang sedang dipilih.
- **Font** — Poppins dengan bobot tebal untuk judul dan bobot lebih ringan untuk deskripsi karya.
- **Layout** — Flexbox mengatur navigasi dan bagian pembuka. CSS Grid menyusun kartu pengalaman dan galeri proyek sesuai lebar layar.

## Fitur

- Navigasi tetap terlihat saat halaman digulir. Setiap tautan mengarah ke bagian yang dipilih dengan efek gulir halus.
- Tombol **Read More** membuka cerita tambahan pada kartu pengalaman melalui elemen `<details>` dan `<summary>`.
- Filter **Semua**, **Fotografi**, **Video Editing**, **Dokumentasi**, dan **Front-End** menggunakan tombol radio dan selektor CSS `:checked`.
- **Lihat Detail** membuka foto atau video beserta deskripsi, peran, dan alat yang digunakan melalui selektor CSS `:target`.
- Video _Ruang untuk Berbeda_ dapat diputar di halaman. Video _Di Balik MPLS 2024_ dan _Semangat Classmeet 2024_ dapat ditonton melalui tautan Instagram Reels.
- Tata letak menyesuaikan ukuran layar melalui media query pada lebar 1024, 768, dan 520 piksel.

> **Catatan** — Formulir mewajibkan ketiga kolom diisi dan memeriksa format alamat email. Formulir belum terhubung ke layanan pengiriman pesan. Untuk menghubungi saya, gunakan tautan email di bagian [Kontak](#kontak).

## Struktur File

```text
itw2026-project1-263040097/
├── index.html
├── style.css
├── assets/
│   ├── icon/                   # Ikon dan gambar contoh berformat SVG
│   ├── img/
│   │   ├── porto1.jpg          # Foto profil
│   │   ├── portofolio-milady.jpg
│   │   ├── T01_Muhammad Sa'id Milady_genre fotografi_Macro_01.webp
│   │   ├── T01_Muhammad Sa'id Milady_genre fotografi_Potrait_01.webp
│   │   ├── T01_Muhammad Sa'id Milady_genre fotografi_Street_01.webp
│   │   ├── _DSC0107.webp
│   │   ├── _DSC0143.webp
│   │   ├── vid1.png
│   │   ├── vid2.png
│   │   └── vid3.png
│   └── video/
│       └── vid1.mp4
└── README.md
```

## Menjalankan Secara Lokal

Jika folder proyek sudah tersedia, langsung buka `index.html` di peramban. Untuk mengambil salinan dari GitHub, ikuti langkah berikut.

1. Salin repositori GitHub yang bernama `itw2025-project1-263040097` ke folder `itw2026-project1-263040097`.

   ```bash
   git clone https://github.com/saidmiladyy/itw2025-project1-263040097.git itw2026-project1-263040097
   ```

2. Masuk ke folder proyek.

   ```bash
   cd itw2026-project1-263040097
   ```

3. Buka `index.html` di peramban. Tidak ada dependensi yang perlu dipasang. Koneksi internet diperlukan untuk memuat Google Fonts dan membuka Instagram Reels.

## Kredit Aset

- **Tipografi** — [Poppins dari Google Fonts](https://fonts.google.com/specimen/Poppins).
- **Ikon media sosial** — [Bootstrap Icons](https://icons.getbootstrap.com/) dalam format SVG.
- **Foto** — Foto profil, karya fotografi, dan dokumentasi kegiatan sekolah dari koleksi pribadi.
- **Video** — _Ruang untuk Berbeda_, [Di Balik MPLS 2024](https://www.instagram.com/reel/C9P8x4ZNfyk/), dan [Semangat Classmeet 2024](https://www.instagram.com/reel/C8o3uOxJPr3/).
- **Pratinjau front-end** — Tangkapan layar halaman utama portofolio, tersimpan di `assets/img/portofolio-milady.jpg`.

## AI Log

| Tanggal    | Tool    | Untuk apa                                                                   | Yang saya ambil                                                            |
| ---------- | ------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| 2026-11-29 | Gemini  | Mencari referensi untuk web                                                 | Mengambil referensi warna dan font                                         |
| 2026-11-30 | ChatGPT | Berdiskusi tentang navbar                                                   | Mengambil refrensi navbar yg di berikan                                    |
| 2026-12-9  | ChatGPT | Berdiskusi tentang format teks yang akan di gunakan pada section experience | Ringkasan dan teks Read More untuk tiga kartu pengalaman.                  |
| 2026-12-15 | ChatGPT | Meninjau foto, video lokal, dan gambar sampul video                         | Judul, deskripsi, dan teks alternatif pada galeri proyek.                  |
| 2026-12-16 | ChatGPT | berdiskusi mengenai element yg tidak di mengerti                            | Mempelajarinya dan memahaminya                                             |
| 2026-12-29 | ChatGPT | Menyusun README mengikuti format contoh                                     | Dokumentasi fitur, struktur file, cara menjalankan situs, dan kredit aset. |

## Bonus yang Diklaim

Belum ada bonus teknis yang saya klaim. Filter galeri dan tampilan detail proyek dapat ditinjau di bagian `#projects` pada `index.html` serta aturan `:checked` dan `.modal-project:target` pada `style.css`.

## Kontak

- **Email** — [saidmilady@gmail.com](mailto:saidmilady@gmail.com)
- **GitHub** — [@saidmiladyy](https://github.com/saidmiladyy)

---

© 2026 Muhammad Sa'id Milady. All rights reserved.
