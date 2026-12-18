# BayarKita — Aplikasi Web Pembayaran Tagihan Multi-Layanan & Pengisian Pulsa

> **NIM**: `231011402920` (**Genap** — Fokus mempercantik tampilan **Mobile-First**)

Aplikasi web frontend **client-side** (tanpa backend) yang mensimulasikan alur pembayaran berbagai tagihan rutin masyarakat Indonesia, cicilan biaya kuliah/SPP mahasiswa, serta pengisian pulsa & paket data dengan tampilan modern, responsif (desktop & mobile), dan penyimpanan data di `localStorage`.

---

## Deskripsi Singkat

**BayarKita** dibangun menggunakan **HTML5**, **CSS3**, **Tailwind CSS (via CDN)**, dan **Vanilla JavaScript (ES6+)** dengan struktur modular yang mudah dipahami. Seluruh transaksi, saldo, nomor Virtual Account, QRIS, dan kode pembayaran bersifat **simulasi** untuk keperluan pembelajaran.

---

## Cara Menjalankan

1. Ekstrak atau clone folder proyek `bayarkita`.
2. Pastikan terhubung ke internet (agar Tailwind CSS, Font Awesome, Google Fonts, `qrcode.js`, `jsPDF`, dan `Chart.js` dari CDN dapat termuat).
3. Buka file **`index.html`** langsung di browser modern (Chrome, Edge, Firefox, atau Safari).
4. *(Opsional)* Gunakan ekstensi **Live Server** di VS Code jika ingin live-reload saat mengedit kode.

---

## Daftar Fitur yang Diimplementasikan

### Halaman / Section Utama (SPA)
- **Dashboard / Beranda**: Ringkasan saldo simulasi (dengan toggle sembunyikan/tampilkan & fitur Isi Saldo), promo banner, statistik cepat, akses cepat layanan, dan daftar transaksi terakhir.
- **Bayar Tagihan**: Kategori Listrik (PLN), Air PDAM, Internet & TV, dan Seminar/Event lengkap dengan validasi input, skeleton loading, dan rincian tagihan + denda + jatuh tempo.
- **Biaya Kuliah / SPP (Fitur Unggulan)**:
  - Pencarian berdasarkan **NIM (12 digit angka)** dengan tabel cicilan (6–8 item per semester), checkbox multi-pilihan, progres pelunasan, dan total otomatis.
  - Pencarian berdasarkan **No. Tagihan / Kode Tagihan** (contoh: `986248962486438`).
- **Isi Pulsa & Paket Data**:
  - 6 provider: Telkomsel, XL Axiata, Indosat Ooredoo, Tri (3), Smartfren, Axis.
  - Deteksi otomatis provider dari prefix nomor HP (`08xx`).
  - Pilihan nominal pulsa (`Rp10.000`–`Rp200.000` + input custom) dan pilihan **Paket Data** populer per provider.
  - Preview ringkasan sebelum melanjutkan pembayaran.
- **Riwayat Transaksi**: Tabel histori dari `localStorage`, pencarian & filter kategori, grafik statistik pengeluaran (**Chart.js**), tombol lihat ulang struk, dan tombol **Hapus Riwayat** dengan modal konfirmasi.

### Fitur Pendukung & Nilai Tambah
- **3 Metode Pembayaran Wajib**:
  1. **Virtual Account** (BCA, BNI, Mandiri, BRI) — nomor VA unik otomatis, tombol salin, dan instruksi transfer.
  2. **QRIS** — generate QR code simulasi (`qrcode.js`) + countdown timer 5 menit.
  3. **Teller / Kasir** — kode pembayaran unik, tombol salin, dan daftar lokasi kantor/minimarket simulasi.
- **Bukti Pembayaran / Struk Digital**:
  - Cetak langsung dengan `window.print()` (dilengkapi CSS `@media print`).
  - Unduh sebagai file **PDF** menggunakan `jsPDF`.
- **Dark / Light Mode Toggle** (tersimpan di `localStorage`).
- **Profil User Simulasi & Top-Up Saldo**.
- **Halaman Bantuan / FAQ** (accordion).
- **UX & Aksesibilitas**: Toast notification, loading state (spinner & skeleton), validasi real-time & on-submit, ARIA labels, dan navigasi keyboard (`Escape` untuk menutup modal).
- **Responsive Design (Fokus Mobile — NIM Genap)**:
  - Top navigation untuk Desktop & **fixed bottom navigation bar** dengan indikator aktif + safe-area inset untuk Mobile.
  - Modal bertransformasi menjadi **bottom sheet** modern dengan handle bar di layar mobile.
  - Daftar cicilan SPP dan Riwayat Transaksi otomatis tampil sebagai **card list ramah sentuhan** di mobile, dan **tabel lengkap** di desktop.
  - Grafik `Chart.js` otomatis menyesuaikan posisi legend ke bawah pada layar kecil.

---

## Struktur Folder

```text
bayarkita/
├── index.html          # Struktur semantik HTML5 & layout 6 view SPA + modal
├── css/
│   └── style.css       # Custom properties, animasi, dark mode, & style cetak struk
├── js/
│   ├── data.js         # Data simulasi (PLN, PDAM, Internet, Seminar, SPP, Pulsa, Bank, FAQ)
│   ├── utils.js        # Fungsi bantu (format Rupiah, validasi regex, localStorage, toast)
│   └── app.js          # Logika utama SPA, event handling, checkout, struk, & Chart.js
└── README.md           # Dokumentasi proyek
```

---

## Data Dummy untuk Uji Coba (Demo)

| Layanan | Contoh Input | Keterangan |
| :--- | :--- | :--- |
| **Listrik (PLN)** | `123456789012` | Alfa Kurnia Rohman (Belum Lunas) |
| **Listrik (PLN)** | `123456789013` | Siti Aminah (Ada Denda) |
| **Listrik (PLN)** | `123456789016` | Rizky Ramadhan (**Sudah Lunas** — uji edge case) |
| **PDAM** | `8801002345` | Alfa Kurnia Rohman (Belum Lunas) |
| **Internet** | `122334455667` | IndiHome 50 Mbps (Belum Lunas) |
| **Seminar / Event** | `SEM-2026-001` | Seminar Nasional Web (Alfanumerik) |
| **SPP (NIM)** | `231011402920` | Alfa Kurnia Rohman (NIM Utama, 7 item cicilan) |
| **SPP (NIM)** | `202310002002` | Siti Rahma (6 item cicilan) |
| **SPP (NIM)** | `202410003003` | Dimas Pratama (8 item cicilan) |
| **SPP (Kode Tagihan)** | `986248962486438` | Tagihan UTS Semester 20252 (Belum Lunas) |
| **Pulsa / Data** | `081234567890` | Auto-deteksi Telkomsel |
| **Pulsa / Data** | `087812345678` | Auto-deteksi XL Axiata |

> *Catatan: Semua nomor contoh juga tersedia dalam bentuk tombol chip yang dapat langsung diklik di dalam aplikasi.*

---

## Screenshot & Link Demo

- **Screenshot Desktop**: *(tambahkan file gambar di `screenshots/desktop.png`)*
- **Screenshot Mobile**: *(tambahkan file gambar di `screenshots/mobile.png`)*
- **Link Demo (GitHub Pages / Netlify)**: *(isi setelah deploy)*
- **Video Tutorial YouTube (maks. 5 menit)**: *(isi setelah upload)*

---

## Teknologi & Library (CDN)

- [Tailwind CSS](https://tailwindcss.com/) — Utility-first CSS framework
- [Font Awesome 6](https://fontawesome.com/) — Ikon modern
- [Google Fonts: Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) — Tipografi
- [qrcode.js](https://davidshimjs.github.io/qrcodejs/) — Generate QR Code QRIS
- [jsPDF](https://github.com/parallax/jsPDF) — Export struk ke PDF
- [Chart.js](https://www.chartjs.org/) — Grafik pengeluaran di Riwayat Transaksi
