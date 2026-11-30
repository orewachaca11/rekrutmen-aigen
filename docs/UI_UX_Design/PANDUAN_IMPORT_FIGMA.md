# 🎨 Panduan Lengkap Import Desain UI/UX ke Figma
**Sistem Pendukung Keputusan Rekrutmen Karyawan Bootcamp IT - PT. Aigen Global Teknologi**

Dokumen ini berisi instruksi praktis untuk membuka, meninjau, dan mengimpor file desain antarmuka (HTML/Tailwind CSS) ke dalam **Figma** agar menjadi elemen desain mentah (Frame, Vector, Auto-Layout, Text) yang 100% editable.

---

## 📂 Daftar File Desain yang Tersedia

1. **`index.html`** &rarr; Master Prototype Hub & Interactive Switcher (Bisa gonta-ganti layar langsung dalam 1 kanvas).
2. **`01_login.html`** &rarr; Halaman Autentikasi Login Multi-Role (Admin & Tim Penguji Teknis).
3. **`02_dashboard_admin.html`** &rarr; Dashboard Utama Eksekutif Administrator (HRD) dengan KPI Cards, Live Top Ranking, dan statistik gender.
4. **`03_data_peserta.html`** &rarr; Manajemen Data 30 Peserta Bootcamp, filter divisi, pencarian, dan status verifikasi berkas.
5. **`04_penilaian_penguji.html`** &rarr; Formulir Penilaian Uji Kompetensi Teknis (Sisi Penguji Teknis) dengan 7 kriteria terbobot dan slider interaktif.
6. **`05_hasil_ranking_saw.html`** &rarr; Hasil Akhir Evaluasi Normalisasi & Perankingan SAW (Formula preferensi $V_i$, passing grade $V \ge 0.7000$, kuota 10 orang).

---

## 🚀 Cara 1: Review Desain Sendiri di Laptop (Sebelum Dikirim ke Teman)

1. Buka folder ini di File Explorer laptop lu:
   `C:\Users\user\Downloads\Diagra Raden\UI_UX_Figma_Design_PT_Aigen`
2. **Double-click file `index.html`**.
3. File akan langsung terbuka di browser (Chrome / Edge).
4. Lu bisa klik tombol di bagian atas untuk beralih antar layar:
   - Cek tombol-tombolnya.
   - Cek apakah warnanya sudah sesuai brand PT Aigen (Navy Blue, Emerald Green, Slate).
   - Pastikan data pelamar (Irfan Kusuma, Dewi Lestari, Budi Santoso) dan 7 kriteria SAW sudah pas.

---

## 🎯 Cara 2: Import ke Figma Jadi Master File (.fig) Anti Gagal

Temen lu (atau lu) bisa mengubah file HTML ini menjadi layer Figma asli dalam 3 langkah mudah:

### Langkah 1: Buka Figma & Jalankan Plugin "html.to.design"
1. Buka aplikasi **Figma** (bisa lewat browser di [figma.com](https://figma.com) atau Figma Desktop App).
2. Buat file baru (**New design file**).
3. Klik kanan di area kanvas kosong &rarr; pilih **Plugins** &rarr; pilih **Find more plugins...**.
4. Ketik: **`html.to.design`** (dibuat oleh *divriots*, plugin nomor 1 paling banyak digunakan di Figma).
5. Klik **Run**.

### Langkah 2: Import File HTML
1. Pada jendela plugin `html.to.design`:
   - Pilih tab **"File"**.
   - **Drag-and-Drop** file HTML (misal: `02_dashboard_admin.html`) dari folder laptop ke dalam kotak plugin.
   *(Atau bisa juga copy seluruh kode HTML dan paste di tab code)*.
2. Pilih viewport: **Desktop (1440px)**.
3. Klik tombol biru **"Import"**.

### Langkah 3: Selesai! File Sudah Jadi Elemen Figma Mentah
- Semua komponen (Sidebar, Navbar, Card, Tabel, Teks, Badge) langsung terkonversi menjadi **Frame & Auto-Layout Figma**.
- Font teks, warna hex code, padding, dan icon SVG 100% utuh.

---

## ❓ FAQ: Apakah Kalau Ada Revisi Harus Import Berkali-Kali?

> **TIDAK PERLU IMPORT BERKALI-KALI!**
> 
> Begitu file HTML ini di-import satu kali ke Figma, hasilnya **sudah menjadi objek Figma asli**.
> 
> - Kalau mau ganti teks nama &rarr; Tinggal double-click teksnya di Figma, ketik langsung.
> - Kalau mau ganti warna tombol &rarr; Tinggal klik tombolnya, ubah warna di panel kanan Figma.
> - Kalau mau geser form / card &rarr; Tinggal drag and drop di Figma.
> 
> Temen lu nggak perlu repot import ulang kecuali kalau mau bikin halaman yang sama sekali baru dari nol!
