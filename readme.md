# Aplikasi Bantu — Surat Perintah Tugas (SPT) dari DPP

Aplikasi web **single-file HTML** untuk membuat **Surat Perintah Tugas (SPT)** Pokja Pemilihan secara otomatis dari file **JSON Dokumen Persiapan Pengadaan (DPP)**. Aplikasi ini berjalan sepenuhnya di browser (client-side), tanpa server, tanpa database, dan tanpa instalasi.

![Status](https://img.shields.io/badge/status-stable-brightgreen)
![Lisensi](https://img.shields.io/badge/license-MIT-blue)
![Platform](https://img.shields.io/badge/platform-Web%20Browser-informational)

---

## ✨ Fitur Utama

- 📥 **Impor JSON DPP** — parser fleksibel yang membaca struktur `package.*`, `decision.*`, dan `dpp.*` dari file JSON DPP
- 📄 **Pratinjau SPT Live** — tampilan A4 Portrait yang diperbarui otomatis saat data diisi
- 🖨️ **Cetak / PDF** — hanya bagian SPT yang tercetak (bukan UI aplikasi)
- ✍️ **Dua Mode Tanda Tangan**:
  - **TTD Elektronik** — kotak border dengan logo Kabupaten Tabanan di kiri, teks penandatangan di kanan, rata kanan, footer BSrE/BerAKHLAK menempel di bawah kertas
  - **TTD Manual** — ruang kosong untuk tanda tangan basah, tanpa footer BSrE
- 👥 **Database 4 Pokja Pemilihan** (I–IV) lengkap dengan nama, NIP, pangkat, dan jabatan personel
- 🏛️ **Kop Surat** — otomatis terisi dari JSON DPP (jika tersedia) atau upload manual
- ⚖️ **Dasar Hukum** — 4 baris default (Perpres, Perlem LKPP, SK Bupati, Surat DPP) yang bisa diedit, ditambah, atau dihapus
- 💾 **Simpan ke localStorage**, **Ekspor/Impor JSON**, dan **Reset** data
- 🎨 **Tampilan modern** dengan Tailwind CSS + Lucide Icons + Google Fonts (Inter & Plus Jakarta Sans)

---

## 🚀 Demo & Cara Menggunakan

### Menjalankan Aplikasi

1. Unduh / clone repositori ini
2. Buka file **`aplikasi_spt_dari_dpp.html`** langsung di browser (Chrome, Edge, Firefox, Safari)
3. Tidak perlu server, tidak perlu instalasi

```bash
git clone https://github.com/username/nama-repo.git
cd nama-repo
# Buka aplikasi_spt_dari_dpp.html di browser