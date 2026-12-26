# Notulen Rapat Digital

Aplikasi web pencatatan notulen rapat resmi yang responsif, tersimpan otomatis di browser (`localStorage`), mendukung **Cetak PDF (margin arsip kiri 3 cm)**, **Ekspor ke Word (.doc)**, **Lampiran Foto Dokumentasi**, dan siap **diinstall sebagai aplikasi (PWA)** di HP maupun Laptop.

## Daftar 5 File yang Perlu Diunggah

Pastikan kelima file berikut berada dalam satu folder/repository GitHub yang sama:

1. **`index.html`** — Aplikasi utama (versi lengkap yang sudah terhubung dengan PWA).

2. **`manifest.json`** — Konfigurasi identitas aplikasi, nama, warna tema, dan ikon.

3. **`sw.js`** — *Service Worker* agar aplikasi dapat diinstall dan tetap dibuka saat *offline*.

4. **`icon.svg`** — Ikon aplikasi untuk layar utama HP/desktop.

5. **`README.md`** — Panduan ini.

## Langkah Mengunggah ke GitHub Pages

1. Masuk ke akun [GitHub](https://github.com) Anda.

2. Buat repository baru (klik **New**), beri nama misalnya `notulen-rapat`, pilih **Public**, lalu klik **Create repository**.

3. Klik **uploading an existing file**, lalu seret/unggah **5 file** di atas.

4. Klik **Commit changes**.

5. Buka tab **Settings** → pilih menu **Pages** di sebelah kiri.

6. Pada bagian **Build and deployment**:

   * **Source:** `Deploy from a branch`

   * **Branch:** `main` dan folder `/ (root)`

   * Klik **Save**.

7. Tunggu sekitar 1–2 menit. Tautan aplikasi Anda akan aktif di:
   `https://<username-github>.github.io/notulen-rapat/`

## Cara Install Aplikasi di HP / Laptop

Siapa saja yang membuka tautan tersebut dapat menginstallnya langsung:

* **Android (Chrome):** Buka tautan → ketuk ikon menu titik tiga (`⋮`) → pilih **Install aplikasi / Tambahkan ke layar utama**.

* **iPhone / iPad (Safari):** Buka tautan → ketuk ikon **Bagikan (Share)** → pilih **Tambah ke Layar Utama**.

* **Laptop / PC (Chrome / Edge):** Buka tautan → klik ikon **Install** di sebelah kanan kolom alamat (*address bar*).