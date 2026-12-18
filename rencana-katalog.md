# Rencana Katalog Produk Mogu

**Usaha:** Mogu (Produk Kecantikan / Beauty)  
**Target Pelanggan:** Pembeli produk kecantikan yang umumnya membuka katalog lewat HP dan mencari produk berdasarkan nama, merek, serta harga.  
**File Katalog:** `katalog.html` (1 file HTML, sumber data dari DummyJSON kategori `beauty`).

---

## 1. Masalah Pelanggan
Pelanggan kesulitan membandingkan produk kecantikan Mogu dan lama menunggu balasan karena penjual masih mengirim foto serta informasi produk satu per satu lewat WhatsApp.

---

## 2. Fitur dan Alasan Tiap Fitur

| Fitur | Alasan |
| --- | --- |
| **Daftar Produk (`thumbnail`, nama, merek, kategori, harga, stok)** | Pelanggan bisa langsung melihat semua pilihan produk dalam satu halaman yang rapi tanpa perlu bertanya satu per satu di chat. |
| **Pencarian Nama Produk** | Memudahkan pelanggan menemukan barang yang sudah diincar (misalnya *Lipstick* atau *Mascara*) hanya dengan mengetik sebagian nama. |
| **Filter Merek** | Karena produk Mogu fokus pada satu kategori (*beauty*), filter merek membantu pelanggan menyaring produk berdasarkan merek favoritnya, dan bisa dipakai bersamaan dengan pencarian nama. |
| **Tombol "Pesan lewat WhatsApp"** | Menghubungkan pelanggan langsung ke WhatsApp penjual dengan isi pesan otomatis berisi nama produk yang dipilih, tanpa perlu keranjang, login, atau sistem pembayaran. |
| **Keputusan Bisnis: Harga dalam Rupiah Perkiraan** | Mengubah harga dolar dari API menjadi Rupiah dengan kurs contoh Rp16.000 agar pelanggan di Indonesia langsung paham kisaran harganya tanpa menghitung manual. |

*(Sesuai batasan proyek pemula dalam 1 file HTML, katalog ini tidak memakai login, keranjang belanja, maupun pembayaran online.)*

---

## 3. Urutan Pengerjaan (Satu Fitur per Langkah)

1. **Baca dan pahami data API:** Memeriksa field yang tersedia dari DummyJSON kategori `beauty`.
2. **Tampilkan daftar produk:** Mengambil data produk dari API lalu menampilkannya sebagai kartu produk lengkap dengan status loading dan pesan error jika gagal.
3. **Tambahkan pencarian dan filter merek:** Menyaring produk yang sudah diambil berdasarkan kata kunci nama dan pilihan merek, dengan pesan ramah jika hasil kosong.
4. **Sesuaikan identitas Mogu dan harga Rupiah:** Mengganti judul serta kalimat pembuka untuk pelanggan Mogu, lalu mengonversi harga ke format Rupiah tanpa desimal disertai keterangan *"Harga perkiraan"*.
5. **Tambahkan tombol pesan WhatsApp:** Memasang tombol di setiap kartu yang membuka WhatsApp dengan teks pesanan otomatis sesuai nama produk.
6. **Sambungkan ke halaman CV (`index.html`):** Menambahkan kartu proyek katalog di halaman CV utama dan tautan kembali ke CV di header katalog.
7. **Uji fitur dan tampilan HP:** Memastikan tidak ada error, alur pencarian/filter berjalan, dan tata letak nyaman dibuka dari layar HP.

---

## 4. Pemetaan Data API (`https://dummyjson.com/products/category/beauty`)

| Kebutuhan User | Nama Field di API | Tipe Data | Contoh Isi | Bisa Kosong? |
| --- | --- | --- | --- | --- |
| Foto produk | `thumbnail` | Teks (URL gambar) | `https://cdn.dummyjson.com/product-images/beauty/essence-mascara-lash-princess/thumbnail.webp` | Ya (perlu tampilan pengganti jika gambar gagal dimuat) |
| Nama produk | `title` | Teks | `Essence Mascara Lash Princess` | Tidak |
| Merek produk | `brand` | Teks | `Essence` | Ya (ditangani sebagai *"Tanpa Merek"*) |
| Kategori produk | `category` | Teks | `beauty` | Tidak |
| Harga produk | `price` | Angka (USD) | `9.99` | Tidak |
| Ketersediaan stok | `stock` | Angka | `99` | Ya (jika `0` berarti stok habis) |

---

## 5. Tiga Pilihan Keputusan Bisnis

### Pilihan 1: Mengubah Harga ke Rupiah Perkiraan *(Dipilih)*
- **Deskripsi:** Mengonversi harga dolar dari API menggunakan satu konstanta kurs (Rp16.000) dan menampilkan label *"Harga perkiraan"* dalam format Rupiah tanpa desimal.
- **Kelebihan:** Pelanggan Indonesia langsung mengerti perkiraan biaya yang harus disiapkan sehingga lebih cepat memutuskan untuk memesan.
- **Kekurangan:** Jika kurs berubah atau harga asli toko berbeda dari harga contoh API, harga di layar bisa sedikit berbeda saat dikonfirmasi di WhatsApp.

### Pilihan 2: Tetap Menampilkan Produk yang Stoknya Habis (`stock = 0`)
- **Deskripsi:** Produk dengan stok nol tetap muncul di katalog dengan penanda *"Stok habis"* dan tombol WhatsApp untuk menanyakan kapan tersedia lagi.
- **Kelebihan:** Pelanggan tahu toko sebenarnya menjual produk tersebut dan bisa minta dikabari saat stok masuk kembali.
- **Kekurangan:** Pelanggan bisa merasa kecewa jika banyak produk yang dilihat ternyata sedang tidak bisa langsung dibeli.

### Pilihan 3: Menyembunyikan Produk yang Stoknya Habis
- **Deskripsi:** Produk dengan stok nol tidak ditampilkan di halaman katalog.
- **Kelebihan:** Semua produk yang dilihat pelanggan di layar dipastikan siap dipesan saat itu juga.
- **Kekurangan:** Penjual kehilangan peluang mengetahui produk mana yang sebenarnya banyak dicari pelanggan saat stok sedang kosong.
