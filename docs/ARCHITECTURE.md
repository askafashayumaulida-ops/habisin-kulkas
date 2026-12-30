# ARCHITECTURE — habisin-kulkas

## 1. Gambaran Umum
Habisin Kulkas dirancang sebagai aplikasi web statis (*client-side*) yang ringan agar cepat diakses tanpa perlu setup server/database yang rumit di tahap awal.

## 2. Rencana Teknologi
- **Frontend:** HTML5, CSS3, Vanilla JavaScript.
- **Penyimpanan Data:** `data/recipes.json` (array objek berisi nama masakan, daftar bahan, dan langkah-langkah).
- **Deployment:** GitHub Pages / Vercel.

## 3. Alur Kerja Sistem (Data Flow)
1. Pengguna memasukkan/memilih bahan sisa di halaman utama.
2. JavaScript membaca daftar resep dari `recipes.json`.
3. Sistem mencocokkan bahan input dengan bahan yang ada di setiap resep.
4. Hasil resep yang cocok ditampilkan ke layar dalam bentuk kartu (*card*).
5. Pengguna mengklik salah satu kartu untuk melihat detail resep.

## 4. Rencana Struktur Folder Aplikasi
```text
habisin-kulkas/
├── AGENTS.md
├── index.html
├── style.css
├── script.js
├── data/
│   └── recipes.json
└── docs/
    ├── PRD.md
    ├── ARCHITECTURE.md
    ├── PLAN.md
    └── PROGRESS.md
