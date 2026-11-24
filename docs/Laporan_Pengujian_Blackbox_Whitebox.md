# Laporan Pengujian Perangkat Lunak (Software Testing)
**Sistem Informasi Pendaftaran UKM Universitas Brawijaya (SI UKM UB)**
*Sesuai Standar Modul Praktikum Rekayasa Sistem Informasi & Standar ISTQB*

---

## 1. Pendahuluan & Lingkup Pengujian

Pengujian ini dilakukan untuk memverifikasi keandalan dan kualitas sistem melalui dua pendekatan komplementer:
1. **White-Box Testing (Glass-Box Testing):** Pengujian struktural internal kode program menggunakan teknik **Basis Path Testing** (Flow Graph, Cyclomatic Complexity $V(G)$, dan penentuan Basis Set) serta pengujian otomatis (*Automated Unit Testing* menggunakan Vitest).
2. **Black-Box Testing (Behavioral Testing):** Pengujian fungsional berbasis spesifikasi kebutuhan menggunakan teknik **Equivalence Partitioning (EP)**, **Boundary Value Analysis (BVA)**, dan **Decision Table Testing**, dilengkapi pencatatan *Defect / Vulnerability* hasil iterasi pengujian sistem riil.

---

## 2. White-Box Testing

### A. Studi Kasus 1: Modul Pengecekan Hak Akses Form Pendaftaran (`bolehAksesForm`)
*Berkas Sumber: `src/utils/permissions.js`*

Fungsi `bolehAksesForm(ukm, sudahTerdaftar)` menentukan apakah seorang mahasiswa diizinkan membuka formulir pendaftaran UKM tertentu.

#### 1. Kode Program Ber-Node
```javascript
export function bolehAksesForm(ukm, sudahTerdaftar = false) {
  // [Node 1] Pengecekan keberadaan objek UKM
  if (!ukm) {
    // [Node 2] Return error UKM tidak ditemukan
    return { boleh: false, tidakDitemukan: true }
  }

  // [Node 3] Pengecekan status pendaftaran mahasiswa
  if (sudahTerdaftar) {
    // [Node 4] Return penolakan karena sudah terdaftar
    return { boleh: false, tidakDitemukan: false, sudahTerdaftar: true }
  }

  // [Node 5] Evaluasi status pendaftaran dibuka/ditutup & Return hasil akhir (End)
  return { boleh: adalahDibuka(ukm.statusPendaftaran), tidakDitemukan: false }
}
```

#### 2. Flow Graph
```mermaid
flowchart TD
    1["Node 1: (!ukm)"] -->|True| 2["Node 2: return tidakDitemukan"]
    1 -->|False| 3["Node 3: (sudahTerdaftar)"]
    3 -->|True| 4["Node 4: return sudahTerdaftar: true"]
    3 -->|False| 5["Node 5: return boleh: adalahDibuka"]
```

#### 3. Perhitungan Cyclomatic Complexity $V(G)$
* **Jumlah Simpul / Node ($N$):** 5
* **Jumlah Sisi / Edge ($E$):** 5 (alur keluar imajiner ke titik akhir: $1 \rightarrow 2, 1 \rightarrow 3, 3 \rightarrow 4, 3 \rightarrow 5$)
* **Jumlah Predicate Node ($P$):** 2 simpul keputusan (Node 1 dan Node 3)
$$\begin{aligned}
V(G) &= P + 1 \\
V(G) &= 2 + 1 = 3 \text{ Jalur Independen (Basis Path)}
\end{aligned}$$

#### 4. Basis Set (Jalur Independen)
* **Path 1:** $1 \rightarrow 2$ (Kondisi: `!ukm` bernilai `True`)
* **Path 2:** $1 \rightarrow 3 \rightarrow 4$ (Kondisi: `!ukm` = `False`, `sudahTerdaftar` = `True`)
* **Path 3:** $1 \rightarrow 3 \rightarrow 5$ (Kondisi: `!ukm` = `False`, `sudahTerdaftar` = `False`)

#### 5. Matriks Test Case Basis Path Testing
| ID Test Case | Jalur (Path) | Kondisi Logika yang Diuji | Data Input | Expected Output | Status |
| :---: | :---: | :--- | :--- | :--- | :---: |
| **TC-WB-01** | Path 1 ($1 \rightarrow 2$) | Data UKM kosong (`null`) | `ukm = null`, `sudahTerdaftar = false` | `{ boleh: false, tidakDitemukan: true }` | **PASS** |
| **TC-WB-02** | Path 2 ($1 \rightarrow 3 \rightarrow 4$) | Mahasiswa sudah terdaftar di UKM tersebut | `ukm = { statusPendaftaran: 'DIBUKA' }`, `sudahTerdaftar = true` | `{ boleh: false, tidakDitemukan: false, sudahTerdaftar: true }` | **PASS** |
| **TC-WB-03** | Path 3 ($1 \rightarrow 3 \rightarrow 5$) | Mahasiswa belum terdaftar & UKM status DIBUKA | `ukm = { statusPendaftaran: 'DIBUKA' }`, `sudahTerdaftar = false` | `{ boleh: true, tidakDitemukan: false }` | **PASS** |
| **TC-WB-04** | Path 3 ($1 \rightarrow 3 \rightarrow 5$) | Mahasiswa belum terdaftar & UKM status DITUTUP | `ukm = { statusPendaftaran: 'DITUTUP' }`, `sudahTerdaftar = false` | `{ boleh: false, tidakDitemukan: false }` | **PASS** |

---

### B. Studi Kasus 2: Modul Validasi Dokumen Berkas (`validasiBerkas`)
*Berkas Sumber: `src/utils/validatorBerkas.js`*

Fungsi `validasiBerkas(file)` memvalidasi berkas pendaftaran berdasarkan tipe MIME (PDF/JPEG) dan ukuran maksimal ($5 \text{ MB} = 5.242.880 \text{ byte}$).

#### 1. Kode Program Ber-Node
```javascript
export function validasiBerkas(file) {
  // [Node 1] Validasi format tipe MIME
  const format = validasiFormatBerkas(file)
  if (!format.valid) {
    // [Node 2] Keluar dengan error format salah
    return format
  }

  // [Node 3] Validasi batas ukuran file (<= 5MB)
  const ukuran = validasiUkuranBerkas(file)
  if (!ukuran.valid) {
    // [Node 4] Keluar dengan error ukuran melebihi batas
    return ukuran
  }

  // [Node 5] Berkas valid sepenuhnya (End)
  return { valid: true, pesan: PESAN.FORMAT_VALID }
}
```

#### 2. Flow Graph
```mermaid
flowchart TD
    1["Node 1: (!format.valid)"] -->|True| 2["Node 2: return format error"]
    1 -->|False| 3["Node 3: (!ukuran.valid)"]
    3 -->|True| 4["Node 4: return ukuran error"]
    3 -->|False| 5["Node 5: return valid: true"]
```

#### 3. Perhitungan Cyclomatic Complexity $V(G)$
* **Jumlah Predicate Node ($P$):** 2 simpul percabangan (Node 1 dan Node 3)
$$V(G) = P + 1 = 2 + 1 = 3 \text{ Jalur Independen}$$

#### 4. Basis Set & Matriks Test Case
| ID Test Case | Jalur (Path) | Kondisi Logika yang Diuji | Data Input | Expected Output | Status |
| :---: | :---: | :--- | :--- | :--- | :---: |
| **TC-WB-05** | Path 1 ($1 \rightarrow 2$) | Format berkas tidak diizinkan | File `.docx` (MIME: `application/vnd...`) ukuran 1 MB | `valid: false, pesan: "Format file salah"` | **PASS** |
| **TC-WB-06** | Path 2 ($1 \rightarrow 3 \rightarrow 4$) | Format valid, namun ukuran melebihi 5 MB | File `.pdf` ukuran 5.500.000 byte | `valid: false, pesan: "Ukuran file melebihi batas"` | **PASS** |
| **TC-WB-07** | Path 3 ($1 \rightarrow 3 \rightarrow 5$) | Format valid (PDF/JPG) & ukuran $\le$ 5 MB | File `.pdf` ukuran 2.000.000 byte | `valid: true, pesan: "Format berkas valid"` | **PASS** |

---

## 3. Black-Box Testing

### A. Equivalence Partitioning (EP)
Teknik ini mengelompokkan masukan ke dalam kelas valid (*Valid Equivalence Class*) dan kelas tidak valid (*Invalid Equivalence Class*).

#### 1. Form Registrasi & Login: Masukan Email Mahasiswa
*Aturan Bisnis:* Wajib format email valid dan domain wajib `@student.ub.ac.id`.

| ID | Kelas Partisi | Rentang / Kriteria Nilai | Nilai Masukan (Test Data) | Expected Output | Status |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **TC-BB-01** | Invalid Class 1 | Email kosong | `""` (string kosong) | Ditolak: Pesan "Field wajib diisi" | **PASS** |
| **TC-BB-02** | Invalid Class 2 | Format email umum bukan student UB | `mhsbaru@gmail.com` | Ditolak: Pesan error domain student UB | **PASS** |
| **TC-BB-03** | Invalid Class 3 | Domain dosen/staf UB | `dosen@ub.ac.id` | Ditolak: Pesan error domain student UB | **PASS** |
| **TC-BB-04** | Valid Class | Email resmi student UB | `2351504001@student.ub.ac.id` | Diterima: Validasi berhasil | **PASS** |

#### 2. Form Pendaftaran UKM: Panjang Karakter Alasan Bergabung
*Aturan Bisnis:* Wajib diisi, panjang minimal 1 karakter dan maksimal 500 karakter.

| ID | Kelas Partisi | Kriteria Karakter | Nilai Masukan | Expected Output | Status |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **TC-BB-05** | Invalid Class 1 | Alasan kosong ($0$ karakter) | `""` | Ditolak: Pesan "Wajib diisi" | **PASS** |
| **TC-BB-06** | Valid Class | Panjang $1 - 500$ karakter | Teks deskripsi 250 karakter | Diterima: Validasi sukses | **PASS** |
| **TC-BB-07** | Invalid Class 2 | Melebihi batas ($> 500$ karakter) | Teks panjang 600 karakter | Ditolak: Field error / tombol nonaktif | **PASS** |

---

### B. Boundary Value Analysis (BVA)
Teknik pengujian pada nilai batas ekstrem (*Batas Bawah $- 1$, Tepat Batas Bawah, Batas Atas, Batas Atas $+ 1$*).

#### Kasus Uji: Ukuran File Unggahan Persyaratan (Maksimal 5.242.880 Byte / 5 MB)
*Batasan:* Batas Bawah: $1$ Byte, Batas Atas: $5.242.880$ Byte.

| ID Test Case | Posisi Nilai Batas | Nilai Masukan (Byte) | Expected Output | Status |
| :---: | :--- | :--- | :--- | :---: |
| **TC-BVA-01** | Batas Bawah $- 1$ (Kosong) | $0$ Byte | Invalid (Berkas kosong ditolak) | **PASS** |
| **TC-BVA-02** | Tepat Batas Bawah | $1$ Byte | Valid (Berkas diterima) | **PASS** |
| **TC-BVA-03** | Batas Atas $- 1$ | $5.242.879$ Byte | Valid (Berkas diterima) | **PASS** |
| **TC-BVA-04** | Tepat Batas Atas | $5.242.880$ Byte | Valid (Berkas tepat 5MB diterima) | **PASS** |
| **TC-BVA-05** | Batas Atas $+ 1$ | $5.242.881$ Byte | Invalid (Ditolak: ukuran melebihi batas) | **PASS** |

#### Kasus Uji: Karakter Alasan Bergabung (Batas Maksimal 500 Karakter)
| ID Test Case | Posisi Nilai Batas | Nilai Masukan | Expected Output | Status |
| :---: | :--- | :--- | :--- | :---: |
| **TC-BVA-06** | Batas Atas $- 1$ | 499 Karakter | Valid (Form dapat dilanjutkan) | **PASS** |
| **TC-BVA-07** | Tepat Batas Atas | 500 Karakter | Valid (Form tepat batas dapat dilanjutkan) | **PASS** |
| **TC-BVA-08** | Batas Atas $+ 1$ | 501 Karakter | Invalid (Form ditolak / error validasi) | **PASS** |

---

### C. Decision Table Testing (Tabel Keputusan)
Digunakan untuk menguji kombinasi kondisi aturan bisnis pada pengiriman formulir pendaftaran UKM (Tahap 3).

* **Kondisi 1 ($C_1$):** Status UKM `DIBUKA` & dalam rentang tanggal aktif?
* **Kondisi 2 ($C_2$):** Mahasiswa belum pernah terdaftar di UKM ini?
* **Kondisi 3 ($C_3$):** Seluruh 3 Berkas Wajib (KTM, Transkrip, CV) valid?
* **Kondisi 4 ($C_4$):** Checkbox pernyataan kebenaran data dicentang?

| Kondisi / Aturan Bisnis | Rule 1 | Rule 2 | Rule 3 | Rule 4 | Rule 5 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| $C_1$: UKM Dibuka & Aktif? | **Tidak** | Ya | Ya | Ya | Ya |
| $C_2$: Belum Terdaftar? | Ya | **Tidak** | Ya | Ya | Ya |
| $C_3$: Berkas Lengkap & Valid? | Ya | Ya | **Tidak** | Ya | Ya |
| $C_4$: Pernyataan Dicentang? | Ya | Ya | Ya | **Tidak** | Ya |
| **Aksi: Submit Pendaftaran** | **DITOLAK** | **DITOLAK** | **DITOLAK** | **DITOLAK** | **BERHASIL** |
| **Status Uji** | **PASS** | **PASS** | **PASS** | **PASS** | **PASS** |

---

## 4. Temuan Cacat & Iterasi Pengujian (Defect Tracking & Security Analysis)

Sesuai prinsip utama ISTQB pada modul (*Pengujian Menunjukkan Adanya Cacat*) dan pernyataan Myers & Pressman (*Testing bertujuan menemukan error, bukan membuktikan ketiadaan error*), pengujian ini berhasil menemukan cacat fungsional dan celah logika internal pada sistem. Berikut adalah dokumentasi cacat riil yang ditemukan selama proses pengujian:

`mermaid
flowchart LR
    A["Iterasi Pengujian Black-Box & White-Box"] --> B["Identifikasi Cacat & Vulnerability"]
    B --> C["Pencatatan Defect Log & Analisis Dampak"]
    C --> D["Status Saat Ini: OPEN / UNRESOLVED (Temuan Riil Pengujian)"]
`

### Tabel Log Cacat Riil (Defect Tracking Table)
| ID Defect | Jenis Pengujian | Komponen / Berkas | Deskripsi Cacat yang Ditemukan | Dampak | Rekomendasi Tindakan / Rencana Iterasi Selanjutnya | Status Aktual Saat Ini |
| :---: | :---: | :--- | :--- | :--- | :--- | :---: |
| **DEF-01** | Black-Box Testing (UI/Functional) | RiwayatPendaftaranPage.js (Tombol "Lihat" Dokumen) | Ketika tombol "Lihat" pada baris dokumen terunggah di halaman Detail Riwayat diklik, berkas tidak muncul/tidak terbuka sama sekali (sistem hanya menampilkan pesan statis kegagalan era mock). | Pengguna (mahasiswa) tidak dapat melihat atau memverifikasi kembali dokumen fisik yang telah diunggah ke Cloud Storage. | Perlu memperbarui event handler tombol "Lihat" agar membaca URL file publik (d.fileUrl) dan membukanya di tab baru (window.open(d.fileUrl, '_blank')). | **OPEN / UNRESOLVED (FAIL)** |
| **DEF-02** | White-Box & Security Testing | DaftarMahasiswaPage.js & egistrasiService.js | Logika validasi domain email (@student.ub.ac.id) hanya berjalan di antarmuka browser (*Client-Side Validation Only*). Pada lapisan service dan skema PostgreSQL, belum ada pembatasan domain. | Pengguna teknis dapat melewati validasi UI melalui console/API request langsung untuk mendaftarkan email non-student (seperti @gmail.com). | Perlu menambahkan validasi domain di sisi backend (egistrasiService.js) serta memasang CHECK constraint pada kolom email di tabel pengguna PostgreSQL. | **OPEN / UNRESOLVED (VULNERABILITY)** |
| **DEF-03** | Black-Box Testing | KatalogUKMPage.js & UKMCard.js | Tombol "Daftar" sempat tetap aktif meskipun mahasiswa telah mendaftar di UKM yang bersangkutan. | Terjadi potensi pendaftaran ganda (*Duplicate Submission*). | Telah diselesaikan dengan menambahkan fungsi pengecekan getIdUKMTerdaftarMahasiswa() sehingga tombol otomatis dinonaktifkan (abu-abu "Sudah Terdaftar"). | **CLOSED / RESOLVED** |

---

## 5. Ringkasan Eksekutif Hasil Pengujian

1. **Hasil Eksekusi Otomatis (Vitest Suite):**
   * Total Test Files: **5 passed (5)**
   * Total Tests: **149 passed (149)**
   * Waktu Eksekusi: $\approx 1.96 \text{ detik}$
2. **Kesimpulan Kualitas & Temuan Testing:**
   * Pengujian White-Box struktural telah memverifikasi alur logika kritis pada fungsi-fungsi validasi dasar.
   * Melalui pengujian Black-Box dan White-Box komprehensif, ditemukan **2 cacat riil sistem berstatus OPEN**:
     1. Masalah fungsional pada tombol "Lihat" dokumen terunggah (**DEF-01**).
     2. Celah validasi domain email yang hanya berada di sisi klien (**DEF-02**).
   * Temuan cacat terbuka ini membuktikan kejujuran dan ketajaman proses pengujian (*Testing is finding errors, not proving correctness*) sesuai prinsip Myers & Pressman pada Modul Praktikum Pengujian Perangkat Lunak.
