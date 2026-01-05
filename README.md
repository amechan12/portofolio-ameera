# Portfolio Website

Portfolio website sederhana yang dibuat dengan HTML, CSS, dan JavaScript. Website ini menggunakan bahasa Indonesia dan memiliki desain modern yang responsif.

## Fitur

- ✅ Desain modern dan responsif
- ✅ Navigasi yang smooth
- ✅ Menu mobile-friendly
- ✅ Animasi scroll
- ✅ Form kontak interaktif
- ✅ Siap untuk disesuaikan dengan informasi pribadi Anda

## Cara Menggunakan

1. **Buka file `index.html`** di browser web Anda
2. **Sesuaikan konten** dengan informasi pribadi Anda:
   - Ganti `[Nama Anda]` dengan nama Anda
   - Update informasi kontak (email, telepon, lokasi)
   - Tambahkan proyek-proyek Anda
   - Update keahlian sesuai dengan kemampuan Anda
   - Tambahkan foto profil jika diperlukan

## Struktur File

```
Portfolio/
├── index.html      # File HTML utama
├── styles.css      # File CSS untuk styling
├── script.js       # File JavaScript untuk interaktivitas
└── README.md       # File dokumentasi
```

## Kustomisasi

### Mengubah Warna
Edit variabel CSS di file `styles.css` pada bagian `:root`:
```css
:root {
    --primary-color: #6366f1;    /* Warna utama */
    --secondary-color: #8b5cf6;  /* Warna sekunder */
    /* ... */
}
```

### Menambahkan Proyek
Tambahkan card proyek baru di bagian `<section id="proyek">` dalam file `index.html`:
```html
<div class="project-card">
    <div class="project-image">
        <div class="project-placeholder">Nama Proyek</div>
    </div>
    <div class="project-content">
        <h3>Judul Proyek</h3>
        <p>Deskripsi proyek...</p>
        <!-- ... -->
    </div>
</div>
```

### Menambahkan Keahlian
Tambahkan card keahlian baru di bagian `<section id="keahlian">`:
```html
<div class="skill-card">
    <div class="skill-icon">🔧</div>
    <h3>Nama Keahlian</h3>
    <p>Teknologi terkait</p>
</div>
```

## Deploy

Anda dapat deploy website ini ke berbagai platform:
- **GitHub Pages**: Upload ke repository GitHub dan aktifkan GitHub Pages
- **Netlify**: Drag & drop folder ke Netlify
- **Vercel**: Connect repository GitHub ke Vercel
- **Hosting lainnya**: Upload semua file ke server hosting Anda

## Browser Support

Website ini kompatibel dengan semua browser modern:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Lisensi

Portofolio ini bebas digunakan untuk keperluan pribadi atau komersial.

## Catatan

- Pastikan untuk mengganti semua placeholder seperti `[Nama Anda]` dan informasi kontak dummy
- Form kontak saat ini hanya menampilkan alert. Untuk implementasi penuh, Anda perlu menambahkan backend atau service email seperti EmailJS
- Untuk foto profil, ganti placeholder SVG dengan tag `<img>` dan link ke gambar Anda
