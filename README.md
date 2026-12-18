# Penjelasan Logika Kode `lmis.py`

Dokumen ini menjelaskan secara rinci **alur dan logika program** di dalam `lmis.py` untuk menyelesaikan permasalahan **Largest Monotonically Increasing Subsequence (LMIS)** (Tugas Praktikum 1 Teori Graph — `TG 02 Tree.pptx` Slide 3 & Slide 17).

---

## Gambaran Besar Alur Program

Saat `lmis.py` dijalankan, alur eksekusinya mengikuti urutan berikut:

```text
Input (CLI / Menu Interaktif / File / Acak)
        │
        ▼
  parse_sequence()           ──► Mengubah teks menjadi list angka [int/float]
        │
        ▼
  print_full_report()        ──► Menjalankan 3 algoritma sekaligus pada input yang sama:
        ├── 1. build_lmis_tree()      (Pendekatan Tree + DFS — O(2^n))
        ├── 2. solve_dp()             (Dynamic Programming — O(n^2))
        └── 3. solve_binary_search()  (Patience Sorting + Binary Search — O(n log n))
        │
        ▼
  render_ascii_tree() + Output Terminal / Ekspor JSON
```

---

## 1. Konfigurasi Mode & Struktur Data (Baris 27–86)

### 1.1 Abstraksi Relasi Monotonik (`MODE_CONFIG`, baris 31–36)
Agar satu algoritma dapat menangani 4 jenis urutan tanpa menduplikasi kode, operator pembanding disimpan sebagai fungsi *lambda* di dalam dictionary:

```python
MODE_CONFIG = {
    "strict-inc": ("Strictly Increasing (a < b)", lambda a, b: a < b),
    "non-dec":    ("Non-Decreasing (a <= b)",     lambda a, b: a <= b),
    "strict-dec": ("Strictly Decreasing (a > b)", lambda a, b: a > b),
    "non-inc":    ("Non-Increasing (a >= b)",     lambda a, b: a >= b),
}
```

Di dalam `build_lmis_tree` dan `solve_dp`, fungsi pembanding cukup diambil sekali dengan `comp = MODE_CONFIG[mode][1]`, lalu setiap pengecekan apakah elemen `b` boleh mengikuti `a` cukup memanggil `comp(a, b)`.

### 1.2 Representasi Simpul & Hasil (`@dataclass`, baris 39–86)
- **`TreeNode` (baris 40–47):**
  - `value`: nilai elemen (bernilai `None` khusus untuk *dummy root*).
  - `index`: posisi asli elemen pada urutan input (`-1` untuk *dummy root*). Menyimpan indeks sangat penting agar nilai duplikat tetap bisa dibedakan posisinya.
  - `depth`: level simpul dari *root* (`0` untuk *root*, `1` untuk elemen pertama, dst.).
  - `children`: daftar anak simpul yang membentuk struktur *tree*.
  - `on_optimal_path`: penanda `True/False` apakah simpul berada pada setidaknya satu jalur LMIS terpanjang.
- **`TreeAnalysis`, `DPAnalysis`, `BinarySearchAnalysis`:** wadah hasil terstruktur agar setiap fungsi mengembalikan data yang rapi, mudah dicetak, dan mudah diuji di `test_lmis.py`.

---

## 2. Logika Parsing Input (`parse_sequence`, baris 95–109)

1. Semua pemisah umum (`,`, `;`, `\n`, `\t`) diganti menjadi spasi tunggal, lalu dipecah dengan `.split(" ")` sambil membuang token kosong.
2. Jika hasil token kosong, program langsung melempar `ValueError`.
3. Setiap token dikonversi ke `float(tok)`. Jika gagal, dilempar `ValueError` yang menyebut token bermasalah.
4. Jika `val.is_integer()` bernilai `True` (misal `4.0`), nilainya disimpan sebagai `int(val)` (`4`), sedangkan pecahan (misal `2.5`) tetap `float`. Tujuannya agar output bilangan bulat tetap bersih tanpa `.0`.

---

## 3. Logika Algoritma 1: Pendekatan Tree (`build_lmis_tree`, baris 112–238)

Fungsi ini mengimplementasikan langsung konsep **TG 02 Slide 3** melalui **3 tahap penelusuran DFS** di atas pohon:

### Tahap 1 — Konstruksi Pohon Rekursif (`expand`, baris 146–163)
- Program membuat simpul akar kosong `root = TreeNode(value=None, index=-1, depth=0)` dan menghitung `node_count = 1`.
- Saat `expand(node)` dipanggil:
  1. `start = node.index + 1`: pencarian anak **selalu dimulai dari indeks setelah `node.index`**. Untuk *root* (`index = -1`), `start = 0` sehingga seluruh elemen `seq[0..n-1]` menjadi anak langsung di level 1.
  2. Untuk tiap `j` dari `start` hingga `n - 1`, dicek kondisi:
     ```python
     if node.index == -1 or comp(node.value, seq[j]):
     ```
     - Jika simpul saat ini adalah *root*, semua elemen diterima.
     - Jika bukan *root*, hanya elemen `seq[j]` yang memenuhi relasi monotonik terhadap `node.value` yang dijadikan anak.
  3. **Pengaman Memori (`max_nodes`):** Sebelum membuat anak baru, `node_count` dinaikkan 1. Jika `node_count > max_nodes` (default `5000`), bendera `aborted = True` diset dan seluruh rekursi langsung berhenti agar input besar (misal 25 angka terurut naik dengan $2^{25}$ simpul) tidak membuat program *hang*.
  4. Jika aman, dibuat `child = TreeNode(value=seq[j], index=j, depth=node.depth + 1)`, ditambahkan ke `node.children`, lalu langsung memanggil `expand(child)` secara rekursif.

### Tahap 2 — Analisis Properti Tree (`analyze_stats`, baris 187–202)
Melakukan DFS dari `root` untuk menghitung properti sesuai materi Teori Graph:
- `max_depth`: kedalaman terbesar yang pernah ditemui (`height` pohon = panjang LMIS).
- Jika `not node.children` (tidak punya anak): `leaf_count += 1` (*pendant vertex*).
- Jika punya anak: `internal_count += 1` (*internal vertex*).
- Jumlah sisi dihitung sebagai `edge_count = node_count - 1` sesuai **Teorema 2-2** ($e = v - 1$).

### Tahap 3 — Penandaan Jalur Optimal & Pengumpulan Solusi (`mark_and_collect`, baris 207–226)
Menggunakan pola **backtracking + post-order DFS** dengan penyangga `current_path`:
1. **Saat masuk ke simpul** (selain *root*): `(node.index, node.value)` ditambahkan ke `current_path`.
2. **Kasus dasar (simpul adalah daun / `not node.children`):**
   - Jika `node.depth == max_depth` (dan `max_depth > 0`), berarti jalur dari *root* sampai daun ini adalah **solusi LMIS optimal**.
   - `is_opt = True`, lalu salinan `list(current_path)` disimpan ke `optimal_paths`.
3. **Kasus rekursif (simpul internal):**
   - Menelusuri semua `child`. Jika **minimal satu anak** mengembalikan `True`, maka simpul induk ini juga menjadi bagian dari jalur optimal (`is_opt = True`).
4. **Saat keluar dari simpul:**
   - Menyimpan `node.on_optimal_path = is_opt` (dipakai untuk memberi tanda `*` di ASCII tree).
   - Memanggil `current_path.pop()` (*backtrack*) agar cabang berikutnya memulai dari prefix yang bersih.

> **Contoh pada `[4, 1, 13, 7, 0, 2, 8, 11, 3]`:** `expand` membentuk 49 simpul (48 sisi), `analyze_stats` menemukan `max_depth = 4`, `internal = 20`, `leaf = 29`, dan `mark_and_collect` mengumpulkan 4 jalur: `4->7->8->11`, `1->7->8->11`, `1->2->8->11`, dan `0->2->8->11`.

---

## 4. Logika Algoritma 2: Dynamic Programming (`solve_dp`, baris 241–344)

Karena pohon pada `build_lmis_tree` membangun sub-pohon yang sama berulang kali, `solve_dp` menyelesaikannya dalam waktu **$O(n^2)$** melalui dua fase:

### Fase 1 — Pengisian Tabel DP, Pendahulu, dan Jumlah Solusi (baris 268–290)
Disiapkan tiga larik berukuran `n`:
- `dp[i]`: panjang LMIS terpanjang yang **berakhir tepat di indeks `i`** (inisialisasi `1`, karena elemen tunggal saja sudah membentuk subsekuensi panjang 1).
- `preds[i]`: daftar semua indeks `j < i` yang menghasilkan panjang terbaik menuju `i`.
- `counts[i]`: **jumlah eksak** subsekuensi terpanjang yang berakhir di indeks `i`.

Untuk setiap `i` dari `0` sampai `n - 1`:
1. Loop dalam memeriksa setiap `j` dari `0` sampai `i - 1`.
2. Jika `comp(seq[j], seq[i])` benar, dihitung kandidat panjang `cand = dp[j] + 1`:
   - Jika `cand > best_len`: ditemukan jalur yang lebih panjang → perbarui `best_len = cand` dan **reset** `preds[i] = [j]`.
   - Jika `cand == best_len`: ditemukan jalur lain yang sama panjang → **tambahkan** `preds[i].append(j)`.
3. Setelah loop `j` selesai:
   - `dp[i] = best_len`.
   - Jika `preds[i]` tidak kosong, maka `counts[i] = sum(counts[p] for p in preds[i])` (aturan penjumlahan kombinatorial: semua jalur optimal ke tiap pendahulu `p` dapat diperpanjang oleh `seq[i]`). Jika kosong, `counts[i] = 1`.
4. Panjang maksimum adalah `max_len = max(dp)`, semua titik akhirnya adalah `end_indices = [i for i in range(n) if dp[i] == max_len]`, dan total seluruh solusi optimal adalah `total_opt = sum(counts[i] for i in end_indices)`.

### Fase 2 — Rekonstruksi Jalur Optimal Secara Terurut (baris 294–335)
Alih-alih melakukan *backtracking* mundur dari belakang (yang menghasilkan urutan terbalik dan harus dibalik-balik), `lmis.py` mengubah graf pendahulu menjadi **DAG (Directed Acyclic Graph) maju hanya untuk simpul yang valid**:
1. Tandai `can_reach_opt[idx] = True` untuk semua indeks di `end_indices`.
2. Iterasi mundur `i` dari `n - 1` turun ke `0`: jika `can_reach_opt[i]` bernilai `True`, maka setiap pendahulu `p` di `preds[i]` juga pasti bisa mencapai solusi optimal (`can_reach_opt[p] = True`), sehingga ditambahkan sisi maju `succs[p].append(i)`.
3. Setiap `succs[p]` diurutkan naik agar urutan solusi yang direkonstruksi konsisten dari indeks kiri ke kanan (identik dengan urutan DFS pada `build_lmis_tree`).
4. Ambil semua titik awal `start_indices` (simpul dengan `can_reach_opt[i] == True` dan `dp[i] == 1`), lalu jalankan `dfs_reconstruct(idx)` mengikuti sisi maju `succs[idx]` hingga `dp[idx] == max_len`, dengan batas `max_paths = 200` agar tetap cepat walau jumlah kombinasi optimal sangat banyak.

---

## 5. Logika Algoritma 3: Patience Sorting + Binary Search (`solve_binary_search`, baris 347–394)

Algoritma ini menghitung panjang LMIS dan 1 contoh jalur optimal dalam waktu **$O(n \log n)$**.

### Trik Transformasi Mode (baris 364–366)
Fungsi pencarian biner bawaan Python (`bisect_left` dan `bisect_right`) hanya bekerja pada larik yang **terurut naik**. Agar tetap bisa menangani mode menurun (`strict-dec` dan `non-inc`):
- Elemen diubah tandanya menjadi `-x` apabila mode bersifat menurun (`transformed = [-x if is_decreasing else x for x in seq]`). Karena $a > b \iff -a < -b$, mencari urutan menurun pada `seq` ekuivalen dengan mencari urutan menaik pada `transformed`.
- Pemilihan jenis *binary search*:
  - Mode ketat (`strict-inc` / `strict-dec`) memakai **`bisect.bisect_left`** (nilai sama akan menimpa elemen yang sama, tidak memperpanjang urutan).
  - Mode tak-ketat (`non-dec` / `non-inc`) memakai **`bisect.bisect_right`** (nilai sama ditempatkan di sebelah kanan sehingga boleh memperpanjang urutan).

### Pemeliharaan Larik `tails` & Pointer `parent` (baris 368–388)
Digunakan tiga larik:
- `tails_val[k]`: elemen akhir **terkecil** (dalam bentuk `transformed`) dari seluruh subsekuensi valid sepanjang `k + 1`. Semakin kecil elemen akhirnya, semakin besar peluang diperpanjang oleh elemen berikutnya.
- `tails_idx[k]`: menyimpan **indeks asli** elemen yang saat ini menempati `tails_val[k]`.
- `parent[i]`: menyimpan indeks elemen tepat sebelum `i` di dalam subsekuensi optimal yang berakhir di `i` (default `-1`).

Untuk setiap `(i, val)` di `transformed`:
1. Cari posisi `pos` pada `tails_val` menggunakan `bisect_left` / `bisect_right`.
2. Jika `pos == len(tails_val)` (lebih besar dari semua ujung yang ada): tambah elemen ke ujung (`append`) → panjang LMIS bertambah 1.
3. Jika `pos < len(tails_val)`: ganti `tails_val[pos]` dan `tails_idx[pos]` dengan elemen baru yang lebih baik (lebih kecil).
4. Jika `pos > 0`: catat `parent[i] = tails_idx[pos - 1]` (karena elemen `i` melanjutkan subsekuensi sepanjang `pos` yang ujung terbaiknya saat itu ada di `tails_idx[pos - 1]`).
5. **Rekonstruksi Jalur (baris 383–388):** Mulai dari `curr = tails_idx[-1]` (ujung subsekuensi terpanjang), ikuti `curr = parent[curr]` sampai `-1`, ambil nilai asli `seq[curr]`, lalu balik urutan list dengan `sample.reverse()`.

---

## 6. Logika Render ASCII Tree (`render_ascii_tree`, baris 397–413)

Fungsi ini mencetak pohon secara rekursif dengan garis vertikal yang rapi melalui dua string bantu:
- `connector`: memakai `` "`-- " `` jika `child` adalah anak terakhir dari induknya (`is_last = True`), atau `"|-- "` jika masih ada saudara di bawahnya.
- `extension`: ditambahkan ke `prefix` untuk level di bawahnya—memakai `"    "` (4 spasi) jika `is_last`, atau `"|   "` jika masih ada cabang lain di bawah induk agar garis vertikal tetap tersambung.
- `mark`: menambahkan `" *"` di belakang label apabila `child.on_optimal_path` bernilai `True`.

---

## 7. Logika Laporan & Antarmuka CLI (`print_full_report`, `interactive_menu`, `main`, baris 424–642)

- **`print_full_report` (baris 424–514):** memanggil `build_lmis_tree`, `solve_dp`, dan `solve_binary_search` pada input yang sama, mencetak ringkasan hasil, properti *Tree*, perbandingan waktu eksekusi (`time.perf_counter()`), ASCII tree (jika `vertex_count <= 250`), dan menulis file JSON jika `export_json_path` diberikan.
- **`interactive_menu` (baris 517–581):** loop menu terminal (`while True`) yang menyimpan `mode` aktif dan `last_seq` agar pengguna bisa mencoba preset slide, input manual, angka acak, file `.txt`/`.csv`, mengganti mode monotonik, dan mengekspor hasil terakhir ke JSON.
- **`main` (baris 584–638):** memakai `argparse` untuk menangani flag `--slide`, `--seq`, `--file`, `--mode`, `--no-tree`, dan `--export`. Jika tidak ada flag input yang diberikan, program otomatis masuk ke `interactive_menu()`.

---

## Cara Menjalankan & Menguji `lmis.py`

```powershell
cd tugas_praktikum_1_lmis

# Jalankan contoh Slide 3 (4, 1, 13, 7, 0, 2, 8, 11, 3)
python lmis.py --slide

# Jalankan dengan input kustom dan mode non-decreasing (<=)
python lmis.py --seq "3, 1, 2, 2, 4, 2, 5" --mode non-dec

# Ekspor hasil ke JSON tanpa menampilkan ASCII tree
python lmis.py --slide --no-tree --export hasil_lmis.json

# Jalankan menu interaktif
python lmis.py

# Jalankan seluruh unit test verifikasi (test_lmis.py)
python -m unittest -v test_lmis.py
```
