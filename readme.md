# Sistem Informasi Manajemen TPQ Nurul Hikmah (v2.0)

Aplikasi manajemen TPQ berbasis **Google Apps Script (Backend API + Google Sheets/Drive)** dengan antarmuka **HTML/Bootstrap/JavaScript (Frontend di GitHub & Vercel)**.

## Struktur File
- `Code.gs` — Backend API untuk dipasang di Google Apps Script (jangan di-upload ke repository GitHub publik karena memuat ID Spreadsheet/Drive).
- `index.html` — Frontend aplikasi (siap di-upload ke GitHub dan di-deploy ke Vercel).
- `vercel.json` — Konfigurasi deployment statis Vercel.

---

## Langkah 1: Deploy Backend di Google Apps Script
1. Buka project Google Apps Script Anda (yang terhubung dengan Spreadsheet database TPQ).
2. Ganti seluruh isi `Code.gs` dengan file `Code.gs` versi v2.0 ini.
3. **Wajib Ganti PIN Admin**:
   - Buka **Project Settings (ikon gerigi)** → **Script Properties** → **Add script property**.
   - Property: `ADMIN_PIN` | Value: PIN rahasia Anda (misal 6–8 digit).
   - Opsional: Anda juga bisa memindahkan `ADMIN_WA`, `SS_ID`, dll ke Script Properties dengan nama key yang sama.
4. Klik **Deploy** → **New deployment** (atau **Manage deployments** → Edit → **New version**).
   - Select type: **Web app**
   - Execute as: **Me**
   - Who has access: **Anyone**
5. Klik **Deploy**, berikan izin akses Drive/Sheets/Docs/Slides, lalu salin **Web app URL** yang berakhiran `/exec`.
6. Uji URL tersebut di browser: jika muncul `{"status":"ok","app":"API Sistem Informasi TPQ Nurul Hikmah v2.0",...}`, berarti backend sudah siap.

---

## Langkah 2: Hubungkan Frontend ke URL Backend
1. Buka file `index.html`.
2. Cari baris:
   ```js
   const API_URL = 'TEMPEL_URL_EXEC_GOOGLE_APPS_SCRIPT_DI_SINI';
   ```
3. Ganti teks placeholder tersebut dengan URL `/exec` hasil Deploy di Langkah 1.

---

## Langkah 3: Upload ke GitHub
1. Buat repository baru di GitHub (misalnya: `tpq-nurul-hikmah-app`).
2. Upload hanya file berikut ke repository:
   - `index.html`
   - `vercel.json`
   - `README.md`
   *(Biarkan `Code.gs` tetap aman di akun Google Apps Script Anda).*

---

## Langkah 4: Deploy ke Vercel
1. Masuk ke [vercel.com](https://www.google.com/search?q=https%3A%2F%2Fvercel.com) menggunakan akun GitHub Anda.
2. Klik **Add New...** → **Project**.
3. Pilih repository `tpq-nurul-hikmah-app` lalu klik **Import**.
4. Biarkan pengaturan default (*Framework Preset: Other*) lalu klik **Deploy**.
5. Setelah selesai, aplikasi langsung aktif di URL `https://<nama-project>.vercel.app`.

---

## Struktur Tab Google Sheets yang Diperlukan
Pastikan 6 tab berikut ada di Spreadsheet utama:
1. `Master_Santri` — `ID | Nama | Kelas | WA Ortu | Tarif SPP | Status | QR URL`
2. `Master_Guru` — `ID Guru | Nama | PIN | Tarif | Jabatan`
3. `Log_Absensi_Santri` — `Tanggal | ID Santri | Nama | Kelas | Status`
4. `Log_Absensi_Guru` — `Tanggal | ID Guru | Nama | Jam Masuk | Jam Pulang | Status`
5. `Keuangan_SPP` — `Bulan | ID Santri | Tarif | Dibayar | Sisa | Tgl/Ket Bayar | Status`
6. `Nilai_Semester` — `Semester | Tahun Ajaran | ID | Nama | Kelas | Fashohah | Tajwid | Kelancaran | Hafalan | Adab | Rata-rata | Status Lulus | Catatan`

---

## Catatan Perubahan Utama (v2.0)
- **Keamanan**: Login Admin kini wajib Nomor WA + PIN Admin (placeholder nomor WA admin dihapus). PIN guru tidak dikirim ke frontend. Normalisasi nomor WA (`08...`, `628...`, `+628...`).
- **Perbaikan Bug**: Perhitungan `tagihanBulanIni` kini cocok berdasarkan bulan berjalan (bukan baris paling akhir sheet). Pencegahan tagihan SPP ganda & absen masuk guru ganda. Penanganan error (`try/catch` + `finally`) di semua aksi.
- **Fitur Baru**: CRUD edit/hapus santri, cetak ulang kartu QR santri, input pembayaran SPP (cicil/lunas), tambah guru, absensi manual santri (Hadir/Izin/Sakit/Alpa), rekap absensi bulanan, dan dropdown otomatis santri pada form cetak rapor/sertifikat.
- **Otomatisasi**: Default bulan filter dan tahun ajaran menyesuaikan tanggal berjalan secara otomatis.
