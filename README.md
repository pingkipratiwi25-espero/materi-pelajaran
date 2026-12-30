# Portal Materi Pelajaran — Pendidikan Pancasila (SMP Negeri 2 Tumpang)

Website pembelajaran statis untuk **GitHub Pages** pada akun `https://github.com/pingkipratiwi25-espero`.

## Struktur Folder
```text
materi-pelajaran/
├── index.html                  # Halaman utama (pilih Kelas 7 / Kelas 8)
├── assets/
│   ├── style.css               # CSS bersama untuk seluruh halaman
│   └── images/                 # Seluruh diagram & ilustrasi materi
├── kelas-7/
│   ├── index.html              # Beranda Materi Kelas 7 (Bab 4 & Bab 5)
│   ├── bab-4-materi-1-*.html   # 8 halaman materi Bab 4
│   └── bab-5-materi-1-*.html   # 4 halaman materi Bab 5
└── kelas-8/
    └── index.html              # Beranda Materi Kelas 8 (siap diisi)
```

## Cara Upload ke GitHub Pages
1. Buka repository `materi-pelajaran` di `https://github.com/pingkipratiwi25-espero`.
2. Klik **Add file → Upload files**, lalu tarik seluruh isi folder `materi-pelajaran/` (`index.html`, `assets/`, `kelas-7/`, `kelas-8/`, `README.md`).
3. Klik **Commit changes**.
4. Masuk ke menu **Settings → Pages**.
5. Pada bagian **Build and deployment**, pilih Source: **Deploy from a branch**, Branch: **main**, Folder: **`/ (root)`**, lalu klik **Save**.
6. Tunggu ±1–2 menit, lalu buka:
   `https://pingkipratiwi25-espero.github.io/materi-pelajaran/`
