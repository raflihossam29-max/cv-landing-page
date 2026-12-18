# Desain Katalog Produk Mogu

**Tujuan:** Merancang tampilan katalog produk kecantikan Mogu yang nyaman dibuka dari HP maupun laptop, tetap serasi dengan halaman CV utama (`index.html`), dan siap menghadapi semua kondisi data.

---

## 1. Rancangan Kartu dan Halaman

### Urutan Informasi di Kartu Produk (dari Paling Penting)
1. **Foto Produk (`thumbnail`):** Diletakkan paling atas dengan rasio 4:3 agar pelanggan langsung mengenali bentuk dan warna produk.
2. **Merek (`brand`) & Kategori (`category`):** Ditampilkan sebagai label kecil di bawah foto supaya pelanggan cepat tahu asal merek produknya.
3. **Nama Produk (`title`):** Dicetak tebal sebagai judul utama kartu agar langsung terbaca saat menggulir layar.
4. **Harga Rupiah & Keterangan *"Harga perkiraan"* (`price`):** Diberi ukuran paling menonjol dengan warna biru utama agar pelanggan langsung menangkap kisaran harga sebelum menekan tombol pesan.
5. **Info Stok (`stock`):** Memberi kepastian ketersediaan barang sebelum menghubungi penjual.
6. **Tombol "Pesan lewat WhatsApp":** Diletakkan paling bawah dengan lebar penuh kartu dan tinggi minimal 46–48 piksel agar mudah ditekan dengan ibu jari di layar HP.

### Letak Pencarian dan Filter
- Diletakkan tepat di atas daftar kartu produk (di bawah bagian pembuka halaman).
- **Di desktop/tablet:** Kotak pencarian nama produk berada di sebelah kiri (lebih lebar) dan dropdown filter merek di sebelah kanan.
- **Di HP:** Keduanya disusun bertumpuk 1 kolom penuh agar label dan kolom ketik tetap lebar serta mudah disentuh.
- Tepat di bawahnya terdapat ringkasan jumlah produk yang sedang tampil (misalnya *"Menampilkan 5 dari 5 produk"*).

### Jumlah Kolom per Ukuran Layar
- **Layar HP (lebar hingga 640px, termasuk 360px):** **1 kolom** — kartu tampil besar, teks tidak terpotong, dan tombol mudah ditekan tanpa geser ke samping.
- **Layar Tablet (lebar hingga 960px, termasuk 768px):** **2 kolom** — memanfaatkan ruang layar sedang tanpa membuat kartu terlalu sempit.
- **Layar Desktop (lebar di atas 960px, termasuk 1280px):** **3 kolom** — seimbang dengan tata letak bagian proyek di halaman CV utama.

### Warna dan Font (Senada dengan `index.html`)
- **Font:** *Plus Jakarta Sans* (ketebalan reguler hingga ekstra tebal untuk judul dan harga) dengan cadangan font sistem agar cepat terbaca di semua perangkat.
- **Mode Terang:**
  - Warna utama / aksen tombol & harga: `#1d4ed8` (biru)
  - Latar lembut / badge merek: `#dbeafe` (biru muda) dengan teks `#1d4ed8`
  - Latar halaman utama & kartu: `#ffffff`
  - Latar bagian pembuka & kotak status: `#f3f6fc`
  - Teks utama: `#0f172a` dan teks pendukung: `#475569`
  - Garis batas kartu: `#e2e8f0` dan garis kolom input: `#78889e`
  - Teks peringatan error: `#b91c1c`
  - Penanda stok habis: latar `#fee2e2` dengan teks `#991b1b`
- **Mode Gelap:**
  - Warna utama / aksen: `#60a5fa` (biru terang)
  - Latar badge merek: `#1e3a8a` dengan teks `#bfdbfe`
  - Latar halaman utama: `#0b1220`
  - Latar bagian pembuka & kartu: `#111a2e`
  - Teks utama: `#e5edf9` dan teks pendukung: `#9fb0c8`
  - Garis batas kartu: `#23314d` dan garis kolom input: `#64748b`
  - Teks peringatan error: `#f87171`
  - Penanda stok habis: latar `#450a0a` dengan teks `#fecaca`

---

## 2. Rancangan Semua Kondisi

| No | Kondisi | Yang Dilihat Pelanggan | Yang Bisa Dilakukan Berikutnya |
| --- | --- | --- | --- |
| 1 | **Produk sedang dimuat** | Kotak status di area katalog bertuliskan *"Produk sedang dimuat..."* dan keterangan *"Mohon tunggu sebentar, kami sedang mengambil daftar produk Mogu."* | Pelanggan cukup menunggu sebentar sampai daftar produk muncul. |
| 2 | **Gagal memuat produk** | Kotak peringatan bertuliskan *"Gagal memuat produk"* dengan penjelasan *"Maaf, produk Mogu gagal dimuat. Periksa koneksi internet Anda lalu coba lagi."* serta tombol **Coba lagi**. | Pelanggan dapat memastikan koneksi internetnya aktif lalu menekan tombol **Coba lagi** tanpa perlu me-refresh seluruh browser. |
| 3 | **Hasil pencarian atau filter kosong** | Kotak informasi bertuliskan *"Produk tidak ditemukan"* dan keterangan *"Coba ubah kata kunci pencarian atau pilih merek lainnya."* beserta tombol **Tampilkan semua produk**. | Pelanggan bisa mengganti kata kunci, mengganti pilihan merek, atau langsung menekan tombol **Tampilkan semua produk** untuk melihat seluruh katalog lagi. |
| 4 | **Stok habis** | Pada kartu produk tersebut muncul label merah lembut bertuliskan **Stok habis** sebagai pengganti angka jumlah stok yang tersedia. | Pelanggan tetap bisa menekan tombol **Pesan lewat WhatsApp** untuk menanyakan jadwal stok tersedia kembali ke penjual. |
| 5 | **Foto produk tidak muncul** | Area foto di bagian atas kartu tidak rusak atau menampilkan ikon pecah, melainkan kotak rapi bertuliskan *"Foto produk belum tersedia"*. | Pelanggan tetap dapat membaca merek, nama produk, harga Rupiah, stok, serta memesan atau menanyakan foto produk lewat tombol WhatsApp. |
