Analyzed interior.js:L1-800
Ran list workspace files
Analyzed interior.js:L801-872
Analyzed README.md:L1-35
Analyzed app.js:L1-120
Analyzed details.js:L1-120

File [interior.js](file:///c:/Users/rival/OneDrive/Documents/GrafKom/Museum-Betang-Tradisional-V2/Betang-V2/interior.js) adalah modul Three.js yang membangun **seluruh ruang pamer di dalam Rumah Betang** (struktur dinding, plafon, pintu, lampu, perabot & koleksi prosedural, penempatan aset GLB) sekaligus **penataan vegetasi halaman**.

Berikut penjelasan bagian demi bagiannya:

---

### 1. Konstanta & Denah 8 Ruang Pamer ([baris 1–24](file:///c:/Users/rival/OneDrive/Documents/GrafKom/Museum-Betang-Tradisional-V2/Betang-V2/interior.js#L1-L24))
* Mengimpor `three` serta helper arsitektur dari [details.js](file:///c:/Users/rival/OneDrive/Documents/GrafKom/Museum-Betang-Tradisional-V2/Betang-V2/details.js) (`fitLamp`, `sealHouse`, `porchWindow`).
* Menyimpan dimensi acuan bangunan: tinggi lantai panggung (`floor = 4.329`), posisi Z dinding serambi (`roomWallZ = -2.58`), lebar & tinggi pintu (`doorWidth`, `doorHeight`).
* `edges` membagi bentang rumah (dari `x = -33` hingga `33`) menjadi **8 ruangan** dalam array `rooms` (`bilik`, `weave`, `rattan`, `parung`, `craft`, `music`, `pottery`, `kitchen`).
* Setiap ruangan otomatis dihitung batas kiri–kanan, titik tengah `x`, nomor urut (`01`–`08`), posisi pintu (`door`, khusus `bilik` & `parung` digeser agar muat jendela serambi), serta koordinat `camera` dan `target` untuk tur virtual.

---

### 2. Data Koleksi, Offset, & Narasi ([baris 26–98](file:///c:/Users/rival/OneDrive/Documents/GrafKom/Museum-Betang-Tradisional-V2/Betang-V2/interior.js#L26-L98))
* `offsets`: tabel pergeseran `(dx, dz)` untuk menggeser posisi model 3D sekaligus titik fokus kameranya agar tetap sinkron.
* `objectNotes`: katalog 37 koleksi berisi `[judul, deskripsi, koordinatTarget, urlReferensi, nadaGongOpsional]`. Loop di [baris 85–88](file:///c:/Users/rival/OneDrive/Documents/GrafKom/Museum-Betang-Tradisional-V2/Betang-V2/interior.js#L85-L88) langsung menambahkan `offsets` ke koordinat target tersebut.
* `roomNotes`: ringkasan panduan yang ditampilkan di panel untuk tiap ruangan.

---

### 3. Palet Material & Utilitas Penempatan ([baris 101–138](file:///c:/Users/rival/OneDrive/Documents/GrafKom/Museum-Betang-Tradisional-V2/Betang-V2/interior.js#L101-L138))
* `colors` & `applyPalette(material)`: menyeragamkan `color`, `roughness`, dan `metalness` material bawaan model Blender/GLB berdasarkan `material.name`.
* `place(root, x, y, z, scale, rotation, flip)`: menskalakan dan memutar model (opsi `flip` membalik 180° sumbu Z karena sebagian aset Blender menghadap `-Y`), lalu menghitung *bounding box* (`THREE.Box3`) agar alas model (`bounds.min.y`) menapak tepat di ketinggian `y`.

---

### 4. Pembangunan Interior — `buildInterior(props, register, house)` ([baris 140–805](file:///c:/Users/rival/OneDrive/Documents/GrafKom/Museum-Betang-Tradisional-V2/Betang-V2/interior.js#L140-L805))

Fungsi ini mengembalikan `{ root, solid, upperPanels, roomStates }`:
* `root`: grup utama `Interior_Betang`.
* `solid`: daftar mesh padat untuk deteksi tabrakan (*collision*) saat mode jalan kaki.
* `upperPanels`: bagian plafon, balok, dan rangka lampu yang disembunyikan saat fitur **Buka atap** aktif.
* `roomStates`: `Map` status pintu (buka/tutup) dan lampu (nyala/mati) tiap ruang.

Isi utamanya dibagi menjadi 4 tahap:

1. **Material & Helper Pembuat Objek ([baris 146–265](file:///c:/Users/rival/OneDrive/Documents/GrafKom/Museum-Betang-Tradisional-V2/Betang-V2/interior.js#L146-L265))**
   * Mendefinisikan palet material PBR (`MeshStandardMaterial`) seperti kayu dinding, kayu ulin, 4 warna papan lantai, kuningan, rotan, kain tenun, dan tanah liat.
   * `box` / `slab`: membuat balok 3D dengan bayangan aktif.
   * `artwork`: menggambar grafis 2D pada `<canvas>` HTML5 lalu mengubahnya menjadi `CanvasTexture` untuk `plaque` (papan nama ruang/koleksi), `display` (pedestal pameran), dan `fabric` (motif belah ketupat kain tenun).
   * `strut`: membuat batang miring antara 2 titik 3D memakai `quaternion`.
   * `prop` & `moveExhibit`: membungkus koleksi dalam grup, menerapkan `offsets`, dan mendaftarkannya lewat callback `register` agar bisa diklik (*raycasting*).
   * `wall`: membuat dinding papan kayu beserta garis sambungan vertikalnya.

2. **Struktur Ruangan, Plafon, Pintu, & Lampu ([baris 267–406](file:///c:/Users/rival/OneDrive/Documents/GrafKom/Museum-Betang-Tradisional-V2/Betang-V2/interior.js#L267-L406))**
   * Memanggil `sealHouse(...)` untuk menutup celah struktur luar, lalu memasang papan plafon utuh dan balok rangka (`ceilingFrame`).
   * Di dalam loop `rooms`, membangun dinding depan, jendela serambi (`porchWindow` khusus `bilik` & `parung`), sekat partisi antar-ruang, dan 15 papan lantai per ruang.
   * Membuat pintu interaktif bertumpu pada grup engsel (`pivot`), lengkap dengan kusen, pegangan kuningan, dan 2 plakat nama (depan pintu & sisi dalam).
   * Memasang lampu gantung rotan (`fitLamp`) + `PointLight` yang bayangannya di-cache (`shadow.autoUpdate = false`) agar ringan dan cahayanya tidak bocor ke kolong rumah.

3. **Pembuatan Koleksi & Perabot Prosedural ([baris 408–735](file:///c:/Users/rival/OneDrive/Documents/GrafKom/Museum-Betang-Tradisional-V2/Betang-V2/interior.js#L408-L735))**
   * Menggunakan helper bentuk khusus:
     * `turned`: `LatheGeometry` untuk benda hasil putaran (guci balanga, tempayan, mangkuk, cangkir, periuk, gulungan tikar).
     * `pillow`: `SphereGeometry` yang dipipihkan.
     * `rug`: `BufferGeometry` kustom dengan *vertex colors* untuk menggambar tekstur anyaman dan bingkai tikar dalam satu mesh.
   * Menyusun puluhan benda pameran secara prosedural: dipan, peti, lemari, meja jamuan, bakul gantung, tungku & periuk, bingkai tenun (`loom`), 3 kain tenun (`textiles`), gulungan benang (`yarn`), peraga anyaman (`weaving`), maket Rumah Betang (`miniature`), tiang `jihi`, tangga `hejan`, rangka atap `truss`, tahap pembentukan gerabah (`profiles`), hingga guci balanga (`jar`).
   * Khusus `seatSet` ([baris 462–468](file:///c:/Users/rival/OneDrive/Documents/GrafKom/Museum-Betang-Tradisional-V2/Betang-V2/interior.js#L462-L468)), memindahkan `Kursi001` dan `Meja` bawaan model `house` tanpa merusak transformasinya.

4. **Penempatan & Penyesuaian Model GLB Eksternal ([baris 737–804](file:///c:/Users/rival/OneDrive/Documents/GrafKom/Museum-Betang-Tradisional-V2/Betang-V2/interior.js#L737-L804))**
   * Menerima 6 model GLB dari `props`: rak gong (`rack`), gong tunggal (`single`), gong kotak (`gongBox`), bangku panjang (`bench`), meja persiapan (`prep`), dan meja gong (`small`).
   * Menyesuaikan ketinggian vertex kaki meja `prep` (`Cube040/041/042/045`) secara langsung dengan `mapLinear` ([baris 748–763](file:///c:/Users/rival/OneDrive/Documents/GrafKom/Museum-Betang-Tradisional-V2/Betang-V2/interior.js#L748-L763)).
   * Menambahkan palang atas dan tali gantung untuk 3 gong pada `rack` ([baris 770–791](file:///c:/Users/rival/OneDrive/Documents/GrafKom/Museum-Betang-Tradisional-V2/Betang-V2/interior.js#L770-L791)), mengatur `shadowSide = THREE.BackSide` pada `small` untuk mencegah artefak bayangan, dan meletakkan `single` tepat di atas permukaan meja gong (`tableTop + 0.005`).

---

### 5. Penataan Vegetasi Halaman — `plantYard(house, trees)` ([baris 808–872](file:///c:/Users/rival/OneDrive/Documents/GrafKom/Museum-Betang-Tradisional-V2/Betang-V2/interior.js#L808-L872))
* Fungsi `anchor(group, x, z)` menyelaraskan dasar pohon/pisang agar menancap ke tanah (`y = -0.12`) dengan mengonversi pergeseran dari ruang dunia ke ruang lokal parent-nya.
* Menempatkan 3 rumpun pisang (`Pisang_A`, `Pisang_A001`, `Pisang_B`) dan menduplikasi grup `trees` (`Pohon_A/B/C`) ke 6 lokasi sekitar bangunan.
* Membuat 3 pohon **Sawit** secara prosedural: batang silinder + 20 pelepah melengkung berbentuk parabola dari segitiga `BufferGeometry` dengan gradasi warna daun (*vertex colors*).

---

### Hubungan dengan File Utama Lainnya
* [app.js](file:///c:/Users/rival/OneDrive/Documents/GrafKom/Museum-Betang-Tradisional-V2/Betang-V2/app.js) — mengatur *scene* Three.js, kamera (`OrbitControls` & mode jalan WASD), pemuatan model GLB, interaksi klik, suara gong, dan memanggil `buildInterior` serta `plantYard` dari `interior.js`.
* [details.js](file:///c:/Users/rival/OneDrive/Documents/GrafKom/Museum-Betang-Tradisional-V2/Betang-V2/details.js) — membuat detail arsitektur berpoligon halus (lampu rotan, jendela serambi/papan ulin, penutup celah rumah, serta dekorasi halaman).

Kalau kamu mau dijelaskan lebih dalam bagian tertentu (misalnya logika interaksi di [app.js](file:///c:/Users/rival/OneDrive/Documents/GrafKom/Museum-Betang-Tradisional-V2/Betang-V2/app.js), pembuatan geometri di [details.js](file:///c:/Users/rival/OneDrive/Documents/GrafKom/Museum-Betang-Tradisional-V2/Betang-V2/details.js), atau skrip build/uji), bilang saja!
