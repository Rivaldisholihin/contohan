# Briefing & Naskah Video Demo — KOMIKVERSE (`Video_Demo.mp4`)

**Mata Kuliah:** Pemrograman Berbasis Kerangka Kerja (PBKK)  
**Dosen Pengampu:** Fajar Baskoro, S.Kom., M.T.  
**Judul Proyek:** KOMIKVERSE — Sistem Informasi Perpustakaan Komik Berbasis CodeIgniter 4  
**Pembagian Presenter:**
1. **Muhammad Rivaldi Sholihin** — `5025241188` → **Katalog Publik, Alur Anggota, & Alur Petugas**
2. **Rafael Mulia Wiratama Simarmata** — `5025241196` → **Panel Admin (Dashboard, CRUD Komik/Genre/Anggota, & Monitoring Peminjaman)**

**Target Output:** `05_VIDEO_DEMO/Video_Demo.mp4` | **Durasi Ideal:** ~7 menit 30 detik (rentang aman 5–10 menit) | **Resolusi:** 1080p (1920×1080)

---

## 1. Checklist Persiapan Sebelum Rekam (5 Menit Sebelum Take)

- [ ] **MySQL aktif** (XAMPP/Laragon menyala) dan database `komikverse_db` sudah terisi 39 komik + 10 genre.
- [ ] **Server CI4 menyala:** jalankan `php spark serve` di folder `01_SOURCE_CODE/aplikasi-web/` → pastikan `http://localhost:8080` terbuka normal.
- [ ] **Browser rapi:** gunakan Chrome zoom **100%**, sembunyikan bookmarks bar (`Ctrl + Shift + B`), dan tutup tab lain.
- [ ] **Siapkan 1 gambar cover** (dari folder `image/`) jika Rafael ingin mendemokan upload cover di form *Tambah Komik*.
- [ ] **Pastikan belum ada pengajuan menggantung** untuk komik yang akan dipakai demo (misal *The Omega Book*) agar tidak terkena validasi *"pengajuan ganda"*.
- [ ] **Cek audio mikrofon** Rivaldi & Rafael (tes rekam 10 detik untuk pastikan volume seimbang).

### Akun Demo (Password semua: `password123`)
| Peran | Email | Password | Pembicara |
| :--- | :--- | :--- | :--- |
| **Anggota** | `raka@komikverse.id` | `password123` | Rivaldi |
| **Admin** | `admin@komikverse.id` | `password123` | Rafael |
| **Petugas** | `petugas@komikverse.id` | `password123` | Rivaldi |

> **Tips Transisi Mulus:** Karena alurnya berurutan (**Anggota → Admin → Petugas**), cukup *Logout → Login* cepat, atau buka 2 jendela browser (Chrome biasa untuk Rivaldi, Incognito untuk Admin Rafael) jika direkam dalam 1 layar bersama.

---

## 2. Pembagian Segmen & Timecode (~7 Menit 30 Detik)

| Segmen | Waktu | Pembicara | Fokus Demo |
| :--- | :---: | :--- | :--- |
| **1. Pembukaan & Konsep** | 00:00 – 00:45 | **Rivaldi & Rafael** | Salam, perkenalan anggota & NRP, gambaran umum KOMIKVERSE |
| **2. Katalog Publik & UI Interaktif** | 00:45 – 02:10 | **Rivaldi** | Panel kiri auto-expand, Hot Comics, filter cepat, Komik Acak, Grid/List |
| **3. Alur Anggota (Pengajuan Mandiri)** | 02:10 – 03:15 | **Rivaldi** | Login Anggota, ajukan pinjam di detail komik, cek Riwayat status `menunggu` |
| **4. Panel Admin Lengkap** | 03:15 – 05:15 | **Rafael** | Dashboard Dual Chart, CRUD Komik (+Toggle Hot & +Genre Baru), Genre, Data Anggota, & bukti Admin diblokir verifikasi |
| **5. Alur Petugas (Verifikasi, Kembali & Laporan)** | 05:15 – 07:00 | **Rivaldi** | Login Petugas, klik Setujui/Tolak, stok berkurang otomatis, pengembalian + denda, filter & cetak Laporan |
| **6. Penutup** | 07:00 – 07:30 | **Rivaldi & Rafael** | Ringkasan keunggulan sistem & salam penutup |

---

## 3. Cue-by-Cue Briefing (Aksi Layar + Naskah Bicara)

### Segmen 1 — Pembukaan & Konsep (00:00 – 00:45)
- **Tampilan Layar:** `http://localhost:8080/katalog`.
- **Naskah — Rivaldi:**
  > "Assalamualaikum warahmatullahi wabarakatuh / Selamat malam Pak Fajar Baskoro dan teman-teman. Kami dari kelompok Final Project mata kuliah **Pemrograman Berbasis Kerangka Kerja**. Saya **Muhammad Rivaldi Sholihin**, NRP **5025241188**..."
- **Naskah — Rafael:**
  > "...dan saya **Rafael Mulia Wiratama Simarmata**, NRP **5025241196**."
- **Naskah — Rivaldi:**
  > "Pada video ini kami mendemokan aplikasi **KOMIKVERSE**, Sistem Informasi Perpustakaan Komik berbasis **CodeIgniter 4**, **Bootstrap 5**, **Chart.js**, dan **MySQL** dengan 6 tabel relasional. Aplikasi ini memisahkan tiga peran secara tegas: **Anggota**, **Admin**, dan **Petugas**. Pertama, saya akan menjelaskan halaman publik dan alur **Anggota**."

---

### Segmen 2 — Katalog Publik & Panel Kiri Auto-Expand (00:45 – 02:10)
- **Pembicara:** **Rivaldi**
- **Aksi Layar:**
  1. Arahkan mouse ke **panel kiri** agar melebar otomatis (`68px` → `264px`), tunjukkan tombol **Pin** lalu lepas.
  2. Tunjukkan carousel **Hot Comics** → klik panah **`>`** dan **`<`**.
  3. Uji filter cepat: klik **Hot Only**, **Stok Tersedia**, pilih 1 genre dari panel kiri (mis. **Marvel Comics**), lalu **Reset Filter**.
  4. Klik tombol switch **Grid / List** (tunjukkan mode List dengan sinopsis) lalu kembali ke Grid.
  5. Klik **Acak / Komik Acak** (`/katalog/random`) untuk membuka detail komik acak.
- **Talking Points (Rivaldi):**
  > "Di halaman katalog publik, tersedia 39 koleksi komik ber-cover asli dari 10 kategori genre. Di sisi kiri terdapat panel navigasi bergaya Chrome yang otomatis melebar saat kursor diarahkan dan dapat di-pin. Di bagian atas ada carousel **Hot Comics**, dilengkapi pencarian, filter cepat (*Hot Only*, *Stok Tersedia*, *Rilis 2026*), **Komik Acak**, serta switch tampilan **Grid dan List**."

---

### Segmen 3 — Alur Anggota: Ajukan Peminjaman Mandiri (02:10 – 03:15)
- **Pembicara:** **Rivaldi**
- **Aksi Layar:**
  1. Klik **Masuk** → login sebagai **Anggota** (`raka@komikverse.id` / `password123`).
  2. Tunjukkan sekilas Dashboard Anggota (hanya menampilkan menu milik anggota).
  3. Klik **Katalog Publik** → buka detail komik **The Omega Book** (sorot angka **Stok Tersedia**, misal `4 / 5`).
  4. Isi kotak **Ajukan Peminjaman Komik**: pilih durasi `7 Hari`, isi catatan misal *"Ambil komik siang ini di meja layanan"*, klik **Ajukan Peminjaman**.
  5. Masuk ke **Riwayat Pinjam Saya** → tunjukkan status **`Menunggu Verifikasi`**, tombol **Batalkan**, dan jelaskan stok **belum berkurang**.
- **Talking Points & Handoff ke Rafael (Rivaldi):**
  > "Saat login sebagai **Anggota**, pengguna dapat langsung mengajukan peminjaman dari halaman detail komik dengan memilih durasi dan catatan opsional. Pengajuan tercatat berstatus **Menunggu Verifikasi** di Riwayat Pinjam dan stok belum berkurang sebelum diverifikasi. Sistem juga otomatis mencegah pengajuan ganda pada komik yang sama. Sekarang kita lihat sisi **Admin** yang akan dijelaskan oleh Rafael, termasuk apakah Admin bisa memverifikasi pengajuan ini."

---

### Segmen 4 — Panel Admin Lengkap (03:15 – 05:15)
- **Pembicara:** **Rafael** *(khusus bagian Admin)*
- **Aksi Layar:**
  1. Logout → Login sebagai **Admin** (`admin@komikverse.id` / `password123`).
  2. **Dashboard Admin:** tunjukkan Quick Actions, 4 kartu KPI (termasuk jumlah komik, eksemplar siap, anggota aktif, & indikator antrean verifikasi), **2 grafik Chart.js** (Bar distribusi genre & Doughnut status transaksi), **Hot Comics Unggulan**, dan **Pantauan Stok Terendah**.
  3. **CRUD Data Komik:** buka menu **Data Komik** → klik tombol toggle **Hot** 1-klik di salah satu komik → klik **+ Tambah Komik** → tunjukkan validasi form, upload cover, dan dropdown Genre yang punya opsi **`+ Tambah Genre Baru...`** (klik agar kolom input genre baru muncul dinamis).
  4. **Data Genre & Data Anggota:** buka **Genre Komik** sebentar, lalu buka **Data Anggota** — tekankan bahwa pengelolaan **Data Anggota khusus untuk peran Admin** (tidak dapat diakses Petugas maupun Anggota).
  5. **Monitoring Peminjaman (Bukti Admin Tidak Bisa Verifikasi):** buka menu **Peminjaman** → klik tab **`Menunggu Verifikasi`** → arahkan kursor ke kolom Aksi yang hanya menampilkan tombol **Detail** dan label **`Khusus Petugas`** (tanpa tombol Setujui/Tolak).
- **Talking Points & Handoff ke Rivaldi (Rafael):**
  > "Terima kasih Rivaldi. Sekarang saya akan mendemokan seluruh fitur pada peran **Admin**. Pertama di **Dashboard Admin**, tersedia Quick Actions, 4 kartu KPI, dua grafik analitik menggunakan Chart.js—yakni distribusi koleksi per genre dan status transaksi—serta galeri Hot Comics Unggulan dan Pantauan Stok Terendah.  
  > Di menu **Data Komik**, Admin dapat mengelola koleksi secara penuh, mengaktifkan status **Hot** dengan satu klik, mengunggah cover, serta menambahkan genre baru secara dinamis langsung melalui opsi **+ Tambah Genre Baru** di form komik. Selain itu, menu **Data Anggota** juga dikunci khusus untuk peran Admin melalui `RoleFilter`.  
  > Namun jika kita buka menu **Peminjaman** pada tab **Menunggu Verifikasi**, bisa dilihat bahwa Admin hanya bersifat monitoring—tidak tersedia tombol Setujui maupun Tolak, melainkan label **Khusus Petugas**. Proteksi ini kami terapkan di level route filter maupun controller. Selanjutnya untuk verifikasi pengajuan, pengembalian, dan laporan pada peran **Petugas** akan dilanjutkan oleh Rivaldi."

---

### Segmen 5 — Alur Petugas: Verifikasi, Pengembalian & Laporan (05:15 – 07:00)
- **Pembicara:** **Rivaldi** *(bagian Petugas)*
- **Aksi Layar:**
  1. Logout → Login sebagai **Petugas** (`petugas@komikverse.id` / `password123`).
  2. Tunjukkan di panel kiri bahwa menu **Data Anggota tidak ada** di akun Petugas (hanya operasional sirkulasi & koleksi).
  3. Buka menu **Peminjaman** → klik tab **`Menunggu Verifikasi`** (tunjukkan badge merah jumlah antrean).
  4. Klik **`✓ Setujui`** pada pengajuan milik Raka Pratama → tunjukkan status berubah menjadi **`Dipinjam`**, kolom Petugas terisi *Petugas Perpustakaan*, dan stok komik otomatis berkurang 1. *(Tunjuk juga tombol **`× Tolak`** untuk menjelaskan petugas bisa menolak dengan alasan tanpa mengurangi stok.)*
  5. Klik **Detail** pada transaksi berstatus **`Dipinjam`** atau **`Terlambat`** (mis. `PJM-2026-003`) → klik **Proses Pengembalian** → tunjukkan status menjadi **`Dikembalikan`**, stok pulih kembali, dan denda Rp 2.000/hari terhitung otomatis bila terlambat.
  6. Buka menu **Laporan** → filter rentang tanggal & status (5 status) → klik tombol **Cetak** untuk memperlihatkan preview siap cetak.
- **Talking Points (Rivaldi):**
  > "Terima kasih Rafael. Sekarang saya masuk menggunakan akun **Petugas Perpustakaan**. Bisa dilihat pada menu samping, Petugas tidak memiliki menu Data Anggota, namun di menu **Peminjaman** terdapat badge merah untuk antrean **Menunggu Verifikasi** beserta tombol **`Setujui`** dan **`Tolak`**.  
  > Ketika Petugas mengklik **Setujui**, sistem otomatis mengecek ulang ketersediaan stok, mencatat identitas petugas verifikator, mengubah status menjadi **Dipinjam**, dan mengurangi stok tersedia sebanyak 1 eksemplar. Jika ada pengajuan yang tidak sesuai, Petugas juga bisa mengklik **Tolak** dengan mencantumkan alasan tanpa mengubah stok.  
  > Selanjutnya untuk proses **Pengembalian**, saat komik dikembalikan, sistem otomatis memulihkan stok dan menghitung denda Rp 2.000 per hari jika melewati jatuh tempo. Terakhir di menu **Laporan**, transaksi dapat difilter berdasarkan periode tanggal dan kelima status transaksi, lalu langsung dicetak."

---

### Segmen 6 — Penutup (07:00 – 07:30)
- **Tampilan Layar:** Kembali ke Dashboard atau Katalog Publik.
- **Naskah — Rafael:**
  > "Demikian demonstrasi aplikasi **KOMIKVERSE** berbasis CodeIgniter 4, yang telah menerapkan arsitektur MVC, proteksi autentikasi serta `RoleFilter` 3 peran, CRUD lengkap, dan pelaporan otomatis."
- **Naskah — Rivaldi:**
  > "Terima kasih kepada Bapak Fajar Baskoro atas bimbingannya selama mata kuliah Pemrograman Berbasis Kerangka Kerja. Mohon maaf apabila ada kekurangan. Wassalamualaikum warahmatullahi wabarakatuh."

---

## 4. Tips Cepat Saat Take Video
1. **Handoff sangat rapi:** Alur **Rivaldi (Anggota ajukan)** → **Rafael (Admin cek, ternyata diblokir/khusus Petugas)** → **Rivaldi (Petugas langsung setujui)** membentuk satu cerita utuh tanpa memotong alur transaksi.
2. **Tahan kursor 1–2 detik** di bagian panel kiri *auto-expand*, label **`Khusus Petugas`** di layar Admin, dan tombol **`✓ Setujui` / `× Tolak`** di layar Petugas agar poin pemisahan hak akses terlihat sangat jelas.
3. **Jika salah bicara**, diam 2 detik lalu ulangi kalimat segmen tersebut agar mudah dipotong saat editing.
4. Simpan hasil rekaman akhir di `05_VIDEO_DEMO/Video_Demo.mp4`.
