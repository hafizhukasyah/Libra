# 📚 LIBRA – Sistem Informasi Perpustakaan Digital

**LIBRA (Library Information System)** merupakan aplikasi berbasis web yang dirancang untuk membantu pengelolaan perpustakaan digital. Sistem ini menyediakan fitur pengelolaan katalog buku, peminjaman, daftar favorit, riwayat transaksi, serta pengumuman perpustakaan.

LIBRA memiliki dua hak akses pengguna, yaitu **User** dan **Admin**, dengan fungsi dan kewenangan yang berbeda.

---

## 1. ✨ Fitur Sistem

### 👤 User
- Login dan logout.
- Melihat dan mencari katalog buku.
- Melakukan peminjaman buku.
- Menambahkan dan menghapus buku dari daftar favorit.
- Melihat riwayat peminjaman.
- Melihat pengumuman perpustakaan.

### 🛠️ Admin
- Melihat dashboard statistik.
- Mengelola data buku (tambah, edit, dan hapus).
- Mengelola kategori buku dan data pengguna.
- Mengelola transaksi peminjaman dan pengembalian.
- Membuat dan mengelola pengumuman.

---

## 2. 🧪 Hasil Pengujian

Pengujian sistem dilakukan menggunakan metode **Black-Box Testing**, yang mencakup Functional Testing dan Validation Testing.

### Ringkasan Hasil Pengujian

| Hasil Pengujian | Jumlah | Persentase |
|:---:|:---:|:---:|
| ✅ Pass | 23 | 92% |
| ❌ Fail | 2 | 8% |
| **Total** | **25** | **100%** |

### 🐞 Bug yang Ditemukan

Berikut merupakan daftar bug yang ditemukan selama proses pengujian:

| ID Bug | Deskripsi Bug | Test Case |
|:---:|---|:---:|
| BUG-01 | Form Edit Buku belum menyediakan input untuk mengubah stok buku. | TC-19 |
| BUG-02 | Kategori belum terintegrasi dengan form Tambah/Edit Buku. | TC-21 |

**Catatan Pengujian:**
- TC-11 (stok habis) berstatus Pass, tetapi belum tervalidasi secara nyata karena tidak tersedia buku dengan stok 0 saat pengujian.
- BUG-01 dan BUG-02 masih belum diperbaiki berdasarkan dokumentasi hasil pengujian.

---

## 3. 🗄️ Struktur Data

LIBRA memiliki **6 entitas utama** yang digunakan untuk mendukung proses pengelolaan data perpustakaan.

### Entitas dan Atribut Utama

| No. | Entitas | Atribut Utama |
|:---:|---|---|
| 1 | Users | `id`, `email`, `password`, `role`, `nama/detail` |
| 2 | Books | `id`, `judul`, `penulis`, `kategori`, `stok` |
| 3 | Categories | `id`, `nama_kategori` |
| 4 | Borrowings | `id`, `user_id`, `book_id`, `status`, `tanggal_pinjam`, `tanggal_kembali` |
| 5 | Favorites | `id`, `user_id`, `book_id` |
| 6 | Announcements | `id`, `judul`, `isi`, `created_at` |

### Relasi Antar Entitas

Hubungan antarentitas dalam database LIBRA adalah sebagai berikut:

- **Users (1:N) Borrowings**  
  Satu pengguna dapat memiliki banyak transaksi peminjaman.

- **Books (1:N) Borrowings**  
  Satu buku dapat tercatat dalam banyak transaksi peminjaman.

- **Users (N:N) Books melalui Favorites**  
  Satu pengguna dapat memiliki banyak buku favorit, dan satu buku dapat menjadi favorit banyak pengguna.

- **Categories (1:N) Books**  
  Satu kategori dapat memiliki banyak buku.

> **Catatan:** Relasi Categories dengan Books belum terintegrasi pada form pengelolaan buku. Hal ini tercatat sebagai BUG-02 dalam hasil pengujian.

---

## 4. 🎓 Informasi Akademik

| Keterangan | Detail |
|---|---|
| **Mata Kuliah** | Software Testing dan Quality Assurance |
| **Program Studi** | D3 Teknologi Informasi |
| **Universitas** | Universitas Muhammadiyah Magelang (UNIMMA) |
| **Nama Proyek** | LIBRA – Sistem Informasi Perpustakaan Digital |

---

**LIBRA – Digital Library Information System**  
*Dikembangkan sebagai proyek pembelajaran mata kuliah Software Testing dan Quality Assurance.*
