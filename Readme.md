<div align="center">

# ChromaSnap

**Tiru nuansa warna (color grading) foto dan video dari referensi favoritmu dalam hitungan detik — 100% lokal di Windows.**

[![Download Latest](https://img.shields.io/github/v/release/Rikito28/Chromasnap-app?label=Download%20Windows&style=for-the-badge&color=2563EB)](https://github.com/Rikito28/Chromasnap-app/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20(64--bit)-0078D6?style=for-the-badge&logo=windows)](https://github.com/Rikito28/Chromasnap-app/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/Rikito28/Chromasnap-app/total?style=for-the-badge&color=10B981)](https://github.com/Rikito28/Chromasnap-app/releases)
[![License](https://img.shields.io/badge/License-Proprietary-6B7280?style=for-the-badge)](LICENSE)

<br />

<img src="docs/screenshots/hero-editor.png" alt="ChromaSnap Main Editor — Before/After Split View" width="100%" />

</div>

---

## Tentang ChromaSnap

**ChromaSnap** adalah aplikasi desktop ringan untuk Windows yang membantu kreator konten, fotografer, dan editor menyamakan warna (*color grading*) foto maupun video hanya dari satu tautan video referensi (TikTok, YouTube, Instagram) atau file lokal.

Seluruh proses ekstraksi warna, pratinjau, hingga ekspor berjalan **100% offline di PC kamu**—tanpa unggah file berukuran besar ke server luar dan tanpa ketergantungan internet saat mengedit.

---

## Fitur Utama

### Gratis (Free Tier)
* **Ekstraksi Warna Instan:** Tempel tautan video TikTok, YouTube, Instagram, atau unggah gambar/video lokal untuk langsung mengekstrak profil warna 3D LUT.
* **Pratinjau Real-Time 60fps:** Didukung WebGL2 lokal dengan garis perbandingan **Before/After** (belah vertikal kiri-kanan, belah horizontal atas-bawah untuk video 9:16, serta **Hold-to-Compare** dengan menahan tombol `\` atau klik-tahan kanvas).
* **Perlindungan Warna Kulit (*Skin Tone Protection*):** Menjaga rona wajah subjek tetap natural meski memakai referensi warna ekstrem.
* **Penyesuaian Presisi:** Atur Intensitas LUT, Exposure, Contrast, Saturation, Temperature, dan Tint lengkap dengan **Undo/Redo** (`Ctrl+Z` / `Ctrl+Y`) serta *double-click* untuk reset per slider.
* **Ekspor Tajam Hingga 4K:** Mendukung ekspor foto (JPEG/PNG) dan video (H.264/HEVC) hingga resolusi **4K** mengikuti resolusi asli media (*Native Resolution Cap*).

### Paket Pro *(Tersedia Mulai Versi v1.1+)*
* **Trim & Speed Control:** Potong durasi video dan atur kecepatan (0.25x – 4x) dengan sinkronisasi audio otomatis.
* **Library LUT Kustom & Ekspor `.cube`:** Simpan profil warna tanpa batas dan ekspor ke format `.cube` standar untuk dipakai di Premiere Pro, DaVinci Resolve, atau CapCut.
* **Batch Grading & Export:** Terapkan satu profil warna ke puluhan foto dan video sekaligus dalam satu antrean.
* **Lightweight Shader Masking:** Masking warna selektif (Luma Range, HSL Range, Radial, dan Linear Gradient) secara *real-time*.
* **Uji Coba Gratis 3 Hari:** Pengguna baru dapat mengaktifkan masa percobaan Pro 3 hari (1x pakai) kapan saja langsung dari menu aktivasi di dalam aplikasi menggunakan kode `CSNP-TRIAL-3D`.

---

## Tangkapan Layar

| Panel Referensi & Ekstraksi Warna | Modal Ekspor Adaptif |
| :---: | :---: |
| <img src="docs/screenshots/reference-panel.png" alt="Panel Referensi ChromaSnap" width="100%" /> | <img src="docs/screenshots/export-modal.png" alt="Modal Ekspor ChromaSnap" width="100%" /> |

---

## Cara Unduh & Instalasi

1. Buka halaman **[Releases Terbaru](https://github.com/Rikito28/Chromasnap-app/releases/latest)**.
2. Pada bagian **Assets**, unduh file installer **`ChromaSnap_<versi>_x64-setup.exe`**.
3. Klik ganda file installer dan ikuti petunjuk hingga selesai.

### Catatan Peringatan Windows SmartScreen
Karena ChromaSnap dirilis secara independen tanpa sertifikat *code signing* berbayar, Windows mungkin menampilkan layar biru **"Windows protected your PC"** saat pertama kali membuka installer.

* Klik **More info** → lalu klik **Run anyway** untuk melanjutkan instalasi.
* Kamu dapat memverifikasi keaslian file installer sebelum memasangnya menggunakan nilai hash pada file `SHA256SUMS.txt` di setiap halaman rilis lewat PowerShell:
  ```powershell
  Get-FileHash .\ChromaSnap_1.0.0_x64-setup.exe -Algorithm SHA256
  ```

---

## Spesifikasi Sistem

| Komponen | Minimum | Rekomendasi |
| :--- | :--- | :--- |
| **Sistem Operasi** | Windows 10 (64-bit) | Windows 10 / 11 (64-bit) |
| **Prosesor** | Intel Core i3 / AMD Ryzen 3 | Intel Core i5 / AMD Ryzen 5 atau lebih tinggi |
| **RAM** | 8 GB | 16 GB (disarankan untuk video 4K) |
| **Grafis (GPU)** | GPU dengan dukungan WebGL2 | GPU Diskrit (NVIDIA / AMD) untuk percepatan ekspor |
| **Ruang Penyimpanan** | 500 MB ruang kosong | 2 GB+ ruang kosong untuk file video sementara |

---

## Bantuan, Laporan Bug & Berlangganan

* **Laporkan Bug / Saran Fitur:** Buat tiket baru di tab **[Issues](https://github.com/Rikito28/Chromasnap-app/issues)**.
* **Pertanyaan & Aktivasi ChromaSnap Pro:**
  * TikTok: [@username_tiktok](https://www.tiktok.com/@username_tiktok)
  * Facebook: [Nama Halaman/Akun](https://www.facebook.com/username_facebook)
  * Email: `email_resmi@domain.com`

---

## Lisensi

Hak Cipta © 2026 **Rikito28**. Seluruh hak cipta dilindungi.  
ChromaSnap didistribusikan sebagai perangkat lunak tertutup (*proprietary*). Lihat file [LICENSE](LICENSE) untuk ketentuan penggunaan lengkap serta atribusi komponen pihak ketiga.