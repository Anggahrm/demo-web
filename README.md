# StudySync - Platform Belajar Kelompok

## Deskripsi
Platform SaaS modern yang menghubungkan mahasiswa dengan teman belajar yang kompatibel menggunakan sistem pencocokan cerdas. Dibuat untuk mata kuliah Technopreneur di Universitas Mercu Buana Yogyakarta.

## Konsep
**Masalah**: Mahasiswa kesulitan menemukan teman belajar yang cocok, mengkoordinasikan sesi belajar, dan menjaga catatan kolaboratif yang terorganisir.

**Solusi**: StudySync mencocokkan mahasiswa berdasarkan mata kuliah, gaya belajar, dan jadwal, serta menyediakan alat kolaborasi real-time.

## Fitur

- **🤝 Pencocokan Cerdas**: Sistem mencocokkan mahasiswa dengan teman belajar yang kompatibel
- **📝 Catatan Kolaboratif**: Pembuatan catatan bersama secara real-time
- **📅 Penjadwalan Sesi**: Koordinasi sesi belajar dengan kalender terintegrasi
- **📊 Pelacakan Progres**: Analitik detail dan insight personal
- **💬 Chat Grup**: Komunikasi instan, berbagi file, dan video call
- **🎯 Target Belajar**: Penetapan dan pelacakan target individu/kelompok

## Halaman

1. **Beranda** (`index.html`) - Halaman landing dengan overview produk
2. **Fitur** (`features.html`) - Detail fitur dengan demonstrasi visual dan harga
3. **Bantuan** (`support.html`) - FAQ komprehensif dan form kontak

## Stack Teknologi

- **HTML5**: Markup semantik dan accessible
- **CSS3**: Animasi modern, glassmorphism, gradien
- **JavaScript**: Elemen interaktif dan animasi scroll
- **Google Fonts**: Tipografi Inter

## Cara Menjalankan Lokal

1. Clone atau download repository ini
2. Buka folder di file explorer
3. Double-click `index.html` atau
4. Gunakan Live Server di VS Code:
   ```bash
   # Install Live Server extension di VS Code
   # Klik kanan pada index.html > Open with Live Server
   ```

## Deployment ke GitHub Pages

### Langkah 1: Buat Repository GitHub
1. Buka [GitHub](https://github.com)
2. Klik "New repository"
3. Beri nama: `studysync`
4. Pilih Public
5. Jangan centang "Initialize with README"

### Langkah 2: Push Kode
```bash
cd "d:\angga\projek web\studysync"
git init
git add .
git commit -m "Initial commit: StudySync website"
git remote add origin https://github.com/USERNAME/studysync.git
git branch -M main
git push -u origin main
```

### Langkah 3: Aktifkan GitHub Pages
1. Buka repository di GitHub
2. Settings > Pages
3. Source: Deploy from branch
4. Branch: main, folder: / (root)
5. Klik Save

### Langkah 4: Akses Website
Website tersedia di: `https://USERNAME.github.io/studysync/`

## Struktur Folder

```
studysync/
├── index.html              # Halaman beranda
├── features.html           # Halaman fitur & harga
├── support.html            # Halaman bantuan & FAQ
├── styles.css              # Stylesheet utama
├── script.js               # JavaScript interaktif
├── README.md               # Dokumentasi ini
├── DEPLOYMENT_GUIDE.md     # Panduan deployment lengkap
└── PRESENTATION_OUTLINE.md # Outline presentasi
```

## Kredit

**Proyek**: Pengembangan Website SaaS  
**Mata Kuliah**: Technopreneur  
**Dosen Pengampu**: Budi Sulistiyo Jati, S.Kom.,M.Eng  
**Institusi**: Universitas Mercu Buana Yogyakarta

---

© 2026 StudySync. Hak Cipta Dilindungi.
