# Portofolio — Heryanda Aqshadiova

**Environmental Engineer (ITS, Cum Laude)** · Perizinan & Automasi Lingkungan · Website & Konten UMKM

📄 Versi PDF:
- [Portofolio Perizinan & Automasi](pdf/Portofolio_Perizinan_dan_Automasi_Heryanda_2026.pdf)
- [Portofolio Jasa Digital UMKM](pdf/Portofolio_Jasa_Digital_UMKM_Heryanda_2026.pdf)

---

## 1. Automasi Input Festronik & SPEED

Input manifest limbah B3 ke portal pemerintah dulu dikerjakan satu per satu: cek spreadsheet, cari nomor manifest, ketik ulang tanggal dan jumlah, klik konfirmasi. Saya membangun (dengan bantuan AI) workflow yang mengerjakan semua langkah itu secara otomatis.

| Sebelum — manual | Sesudah — otomatis |
|---|---|
| ![Sebelum](images/automasi/sebelum-manual.jpg) | ![Sesudah](images/automasi/sesudah-4-workflow.jpg) |
| Satu pekerjaan dalam satu waktu | 4 workflow berjalan paralel di 4 browser |

**Cara kerja:** data disiapkan di Google Sheets → workflow membaca baris yang dipilih → login otomatis (sesi tersimpan) → isi form & konfirmasi → status tiap baris ditulis kembali ke spreadsheet + log.

**Hasil:**
- **7.900+** dokumen festronik diproses sejak Juni 2026
- **~96%** berhasil; sisanya ditandai otomatis untuk dicek manual
- ±150 dokumen: dari **1 hari kerja → ±3 jam**
- 4 tahap (set moda, submit, penyerahan, penyimpanan) berjalan bersamaan

**Teknologi:** Python · Playwright · Google Sheets API. Kredensial disimpan terpisah dari kode.

> Kode sumber tidak dipublikasikan karena berisi alur kerja internal perusahaan. Video demo sebelum–sesudah tersedia atas permintaan.

---

## 2. Dokumen & Perizinan Lingkungan

| Proyek | Kategori | Periode |
|---|---|---|
| Perizinan fasilitas pengumpul limbah B3 — Rintek, Pertek LB3, UKL-UPL, SLO, PKKPR, izin angkut | Perizinan | 2025 – kini |
| Pertek pemanfaatan air limbah — rumah sakit di Mojokerto, **disetujui setelah rapat teknis** | Dokumen | 2025 |
| Desain IPAL domestik — RS Muhammadiyah Sekapuk (perhitungan, pemilihan unit, gambar AutoCAD) | Desain | 2025 |
| Verifikasi data PROPER 5 aspek — PT Pertamina Patra Niaga | Data | Jul – Des 2025 |
| Migrasi data & dashboard ESG 9 region — PT Pertamina Patra Niaga | Data | Jun – Jul 2026 |

---

## 3. Gambar Teknik (AutoCAD 2D & ArcGIS)

Proyek desain akademik di Teknik Lingkungan ITS.

| | | |
|---|---|---|
| ![Clarifier](images/gambar-teknik/clarifier.jpg) | ![SBR](images/gambar-teknik/ipal_sbr.jpg) | ![Layout IPAL](images/gambar-teknik/ipal_layout.jpg) |
| Clarifier (bak pengendap) | Sequencing Batch Reactor | Layout IPAL domestik |
| ![IPAM](images/gambar-teknik/ipam.jpg) | ![TPA](images/gambar-teknik/tpa_lay.jpg) | ![Drainase](images/gambar-teknik/dr_sal.jpg) |
| Instalasi pengolahan air minum | TPA sanitary landfill | Peta catchment drainase |

---

## 4. Website & Konten UMKM

### Klien — Website Pangkas Rambut Tjukuran (online)

Barbershop di Curug Kulon, Tangerang. Landing page satu halaman bernuansa hitam-emas: harga Rp30 ribu di headline, masalah → solusi, ulasan Google Maps, lokasi & jam buka, FAQ, dan tombol WhatsApp dengan pesan siap kirim.

🔗 **[tjukuran.vercel.app](https://tjukuran.vercel.app)**

| Desktop | HP |
|---|---|
| ![Tjukuran desktop](images/umkm/website-tjukuran-desktop.jpg) | <img src="images/umkm/website-tjukuran-mobile.jpg" width="260"> |

### Proyek konsep — Website Toko Kue Custom

Toko kue custom (rating 4,9, 260+ ulasan) yang pesanannya masih lewat chat. Contoh website pemesanan: pilih jenis kue, upload referensi desain, booking tanggal & jam ambil, pilih QRIS / VA / e-wallet, dan ringkasan pesanan otomatis. Demo untuk calon klien — pembayaran belum aktif, nama & logo disamarkan.

| Beranda | Form pesanan | HP |
|---|---|---|
| ![Kue beranda](images/umkm/website-kue-desktop.jpg) | ![Kue order](images/umkm/website-kue-order.jpg) | <img src="images/umkm/website-kue-mobile.jpg" width="200"> |

### Proyek konsep lainnya

Dikerjakan mandiri untuk membangun portofolio — **bukan proyek klien**. Nama, logo, dan kontak usaha disamarkan.

**Carousel Instagram "Paket Sehat"** — 5 slide dari hook sampai ajakan booking.

| | | | | |
|---|---|---|---|---|
| ![1](images/umkm/carousel-1.jpg) | ![2](images/umkm/carousel-2.jpg) | ![3](images/umkm/carousel-3.jpg) | ![4](images/umkm/carousel-4.jpg) | ![5](images/umkm/carousel-5.jpg) |

**Demo bot WhatsApp** — simulasi balasan otomatis untuk info paket, biaya, jadwal, dan pendaftaran 24 jam.

<img src="images/umkm/demo-bot-wa.jpg" width="260">

---

## Kontak

- Email: heryandadio@gmail.com
- WhatsApp: +62 823-3348-6646
- LinkedIn: [linkedin.com/in/aqshadiova](https://www.linkedin.com/in/aqshadiova)
