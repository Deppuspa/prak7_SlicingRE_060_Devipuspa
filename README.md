# 🌟 Ruang Ekspresi — Official Website

Website ini dibangun sebagai platform informasi untuk program **Ruang Ekspresi**, sebuah wadah kreatif dan kompetitif bagi mahasiswa yang ingin mengembangkan potensi melalui **ideation, creation, collaboration**, dan **guidance**.  
Website ini menyajikan informasi terkait program, jadwal sesi, showcase project, serta kontak institusi.

---

## 🚀 Tech Stack

Website ini dibangun menggunakan:

- **React.js** — Library utama untuk UI
- **TailwindCSS** — Styling cepat dan responsif
- **JavaScript (ES6+)**
- **Vite / Create React App** (opsional, sesuai setup proyek)
- **GitHub Pages / Vercel** (opsional untuk deployment)

---

## 📌 Fitur Utama

### ⭐ 1. Landing Page Modern  
Memuat hero section dan overview program dengan desain bersih, responsif, dan profesional.

### ⭐ 2. Program Highlight  
Informasi lengkap mengenai:
- Career Talks  
- Extra Classes  
- Project Work  
- Mentoring  

Dengan desain card dan icon yang menarik.

### ⭐ 3. Jadwal Sesi  
Tampilan dua sesi per sabtu:
- **Sesi Pagi (09.00 – 12.00 WIB)**  
- **Sesi Sore (16.00 – 19.00 WIB)**  

Dengan card gradient dan border kiri biru sesuai desain.

### ⭐ 4. Showcase Student Projects (Slider)  
Komponen slider dinamis berisi project hasil karya mahasiswa, termasuk:
- Gambar project  
- Deskripsi  
- Kategori  
- Anggota tim  
- Link Live Demo  

Navigasi kiri–kanan menggunakan custom arrows.

### ⭐ 5. Footer Profesional  
Berisi:
- Logo Ruang Ekspresi  
- Deskripsi singkat organisasi  
- Quick Links  
- Program List  
- Contact Info  
- Copyright  

Semua elemen tertata rapi di tengah dan responsif.

---

## 📁 Struktur Folder
project-root/
├── public/ (opsional: index.html jika pakai Vite/CRA)
├── src/
│   ├── assets/
│   │   └── Testimoniimg.png
│   ├── components/
│   │   ├── CardGallery.jsx
│   │   ├── FooterSection.jsx
│   │   ├── HeroSection.jsx
│   │   ├── JadwalSection.jsx
│   │   ├── Navbar.jsx
│   │   ├── PillarsSection.jsx
│   │   └── TestimoniSection.jsx
│   ├── data/
│   │   ├── ShowcaseProjects.js
│   │   └── Testimoni.js
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
├── README.md
└── vite.config.js
