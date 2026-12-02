# SMA Lentera Nusantara — Website Profil Sekolah

Website profil sekolah modern, responsif, dan interaktif untuk **SMA Lentera Nusantara** (sampel lokasi: Kota Pekalongan, Jawa Tengah). Dibangun menggunakan **React**, **TypeScript**, **Vite**, dan **Tailwind CSS v4**, serta dilengkapi dukungan **Light & Dark Theme** dan integrasi **Google Maps**.

---

## Fitur Utama

- **Navigasi Glassmorphism & Theme Toggle**
  - Header *sticky* bergaya *liquid glass* dengan efek *backdrop blur*, *scroll-spy* otomatis, menu responsif untuk perangkat mobile, serta tombol peralihan **Light Theme** dan **Dark Theme**.
- **Beranda & Profil Institusi**
  - *Hero slideshow* dinamis dengan papan statistik sekolah, bagian **Tentang Kami**, **Sambutan Kepala Sekolah** yang dapat diperluas (*expandable*), **Visi & Misi**, dan **Keunggulan Kurikulum**.
- **Program Akademik & Fasilitas**
  - Tab interaktif program peminatan (**MIPA**, **IPS**, dan **Bahasa & Kebudayaan / IBB**).
  - Galeri **Fasilitas Belajar & Olahraga** dengan filter kategori dan tampilan *lightbox* detail.
- **Ekstrakurikuler, Prestasi & Berita**
  - Daftar klub ekstrakurikuler interaktif, galeri prestasi bertingkat (Internasional, Nasional, Provinsi), serta bagian **Berita & Pengumuman** dengan fitur pencarian kata kunci, filter kategori, dan modal artikel lengkap.
- **Testimoni & Portal PPDB Online**
  - Carousel testimoni alumni, orang tua, dan siswa aktif.
  - Panduan alur PPDB, **Kalkulator Simulasi Biaya Pendidikan** (pilihan reguler/asrama, jalur beasiswa/prestasi, dan layanan tambahan), FAQ akordeon, serta formulir pendaftaran online multi-langkah.
- **Kontak & Peta Lokasi Kampus (Google Maps)**
  - Formulir pesan langsung ke tim Humas dengan validasi input.
  - Peta interaktif lokasi kampus di kawasan **Jl. Pemuda, Kota Pekalongan** menggunakan `@vis.gl/react-google-maps` (`AdvancedMarker` & `InfoWindow`), lengkap dengan tampilan cadangan (*fallback*) apabila kunci API Google Maps belum dikonfigurasi.

---

## Teknologi yang Digunakan

- **Framework:** React 19 + TypeScript
- **Build Tool:** Vite 6
- **Styling:** Tailwind CSS v4 (`@tailwindcss/vite`)
- **Animasi:** Motion (`motion/react`)
- **Ikon:** Lucide React
- **Peta:** `@vis.gl/react-google-maps`

---

## Struktur Direktori

```text
├── src/
│   ├── assets/images/       # Aset gambar lokal
│   ├── components/          # Komponen UI tiap bagian halaman
│   │   ├── About.tsx
│   │   ├── Achievements.tsx
│   │   ├── Admissions.tsx
│   │   ├── Advantages.tsx
│   │   ├── Contact.tsx
│   │   ├── Extracurriculars.tsx
│   │   ├── Facilities.tsx
│   │   ├── Footer.tsx
│   │   ├── Hero.tsx
│   │   ├── Navbar.tsx
│   │   ├── NewsSection.tsx
│   │   ├── Programs.tsx
│   │   ├── Testimonials.tsx
│   │   └── VisionMission.tsx
│   ├── App.tsx              # Layout utama, state tema, dan scroll-spy
│   ├── data.ts              # Data profil sekolah, program, berita, prestasi, PPDB
│   ├── index.css            # Konfigurasi Tailwind CSS v4 & custom theme/dark variant
│   ├── main.tsx             # Entry point React
│   └── types.ts             # Definisi tipe TypeScript
├── .env.example             # Contoh konfigurasi environment variable
├── index.html               # Template HTML utama
├── package.json
└── vite.config.ts
```

---

## Menjalankan Proyek Secara Lokal

### 1. Prasyarat
- **Node.js** versi 18 atau lebih baru
- **npm** (atau package manager yang kompatibel seperti `bun` / `pnpm`)

### 2. Instalasi Dependensi
```bash
npm install
```

### 3. Konfigurasi Environment Variable
Salin file `.env.example` menjadi `.env`:
```bash
cp .env.example .env
```

Lalu sesuaikan nilai di dalam `.env`:
```env
VITE_GOOGLE_MAPS_API_KEY="YOUR_GOOGLE_MAPS_API_KEY"
```
> **Catatan:** Pastikan Maps JavaScript API aktif pada kunci API Google Cloud Anda dan batasi penggunaannya berdasarkan *HTTP referrer* sebelum di-deploy ke produksi. Jika `VITE_GOOGLE_MAPS_API_KEY` belum diisi, komponen peta tetap menampilkan kartu lokasi cadangan beserta tautan langsung ke Google Maps.

### 4. Menjalankan Server Pengembangan
```bash
npm run dev
```
Aplikasi akan berjalan di `http://localhost:3000`.

### 5. Pemeriksaan Tipe & Build Produksi
```bash
# Cek tipe TypeScript
npm run lint

# Build untuk produksi (output di folder dist/)
npm run build
```

---

## Kustomisasi Data

Seluruh informasi profil sekolah (nama, alamat, koordinat peta, kontak, daftar program akademik, fasilitas, ekstrakurikuler, prestasi, berita, testimoni, serta opsi simulasi biaya PPDB) terpusat di file `src/data.ts` sehingga mudah disesuaikan dengan data sekolah Anda.
