# GenixWeb — Official Links & Multi-Theme Portal

Portal buatan gw yang sederhana tapi punya 3 tema masing-masing favorit gw tuh ada M3 (Material Design 3) purple lavender, brutalist kontras, dan motion (nah ni buatan gw sendiri banyak error + di liat liat kayak AI Slop 😭🥀)

> **Status proyek:** Template masih dalam tahap penyesuaian. Isi, tautan, identitas visual, dan detail implementasi dapat diubah sebelum dipublikasikan.

---

## Daftar Isi

- [Tentang Project Genix](#tentang-project)
- [Feature Genix](#fitur-genix)
- [Costume Tema](#pilihan-theme)
- [Bagian Halaman](#bagian-halaman)
- [Tautan](#tautan)
- [Teknologi](#teknologi)
- [Menjalankan Secara Lokal](#menjalankan-secara-lokal)
- [Konfigurasi dan Kustomisasi](#konfigurasi-dan-kustomisasi)
- [Catatan Pengembangan](#catatan-pengembangan)
- [Lisensi](#lisensi)

## Tentang Project

**GenixWeb Hub** adalah halaman pusat tautan yang mengarahkan pengunjung ke website utama, portal komunitas, akun media sosial, serta grup Roblox dan Discord.

Fokus utama template ini adalah:
- Menyajikan beberapa tautan dalam bentuk kartu yang mudah dikenali.
- Menyediakan tiga tampilan visual tanpa perlu membuka halaman berbeda.
- Menjaga layout tetap responsif untuk layar desktop maupun perangkat mobile.
- Menyediakan struktur HTML, CSS, dan JavaScript dalam satu berkas agar mudah diedit.

## Fitur genix

- **Multi-theme switcher** — pengunjung dapat berpindah antara Material Design 3, Brutalist, dan Motion Graphic.
- **Penyimpanan tema** — pilihan tema disimpan melalui `localStorage`, sehingga pilihan terakhir dapat digunakan kembali saat halaman dibuka.
- **Tombol restart** — menghapus pilihan tema tersimpan dan memuat ulang halaman.
- **Hero section** — memperkenalkan portal serta menyediakan tombol menuju website utama dan daftar tautan.
- **Animated marquee** — menampilkan nama portal dan komunitas dalam ticker berjalan.
- **Link cards** — setiap layanan ditampilkan sebagai kartu dengan label, deskripsi, dan tautan tujuan.
- **Status auto-reload** — menampilkan status pemeriksaan perubahan berkas ketika dijalankan melalui localhost.
- **Responsive layout** — tata letak menyesuaikan ukuran layar, termasuk perubahan susunan hero pada layar yang lebih sempit.

## Pilihan Theme

### 1. Material Design 3

Tampilan dengan sudut membulat, permukaan lembut, bayangan ringan, dan warna bernuansa Material kayak android pada umumnya gw suka ini.

| Token | Nilai awal |
|---|---|
| Background | `#FEF7FF` |
| Surface | `#F3EDF7` |
| Card | `#FFFFFF` |
| Primary | `#6750A4` |
| Accent | `#7D5260` |

### 2. Brutalist

Tampilan dengan kontras tinggi, garis tepi tebal, sudut kotak, dan bayangan keras. Tema ini memakai warna cerah agar elemen halaman terlihat tegas dan bikin gacor brutal.

| Token | Nilai awal |
|---|---|
| Background | `#FFDE59` |
| Surface / Card | `#FFFFFF` |
| Primary | `#FF5757` |
| Secondary | `#7ED957` |
| Accent | `#5CE1E6` |

### 3. Motion Graphic

Tampilan yang lebih ekspresif dengan elemen dekoratif bergerak, efek transisi, dan latar berbentuk orb. Tema ini ditujukan untuk memberi kesan lebih dinamis. dan ciri ciri AI Slop 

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

> Periksa kembali setiap URL sebelum publikasi. Beberapa alamat pada template mungkin masih berupa placeholder atau perlu diganti dengan tautan final.

## Teknologi

- **Single Html** So gw habis belajar bikin Single Html jadi di dalam html sudah terdapat CSS dan JS, `index.html` bakalan jadi panjang dan besar size nya
- Gak perlu Framework JS khusus ya.. (enak tuh jir)


## Menjalankan Secara Lokal

1. Simpan berkas utama sebagai `index.html` atau gunakan nama berkas HTML yang sudah ada.
2. Buka berkas tersebut melalui browser untuk melihat tampilan dasar.
3. Untuk menguji fitur auto-reload, jalankan halaman melalui server lokal seperti `localhost`.
4. Ubah HTML atau CSS, simpan berkas, lalu periksa hasilnya di browser.

**Catatan:** fitur auto-reload hanya ditujukan untuk lingkungan pengembangan lokal. Nonaktifkan fitur tersebut sebelum mengunggah halaman ke hosting publik.

## Konfigurasi dan Kustomisasi (wajib ni kalau gw T_T)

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

## Lisence
gw pake **Apache 2.0 Lisence** karna.. emang gitu

>[!tip]
>ini template buatan gw dan Google studio /w Gemini jadi belum gw atur sepenuhnya
dan lu tau gak? kalau ni gw pake GPT loh (gak nanya ya udah siapa ngurus 😂)

---

© 2026 GenixWeb — Official Links & Multi-Theme Portal.
