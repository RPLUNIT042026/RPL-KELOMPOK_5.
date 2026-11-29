<div align="center">

<img src="assets/banner-sprint2.svg" alt="Sprint 2 - Pemodelan Sistem UML TANI-SCAN" width="100%">

<br>

![Sprint](https://img.shields.io/badge/SPRINT-2-2ecc71?style=for-the-badge&labelColor=0f3d2b)
![Fase](https://img.shields.io/badge/FASE-PERANCANGAN-f1c40f?style=for-the-badge&labelColor=0f3d2b)
![UML](https://img.shields.io/badge/DIAGRAM-UML-2ecc71?style=for-the-badge&labelColor=0f3d2b)
![Mockup](https://img.shields.io/badge/RENCANA-MOCKUP-f1c40f?style=for-the-badge&labelColor=0f3d2b)

<br>

### Mengumpulkan Pemodelan Sistem: Diagram UML

**TANI-SCAN** · Deteksi Penyakit Tanaman Berbasis AI Melalui Gambar Daun

<br>

<img src="assets/sec/divider.png" width="100%" alt="">

</div>

## ✨ Ringkasan Sprint 2

Pada sprint ini kelompok mengumpulkan seluruh pemodelan sistem **TANI-SCAN** sebagai pegangan pengembangan di Sprint 3.

<table>
<tr>
<td align="center" width="16%"><b>01</b><br>Diagram<br>Konteks</td>
<td align="center" width="16%"><b>02</b><br>Diagram<br>Use Case</td>
<td align="center" width="16%"><b>03</b><br>Diagram<br>Activity</td>
<td align="center" width="16%"><b>04</b><br>Diagram<br>Sequence</td>
<td align="center" width="16%"><b>05</b><br>Diagram<br>Deployment</td>
<td align="center" width="16%"><b>06</b><br>Rencana<br>Mockup</td>
</tr>
</table>

<div align="center"><img src="assets/sec/divider.png" width="100%" alt=""></div>

<br>

<img src="assets/sec/01.png" width="100%" alt="01 Diagram Konteks">

<br>

Diagram konteks menampilkan **TANI-SCAN sebagai satu sistem utuh** dan seluruh aliran data dengan pihak di luar sistem.

<div align="center">
<img src="assets/uml/00-konteks.png" alt="Diagram Konteks TANI-SCAN" width="100%">
</div>

<br>

| Entitas eksternal | Data masuk ke sistem | Data keluar dari sistem |
|-------------------|----------------------|-------------------------|
| 👤 **Pengguna** | Data login, foto daun | Hasil deteksi, saran penanganan, riwayat scan |
| 🛠️ **Admin** | Data penyakit, data penanganan, dataset | Laporan penggunaan, performa model |
| 🌾 **Pakar Pertanian** | Validasi data penyakit dan penanganan | Data penyakit untuk ditinjau |
| 📚 **Dataset PlantVillage** | Citra daun untuk pelatihan model | - |

<div align="center"><img src="assets/sec/divider.png" width="100%" alt=""></div>

<br>

<img src="assets/sec/02.png" width="100%" alt="02 Diagram Use Case">

<br>

Dua aktor memakai sistem: **Pengguna** untuk fitur deteksi, dan **Admin** untuk mengelola data penyakit serta model AI.

<div align="center">
<img src="assets/uml/01-use-case.png" alt="Use Case Diagram TANI-SCAN" width="100%">
</div>

<details>
<summary><b>📝 Spesifikasi use case: Deteksi Penyakit</b></summary>
<br>

| Elemen | Keterangan |
|--------|-----------|
| **Aktor** | Pengguna |
| **Deskripsi** | Pengguna mengunggah foto daun, lalu sistem memprediksi penyakit tanaman |
| **Prakondisi** | Pengguna membuka halaman TANI-SCAN dan memiliki foto daun |
| **Pascakondisi** | Hasil deteksi tampil dan tersimpan di riwayat scan |
| **Alur utama** | 1. Pengguna memilih foto daun<br>2. Sistem memvalidasi format dan ukuran<br>3. Sistem memproses gambar dengan model AI<br>4. Sistem menampilkan penyakit, tingkat keyakinan, dan saran penanganan<br>5. Sistem menyimpan hasil ke riwayat |
| **Alur alternatif** | 2a. Gambar tidak valid: tampil pesan kesalahan dan pengguna diminta unggah ulang<br>4a. Keyakinan rendah: tampil peringatan agar foto diambil ulang dengan lebih jelas |
| **Aturan bisnis** | Format JPG, JPEG, atau PNG dengan ukuran maksimal 5 MB |

</details>

<div align="center"><img src="assets/sec/divider.png" width="100%" alt=""></div>

<br>

<img src="assets/sec/03.png" width="100%" alt="03 Diagram Activity">

<br>

Alur proses deteksi dari membuka halaman sampai hasil tersimpan, termasuk jalur saat gambar tidak valid atau keyakinan model rendah.

<div align="center">
<img src="assets/uml/02-activity.png" alt="Activity Diagram TANI-SCAN" width="55%">
</div>

<div align="center"><img src="assets/sec/divider.png" width="100%" alt=""></div>

<br>

<img src="assets/sec/04.png" width="100%" alt="04 Diagram Sequence">

<br>

Urutan interaksi antara Pengguna, Web Frontend, Backend Flask, Model AI, dan Database saat pengguna melakukan scan daun.

<div align="center">
<img src="assets/uml/03-sequence.png" alt="Sequence Diagram TANI-SCAN" width="100%">
</div>

<div align="center"><img src="assets/sec/divider.png" width="100%" alt=""></div>

<br>

<img src="assets/sec/05.png" width="100%" alt="05 Diagram Deployment">

<br>

Susunan komponen: browser pengguna, server aplikasi, serta penyimpanan database dan gambar.

<div align="center">
<img src="assets/uml/06-deployment.png" alt="Deployment Diagram TANI-SCAN" width="100%">
</div>

<br>

| Komponen | Teknologi | Fungsi |
|----------|-----------|--------|
| Browser | HTML, CSS, JavaScript | Antarmuka untuk pengguna |
| Backend | Python, Flask (REST API) | Menerima gambar dan mengatur alur proses |
| Pra-pemrosesan | Python (Pillow, NumPy) | Mengubah ukuran dan menormalkan gambar |
| Model AI | TensorFlow / Keras | Mengklasifikasikan penyakit daun |
| Database | SQLite atau MySQL | Menyimpan pengguna, penyakit, dan riwayat |
| Penyimpanan gambar | Folder server | Menyimpan foto daun yang diunggah |

<div align="center"><img src="assets/sec/divider.png" width="100%" alt=""></div>

<br>

<img src="assets/sec/06.png" width="100%" alt="06 Rencana Mockup">

<br>

Rancangan awal tampilan aplikasi untuk empat halaman utama. Mockup ini menjadi acuan pembuatan antarmuka di Sprint 3.

<div align="center">
<img src="assets/uml/08-mockup.png" alt="Rencana Mockup TANI-SCAN" width="100%">
</div>

<br>

### 🗂️ Rencana halaman

| ID | Halaman | Tujuan | Elemen utama | Prioritas |
|:--:|---------|--------|--------------|:---------:|
| M-01 | Beranda | Memperkenalkan aplikasi dan mengajak pengguna mulai scan | Hero, tombol "Mulai Scan", kartu fitur, navigasi bawah | 🔴 Tinggi |
| M-02 | Unggah dan Scan | Mengambil atau memilih foto daun | Area unggah, tombol galeri dan kamera, tips foto, tombol analisis | 🔴 Tinggi |
| M-03 | Hasil Deteksi | Menampilkan hasil prediksi | Foto daun, nama penyakit, tingkat keyakinan, saran penanganan | 🔴 Tinggi |
| M-04 | Riwayat Scan | Melihat hasil scan sebelumnya | Kolom cari, daftar riwayat, persentase keyakinan | 🟡 Sedang |
| M-05 | Login dan Registrasi | Masuk ke akun pengguna | Formulir email dan kata sandi | 🟡 Sedang |
| M-06 | Dashboard Admin | Mengelola data penyakit dan penanganan | Tabel data, tombol tambah, ubah, hapus | 🟢 Rendah |

### 🎨 Panduan desain

| Elemen | Pilihan | Keterangan |
|--------|---------|-----------|
| Hijau hutan | ![](https://img.shields.io/badge/%20%20%20%20%20-0f3d2b-0f3d2b?style=flat-square) `#0f3d2b` | Latar utama |
| Hijau daun | ![](https://img.shields.io/badge/%20%20%20%20%20-2f9e63-2f9e63?style=flat-square) `#2f9e63` | Aksen dan elemen aktif |
| Emas | ![](https://img.shields.io/badge/%20%20%20%20%20-e2b84a-e2b84a?style=flat-square) `#e2b84a` | Tombol dan sorotan |
| Krem | ![](https://img.shields.io/badge/%20%20%20%20%20-f3efe2-f3efe2?style=flat-square) `#f3efe2` | Teks utama |
| Tipografi | Poppins | Huruf tebal untuk judul, reguler untuk isi |

**Prinsip desain:** sederhana dan mudah dipakai petani, tombol besar yang mudah ditekan, kontras warna jelas, dan hasil deteksi mudah dibaca sekilas.

### 🧭 Alur navigasi

**Beranda** → **Unggah dan Scan** → **Hasil Deteksi** → **Riwayat Scan**

### 🚀 Langkah berikutnya

- [ ] Review mockup bersama tim dan pembimbing
- [ ] Membuat desain high-fidelity di Figma
- [ ] Menguji prototipe dengan 3 sampai 5 calon pengguna
- [ ] Menerapkan desain menjadi halaman web di Sprint 3

<div align="center"><img src="assets/sec/divider.png" width="100%" alt=""></div>

<br>

<img src="assets/sec/07.png" width="100%" alt="07 Rencana Sprint">

<br>

| ID | Tugas | PJ | Status |
|:--:|-------|:--:|:------:|
| U-01 | Menyusun diagram konteks | Anggota 1 | ✅ |
| U-02 | Membuat use case diagram dan spesifikasinya | Anggota 1 | ✅ |
| U-03 | Membuat activity diagram | Anggota 4 | ✅ |
| U-04 | Membuat sequence diagram | Anggota 3 | 🔄 |
| U-05 | Membuat deployment diagram | Anggota 3 | 🔄 |
| U-06 | Merancang mockup halaman utama | Anggota 4 | 🔄 |
| U-07 | Review dan revisi seluruh diagram bersama tim | Semua | ⬜ |

<sub>✅ Selesai &nbsp;•&nbsp; 🔄 Berjalan &nbsp;•&nbsp; ⬜ Belum dimulai</sub>

**Definisi selesai:**
- [ ] Semua diagram dan mockup tampil benar di GitHub
- [ ] Nama aktor, komponen, dan alur konsisten antar diagram
- [ ] Sudah direview seluruh anggota tim
- [ ] Disetujui pembimbing

<details>
<summary><b>⚙️ Cara membuat ulang diagram</b></summary>
<br>

Semua gambar di folder `assets` dibuat oleh program `tools/generate_uml.py`. Untuk mengubah isi diagram atau teks mockup, edit file tersebut lalu jalankan:

```bash
# kebutuhan: Graphviz, Python 3, paket cairosvg, dan font Poppins
pip install cairosvg
python tools/generate_uml.py
```

</details>

<details>
<summary><b>📎 Diagram tambahan (class, state machine, ERD)</b></summary>
<br>

Diagram pelengkap yang juga dibuat pada sprint ini.

**Class Diagram**
<div align="center"><img src="assets/uml/04-class.png" alt="Class Diagram" width="50%"></div>

**State Machine Diagram**
<div align="center"><img src="assets/uml/05-state.png" alt="State Machine Diagram" width="100%"></div>

**ERD Basis Data**
<div align="center"><img src="assets/uml/07-erd.png" alt="ERD" width="100%"></div>

</details>

<br>

<div align="center">

### 🌾 TANI-SCAN, teknologi untuk petani Indonesia 🇮🇩

<img src="assets/footer-teh.svg" alt="Terima kasih sudah berkunjung" width="100%">

</div>
