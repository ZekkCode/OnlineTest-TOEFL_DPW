<div align="center">

# TOEL.id Online TOEFL Test

**Academic Team Project · UI/UX · Frontend Web Development**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-2563EB?style=flat-square&logo=googlechrome&logoColor=white)](https://online-test-toefl-dpw.vercel.app)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Responsive](https://img.shields.io/badge/Responsive-Web_Design-0EA5E9?style=flat-square)
![PWA](https://img.shields.io/badge/PWA-Ready-5A0FC8?style=flat-square&logo=pwa&logoColor=white)

</div>

## Tentang Project

**TOEL.id** adalah aplikasi web untuk latihan dan simulasi TOEFL secara online. Pengguna dapat mengerjakan tes Listening, Structure, Reading, maupun Full Test, kemudian melihat hasil penilaian dan perkembangan skor melalui dashboard.

Project ini dikembangkan sebagai project akhir Mata Kuliah **Dasar Pemrograman Web** melalui kerja sama tim mahasiswa Teknik Informatika Universitas Trunojoyo Madura.

> TOEL.id is a responsive TOEFL practice platform featuring automatic scoring, test history, leaderboard, and digital certificates.

## Permasalahan yang Diangkat

Latihan TOEFL sering tersebar pada media yang berbeda dan tidak selalu memberikan pengalaman pengerjaan yang terstruktur. TOEL.id dirancang untuk menyatukan proses latihan, pengerjaan tes, penilaian, dan pemantauan hasil dalam satu aplikasi web.

## Peran Saya

**Zakaria Mujur Prasetyo · UI/UX Designer & Frontend Developer**

- Menyusun alur pengguna dan struktur halaman aplikasi.
- Merancang antarmuka untuk dashboard, pengerjaan tes, hasil, dan sertifikat.
- Mengembangkan frontend responsif menggunakan HTML, CSS, dan JavaScript.
- Mengimplementasikan interaksi serta logika pada sisi pengguna.
- Membantu integrasi fitur, pengujian, SEO, dan kesiapan PWA.
- Berkolaborasi dengan anggota tim dalam pengembangan dan evaluasi project.

## Fitur Utama

- Simulasi Listening, Structure, Reading, dan Full Test.
- Penilaian otomatis setelah tes selesai.
- Riwayat hasil serta skor terakhir pengguna.
- Dashboard interaktif untuk memantau progres.
- Leaderboard untuk membandingkan hasil latihan.
- Sertifikat digital setelah menyelesaikan tes.
- Tampilan responsif pada desktop dan perangkat seluler.
- Sitemap dan `robots.txt` untuk kebutuhan SEO.
- Web App Manifest untuk pengalaman PWA.

## Teknologi

| Kategori | Teknologi |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Programming Approach | Vanilla JavaScript |
| Data | JSON |
| Package Management | npm |
| SEO | Sitemap, robots.txt |
| Progressive Web App | Web App Manifest |
| Deployment | Web Hosting |

## Struktur Project

```text
src/
├── pages/       # Halaman dashboard, tes, hasil, dan fitur lainnya
├── css/         # Styling global dan halaman
├── js/          # Interaksi serta logika aplikasi
└── data/        # Data soal dalam format JSON
```

## Menjalankan Project

### 1. Clone repository

```bash
git clone https://github.com/ZekkCode/OnlineTest-TOEFL_DPW.git
cd OnlineTest-TOEFL_DPW
```

### 2. Instal dependensi

```bash
npm install
```

### 3. Jalankan development server

```bash
npm run dev
```

Apabila script utama project memakai perintah start:

```bash
npm start
```

Akses aplikasi lokal melalui alamat yang ditampilkan pada terminal. Pada konfigurasi tertentu, aplikasi dapat berjalan melalui:

```text
http://localhost:5500
```

## SEO Setup

```text
/sitemap.xml
/robots.txt
```

Untuk memperbarui sitemap:

```bash
npm run generate-sitemap
```

Dokumentasi tambahan tersedia di `SEO-SETUP.md`.

## Live Website

**https://online-test-toefl-dpw.vercel.app**

## Konteks Akademik

- **Mata Kuliah:** Dasar Pemrograman Web
- **Jenis Project:** Academic Team Project
- **Program Studi:** Teknik Informatika
- **Universitas:** Universitas Trunojoyo Madura

## License

MIT License.
