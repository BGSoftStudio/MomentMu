# 📸 MomentMu

**MomentMu** adalah aplikasi desktop ringan untuk Windows yang membantu merapikan dan mengelompokkan ribuan koleksi foto maupun video secara otomatis ke dalam folder berdasarkan tanggal pengambilan aslinya.

Dirancang untuk kecepatan, akurasi, dan keamanan kualitas file—MomentMu membaca informasi metadata langsung dari file tanpa melakukan kompresi ulang sedikit pun.

---

## ✨ Fitur Utama

* **Pengelompokan Berbasis Metadata Akurat:** Membaca tanggal pengambilan asli dari data EXIF (foto) dan QuickTime/Metadata (video) secara presisi.
* **Kualitas File 100% Asli:** Proses pemindaian dan pemindahan/penyalinan dilakukan secara murni tanpa mengubah resolusi, ukuran, maupun kompresi file.
* **Dukungan Multi-Format:** Mendukung format foto populer (`.jpg`, `.jpeg`, `.heic`) serta format video (`.mp4`, `.mov`).
* **Performa Cepat & Ringan:** Menggunakan pemrosesan *multi-threading* untuk memindai ribuan file dengan lancar serta *caching* pratinjau (*thumbnail*) agar antarmuka tetap responsif.
* **Format Folder Fleksibel:** Pilihan penamaan folder hasil pengelompokan dalam format standar internasional (`YYYY-MM-DD`) maupun format tanggal Indonesia.
* **Pengaturan Tersimpan Otomatis:** Preferensi pengguna (seperti dukungan video dan format tanggal) tersimpan secara otomatis untuk penggunaan berikutnya.

---

## 💻 Instalasi (Pengguna Windows)

Tidak perlu menginstal Python atau pustaka tambahan apa pun untuk menggunakan aplikasi ini:

1. Buka halaman **[Releases](../../releases)** di repositori ini.
2. Unduh file **`MomentMu_Setup_v1.0.exe`**.
3. Jalankan *installer* dan ikuti petunjuk pemasangan hingga selesai.
4. Buka **MomentMu** melalui pintasan di Desktop atau Start Menu.

---

## 🛠️ Menjalankan dari Kode Sumber (Untuk Developer)

Jika ingin menjalankan atau mengembangkan proyek ini langsung dari kode sumber:

1. **Clone repositori ini:**
   ```bash
   git clone [https://github.com/username-kamu/MomentMu.git](https://github.com/username-kamu/MomentMu.git)
   cd MomentMu
