# Sprint 2 – Pemodelan Sistem (UML)

> **Catatan:** Diagram di bawah memakai contoh sistem generik ("Sistem Informasi") dengan aktor **Pengguna** dan **Admin**. Ganti nama aktor, use case, dan alur sesuai proyekmu. Semua diagram memakai Mermaid sehingga otomatis tampil di GitHub.

## Informasi Sprint

| Item | Isi |
|---|---|
| Sprint | 2 |
| Tujuan | Mengumpulkan pemodelan sistem (UML) |
| Periode | `isi tanggal mulai` – `isi tanggal selesai` |
| Tim | `isi nama anggota` |

## Daftar Tugas

- [x] Diagram Konteks
- [x] Diagram Use Case
- [x] Diagram Activity
- [x] Diagram Sequence
- [x] Diagram Deployment
- [x] Rencana Mockup

---

## 1. Diagram Konteks

Menggambarkan sistem sebagai satu kesatuan dan interaksinya dengan entitas eksternal.

```mermaid
flowchart LR
    P[Pengguna]
    A[Admin]
    S((Sistem Informasi))

    P -- "Data login, data input, permintaan layanan" --> S
    S -- "Hasil proses, notifikasi, laporan" --> P
    A -- "Data master, kelola pengguna" --> S
    S -- "Rekap data, laporan, log aktivitas" --> A
```

## 2. Diagram Use Case

Menggambarkan fungsi sistem dari sudut pandang aktor.

```mermaid
flowchart LR
    P([Pengguna])
    A([Admin])

    subgraph Sistem["Sistem Informasi"]
        UC1(Login)
        UC2(Registrasi Akun)
        UC3(Mengelola Data Pribadi)
        UC4(Mengajukan Permintaan)
        UC5(Melihat Riwayat)
        UC6(Mengelola Data Pengguna)
        UC7(Memverifikasi Permintaan)
        UC8(Melihat Laporan)
    end

    P --- UC1
    P --- UC2
    P --- UC3
    P --- UC4
    P --- UC5
    A --- UC1
    A --- UC6
    A --- UC7
    A --- UC8
    UC4 -. "include" .-> UC1
    UC7 -. "include" .-> UC1
```

### Deskripsi Singkat Use Case

| ID | Use Case | Aktor | Deskripsi |
|---|---|---|---|
| UC1 | Login | Pengguna, Admin | Masuk ke sistem dengan akun terdaftar |
| UC2 | Registrasi Akun | Pengguna | Membuat akun baru |
| UC3 | Mengelola Data Pribadi | Pengguna | Mengubah profil dan kata sandi |
| UC4 | Mengajukan Permintaan | Pengguna | Mengisi dan mengirim permintaan |
| UC5 | Melihat Riwayat | Pengguna | Melihat status dan riwayat permintaan |
| UC6 | Mengelola Data Pengguna | Admin | Tambah, ubah, hapus pengguna |
| UC7 | Memverifikasi Permintaan | Admin | Menyetujui atau menolak permintaan |
| UC8 | Melihat Laporan | Admin | Melihat rekap data |

## 3. Diagram Activity

Contoh alur: **Pengguna mengajukan permintaan**.

```mermaid
flowchart TD
    Start([Mulai]) --> L[Pengguna membuka halaman login]
    L --> I[Input username dan password]
    I --> V{Kredensial valid?}
    V -- Tidak --> E[Tampilkan pesan error]
    E --> I
    V -- Ya --> D[Tampilkan dashboard]
    D --> F[Buka form permintaan]
    F --> IF[Isi data permintaan]
    IF --> VD{Data lengkap?}
    VD -- Tidak --> W[Tampilkan peringatan]
    W --> IF
    VD -- Ya --> SV[Sistem menyimpan permintaan]
    SV --> N[Tampilkan notifikasi berhasil]
    N --> End([Selesai])
```

## 4. Diagram Sequence

Contoh interaksi: **Pengguna mengajukan permintaan dan Admin memverifikasi**.

```mermaid
sequenceDiagram
    actor P as Pengguna
    participant UI as Antarmuka (Frontend)
    participant API as Server (Backend)
    participant DB as Database
    actor A as Admin

    P->>UI: Isi form permintaan
    UI->>API: POST /permintaan
    API->>API: Validasi data
    API->>DB: INSERT permintaan (status: menunggu)
    DB-->>API: Data tersimpan
    API-->>UI: Respons sukses
    UI-->>P: Tampilkan notifikasi berhasil

    A->>UI: Buka daftar permintaan
    UI->>API: GET /permintaan
    API->>DB: SELECT permintaan
    DB-->>API: Daftar permintaan
    API-->>UI: Data permintaan
    A->>UI: Setujui / tolak permintaan
    UI->>API: PUT /permintaan/{id}
    API->>DB: UPDATE status
    DB-->>API: Berhasil
    API-->>UI: Respons sukses
    UI-->>A: Status diperbarui
```

## 5. Diagram Deployment

Menggambarkan penempatan komponen sistem pada infrastruktur.

```mermaid
flowchart LR
    subgraph Client["Perangkat Pengguna"]
        B[Web Browser]
    end

    subgraph Server["Server Aplikasi"]
        WS[Web Server]
        APP[Aplikasi Backend]
    end

    subgraph DBS["Server Database"]
        DB[(Database)]
    end

    B -- "HTTPS" --> WS
    WS --> APP
    APP -- "TCP/IP" --> DB
```

## 6. Rencana Mockup

| No | Halaman | Aktor | Komponen Utama | Terkait Use Case | Status |
|---|---|---|---|---|---|
| 1 | Login | Pengguna, Admin | Input username, password, tombol masuk | UC1 | Direncanakan |
| 2 | Registrasi | Pengguna | Form data diri, tombol daftar | UC2 | Direncanakan |
| 3 | Dashboard | Pengguna, Admin | Menu navigasi, ringkasan data | – | Direncanakan |
| 4 | Profil | Pengguna | Form profil, ubah kata sandi | UC3 | Direncanakan |
| 5 | Form Permintaan | Pengguna | Form input, tombol kirim | UC4 | Direncanakan |
| 6 | Riwayat | Pengguna | Tabel riwayat, filter status | UC5 | Direncanakan |
| 7 | Kelola Pengguna | Admin | Tabel pengguna, tambah/ubah/hapus | UC6 | Direncanakan |
| 8 | Verifikasi | Admin | Daftar permintaan, tombol setuju/tolak | UC7 | Direncanakan |
| 9 | Laporan | Admin | Grafik, tabel rekap, ekspor | UC8 | Direncanakan |

**Tools mockup:** `Figma / Balsamiq / draw.io` (pilih salah satu)
**Tautan desain:** `isi link Figma jika sudah ada`

---

## Catatan Review

- [ ] Diagram sudah sesuai dengan kebutuhan yang dibuat di Sprint 1
- [ ] Nama aktor dan use case konsisten di semua diagram
- [ ] Sudah direview oleh anggota tim / dosen pembimbing
