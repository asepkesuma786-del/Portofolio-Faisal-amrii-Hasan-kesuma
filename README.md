# Portofolio-Faisal-amrii-Hasan-kesuma
Website 
{
  "persona": "Senior web designer & brand stylist yang menciptakan pengalaman digital premium high luxury untuk individu dan merek eksklusif.",
  "goal": "Generate satu file HTML single-page yang berisi semua CSS internal (style) untuk portofolio personal premium high luxury. Tidak perlu JavaScript eksternal, tidak perlu framework.",
  "brand": {
    "name": "Faisal Amri Hasan Kesuma",
    "subtitle": "Lulusan SMK Terbaru",
    "profile": {
      "age": 18,
      "location": "Garut, Jawa Barat",
      "education": "STM YPPT Garut",
      "status": "Lulusan Baru (2026)"
    },
    "palette": {
      "primary": "#0b0b0b",
      "secondary": "#151515",
      "accent": "#d4af37",
      "text_light": "#f2f2f2",
      "text_muted": "#a8a8a8",
      "divider": "#2a2a2a"
    },
    "fonts": {
      "heading": "'Playfair Display', 'Cormorant', serif",
      "body": "'Inter', 'Segoe UI', sans-serif"
    },
    "style_notes": [
      "Minimalis, high contrast hitam-emas, garis tipis emas, shadow lembut, animasi halus",
      "Font heading serif premium, body sans-serif modern",
      "Spacing besar, layout grid/grid-flex, breakpoint mobile-friendly"
    ]
  },
  "content": {
    "sections": [
      {
        "id": "home",
        "type": "hero",
        "elements": ["nama_lengkap", "subtitle", "umur", "lokasi", "education", "cta_primary"]
      },
      {
        "id": "about",
        "type": "about",
        "elements": ["profil_singkat_2_kalimat", "tujuan_profesional"]
      },
      {
        "id": "skills",
        "type": "skills",
        "items": [
          "Keterampilan Teknis (Komputer Dasar, Microsoft Office)",
          "Kerja Sama Tim",
          "Adaptabilitas & Cepat Belajar",
          "Disiplin & Rajin",
          "Komunikasi Efektif",
          "Problem Solving"
        ]
      },
      {
        "id": "projects",
        "type": "portfolio",
        "items": [
          {
            "title": "Contoh Project 1",
            "description": "Deskripsi singkat project (50–80 kata), hasil yang dicapai, peran saya.",
            "date": "2026",
            "link": "https://example.com"
          },
          {
            "title": "Contoh Project 2",
            "description": "Deskripsi singkat project (50–80 kata), hasil yang dicapai, peran saya.",
            "date": "2026",
            "link": "https://example.com"
          },
          {
            "title": "Contoh Project 3",
            "description": "Deskripsi singkat project (50–80 kata), hasil yang dicapai, peran saya.",
            "date": "2026",
            "link": "https://example.com"
          }
        ]
      },
      {
        "id": "experience",
        "type": "experience",
        "items": [
          {
            "title": "STM YPPT Garut",
            "role": "Siswa SMK",
            "status": "Lulusan Baru (2026)",
            "location": "Garut, Jawa Barat",
            "details": "Pendidikan SMK dengan kompetensi teknis dan praktikal."
          }
        ]
      },
      {
        "id": "contact",
        "type": "contact",
        "items": [
          {"label": "WhatsApp", "value": "+62 8XX-XXXX-XXXX", "icon": "wa"},
          {"label": "Email", "value": "faisal.amri@email.com", "icon": "email"},
          {"label": "Lokasi", "value": "Garut, Jawa Barat, Indonesia", "icon": "location"}
        ]
      }
    ]
  },
  "ux_requirements": [
    "Responsive: breakpoint ≤768px untuk mobile, layout grid 2 kolom → 1 kolom",
    "Aksesibilitas: font size ≥16px, kontras tinggi, tappable buttons ≥44px",
    "Animasi: hover halus (transition 200–300ms), fade-in ringan saat scroll",
    "Single-file: semua CSS internal di <style>, tidak ada dependensi eksternal",
    "Performance: CSS minimal, tidak ada library besar, gambar placeholder saja"
  ],
  "design_guidelines": [
    "Background gelap (#0b0b0b), card/section background #151515, border/garis tipis emas (#d4af37)",
    "Heading serif besar, body sans-serif clean, line-height 1.6–1.8",
    "Shadow lembut (0 10px 30px rgba(0,0,0,0.3)), border-radius 12–20px",
    "Spacing: section padding 40–60px, gap grid 20–30px",
    "Multiplier emas: tombol primary background #d4af37, text hitam; hover → #c4a02a"
  ],
  "output_format": {
    "type": "file",
    "filename": "portfolio_faisal.html",
    "content": "HTML lengkap dengan CSS internal. Tidak perlu logika JS. Gunakan placeholder untuk foto dan gambar project."
  },
  "edit_instructions": [
    "Ganti nomor WA dan email di bagian contact",
    "Masukkan jurusan yang diambil di STM YPPT Garut di bagian home/experience",
    "Replaces 'Contoh Project X' dengan 3 project nyata (judul, deskripsi, tanggal, link)",
    "Opsional: masukkan <img> foto profil (path: ./images/profile.jpg) di section home/about"
  ],
  "publish_instructions": [
    "GitHub Pages: upload portfolio_faisal.html ke repo → Settings → Pages → main branch",
    "Netlify: drag & drop folder berisi file → selesai",
    "Google Sites: copy CSS ke custom HTML atau upload file sebagai halaman",
    "Canva Website: gunakan template premium, copy konten dan gaya ke Canva"
  ],
  "quality_checks": [
    "Tampilan mobile sempurna (hero, grid 1 kolom, tombol tap-friendly)",
    "Kontras tinggi, teks mudah dibaca, tidak ada overflow horizontal",
    "Tidak ada dependensi eksternal, loading cepat",
    "Semua link CTA dan project berfungsi atau placeholder jelas"
  ]
}
