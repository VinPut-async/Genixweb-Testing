# GenixWeb — Official Links & Multi-Theme Portal

Portal sederhana untuk mengumpulkan tautan utama GenixWeb, media sosial, dan komunitas dalam satu halaman. Proyek ini dibuat sebagai landing page dengan beberapa pilihan gaya visual yang bisa diganti langsung dari navbar.

> **Status proyek:** Template masih dalam tahap penyesuaian. Isi, tautan, identitas visual, dan detail implementasi dapat diubah sebelum dipublikasikan.

---

## Daftar Isi

- [Tentang Proyek](#tentang-proyek)
- [Fitur Utama](#fitur-utama)
- [Pilihan Tema](#pilihan-tema)
- [Bagian Halaman](#bagian-halaman)
- [Tautan](#tautan)
- [Teknologi](#teknologi)
- [Menjalankan Secara Lokal](#menjalankan-secara-lokal)
- [Konfigurasi dan Kustomisasi](#konfigurasi-dan-kustomisasi)
- [Catatan Pengembangan](#catatan-pengembangan)
- [Lisensi](#lisensi)

## Tentang Proyek

**GenixWeb Hub** adalah halaman pusat tautan yang mengarahkan pengunjung ke website utama, portal komunitas, akun media sosial, serta grup Roblox dan Discord.

Fokus utama template ini adalah:
- Menyajikan beberapa tautan dalam bentuk kartu yang mudah dikenali.
- Menyediakan tiga tampilan visual tanpa perlu membuka halaman berbeda.
- Menjaga layout tetap responsif untuk layar desktop maupun perangkat mobile.
- Menyediakan struktur HTML, CSS, dan JavaScript dalam satu berkas agar mudah diedit.

## Fitur Utama

- **Multi-theme switcher** — pengunjung dapat berpindah antara Material Design 3, Brutalist, dan Motion Graphic.
- **Penyimpanan tema** — pilihan tema disimpan melalui `localStorage`, sehingga pilihan terakhir dapat digunakan kembali saat halaman dibuka.
- **Tombol restart** — menghapus pilihan tema tersimpan dan memuat ulang halaman.
- **Hero section** — memperkenalkan portal serta menyediakan tombol menuju website utama dan daftar tautan.
- **Animated marquee** — menampilkan nama portal dan komunitas dalam ticker berjalan.
- **Link cards** — setiap layanan ditampilkan sebagai kartu dengan label, deskripsi, dan tautan tujuan.
- **Status auto-reload** — menampilkan status pemeriksaan perubahan berkas ketika dijalankan melalui localhost.
- **Responsive layout** — tata letak menyesuaikan ukuran layar, termasuk perubahan susunan hero pada layar yang lebih sempit.

## Pilihan Tema

### 1. Material Design 3

Tampilan dengan sudut membulat, permukaan lembut, bayangan ringan, dan warna bernuansa Material.

| Token | Nilai awal |
|---|---|
| Background | `#FEF7FF` |
| Surface | `#F3EDF7` |
| Card | `#FFFFFF` |
| Primary | `#6750A4` |
| Accent | `#7D5260` |

### 2. Brutalist

Tampilan dengan kontras tinggi, garis tepi tebal, sudut kotak, dan bayangan keras. Tema ini memakai warna cerah agar elemen halaman terlihat tegas.

| Token | Nilai awal |
|---|---|
| Background | `#FFDE59` |
| Surface / Card | `#FFFFFF` |
| Primary | `#FF5757` |
| Secondary | `#7ED957` |
| Accent | `#5CE1E6` |

### 3. Motion Graphic

Tampilan yang lebih ekspresif dengan elemen dekoratif bergerak, efek transisi, dan latar berbentuk orb. Tema ini ditujukan untuk memberi kesan lebih dinamis.

> Nilai warna, radius, bayangan, font, dan kecepatan transisi tiap tema dikelola menggunakan CSS custom properties.

## Bagian Halaman

| Bagian | Fungsi |
|---|---|
| Navbar | Menampilkan identitas GenixWeb, pilihan tema, dan tombol restart |
| Hero | Menjelaskan tujuan portal dan menyediakan tombol navigasi |
| Stat boxes | Menyorot alamat website utama dan portal alternatif |
| Marquee | Menampilkan nama layanan dan komunitas secara berulang |
| Link cards | Menyediakan akses ke enam tujuan eksternal |
| Footer | Menampilkan status pengembangan dan informasi hak cipta |

## Tautan

Daftar tujuan berikut diambil dari tautan yang tertulis di template HTML:

- **GenixWeb Utama** — [https://genixweb.com](https://genixweb.com)
- **GenixWeb Cuy** — [http://genixweb.cuy](http://genixweb.cuy)
- **TikTok Official** — [https://www.tiktok.com/@genixweb](https://www.tiktok.com/@genixweb)
- **Roblox Community** — [https://www.roblox.com/groups/0000000/GenixWeb](https://www.roblox.com/groups/0000000/GenixWeb)
- **Instagram** — [https://www.instagram.com/genixweb](https://www.instagram.com/genixweb)
- **Discord Server** — [https://discord.gg/genixweb](https://discord.gg/genixweb)

> Periksa kembali setiap URL sebelum publikasi. Beberapa alamat pada template mungkin masih berupa placeholder atau perlu diganti dengan tautan final.

## Teknologi

- **HTML5** untuk struktur konten.
- **CSS3** untuk layout, responsive design, tema, animasi, dan efek visual.
- **JavaScript** untuk pergantian tema, penyimpanan preferensi, tombol restart, dan pemeriksaan perubahan file.
- **Google Fonts** untuk keluarga font Outfit, Plus Jakarta Sans, dan Space Mono.
- **Browser Local Storage** untuk menyimpan tema yang dipilih.

Tidak diperlukan framework JavaScript khusus untuk menjalankan versi dasar template ini.

## Menjalankan Secara Lokal

1. Simpan berkas utama sebagai `index.html` atau gunakan nama berkas HTML yang sudah ada.
2. Buka berkas tersebut melalui browser untuk melihat tampilan dasar.
3. Untuk menguji fitur auto-reload, jalankan halaman melalui server lokal seperti `localhost`.
4. Ubah HTML atau CSS, simpan berkas, lalu periksa hasilnya di browser.

**Catatan:** fitur auto-reload hanya ditujukan untuk lingkungan pengembangan lokal. Nonaktifkan fitur tersebut sebelum mengunggah halaman ke hosting publik.

## Konfigurasi dan Kustomisasi

### Mengubah identitas dan konten
- Ubah nama portal dan deskripsi pada bagian hero.
- Sesuaikan alamat website utama dan portal alternatif.
- Perbarui URL, judul, label, dan deskripsi setiap kartu.
- Ganti informasi footer sesuai identitas proyek.

### Mengubah tema
Cari bagian konfigurasi tema pada blok CSS. Nilai seperti `--bg-page`, `--bg-card`, `--primary`, `--accent`, `--radius-lg`, dan `--transition-speed` dapat diubah untuk menyesuaikan tampilan.

### Mengubah perilaku JavaScript
Bagian JavaScript di akhir dokumen mengatur:
- pemetaan nama tema ke label status;
- penerapan tema melalui atribut `data-theme`;
- penyimpanan tema di `localStorage`;
- reset tema melalui tombol restart;
- pemeriksaan perubahan berkas untuk auto-reload lokal.

Jika nama tema diubah, pastikan nilai pada tombol `data-set-theme`, selector CSS, dan pemetaan label JavaScript tetap konsisten.

## Catatan Pengembangan

Template ini belum harus dianggap sebagai versi final. Sebelum rilis, lakukan pemeriksaan berikut:

- [ ] Pastikan semua tautan mengarah ke akun atau halaman yang benar.
- [ ] Ganti konten placeholder dengan informasi final.
- [ ] Periksa tampilan pada layar kecil dan besar.
- [ ] Uji seluruh tombol pergantian tema.
- [ ] Pastikan pilihan tema tetap tersimpan setelah halaman dimuat ulang.
- [ ] Uji tombol restart.
- [ ] Nonaktifkan auto-reload untuk versi produksi.
- [ ] Periksa kontras teks, fokus keyboard, dan aksesibilitas tautan.
- [ ] Tambahkan preview atau screenshot halaman setelah desain final.

## Lisensi

Belum ada ketentuan lisensi yang ditetapkan di dalam template. Tambahkan file atau keterangan lisensi jika proyek akan dibagikan atau digunakan oleh pihak lain.

---

© 2026 GenixWeb — Official Links & Multi-Theme Portal.
