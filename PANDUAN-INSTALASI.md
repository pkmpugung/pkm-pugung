# 📋 Panduan Instalasi — Website Puskesmas Pugung Raharjo (v2)

**Arsitektur:** Frontend statis di **GitHub Pages** → `fetch()` → **Google Apps Script** (REST API, **satu deployment**) → Google Sheets + Drive.
Panel admin ada di `admin.html` pada situs yang sama.

```
puskesmas-pugung-raharjo/        ← FOLDER INI yang di-"git init" (index.html ada di sini)
├── index.html   admin.html
├── css/  style.css  admin.css
└── js/   config.js  util.js  app.js  admin.js
```
`Kode.gs` dan `appsscript.json` **tidak ikut** ke GitHub — keduanya hanya untuk Apps Script.

---

## BAGIAN A — Backend (Google Apps Script)

1. Buka https://script.google.com → **Proyek baru** (atau buka proyek lama bila **upgrade**, lihat catatan di bawah).
2. Ganti seluruh isi `Code.gs` dengan isi **Kode.gs**, lalu ubah nama file menjadi **Kode**.
3. (Disarankan) Menu ⚙️ **Project Settings** → centang **Show "appsscript.json"** → buka file itu → ganti isinya dengan **appsscript.json**.
4. Pilih fungsi `setupAppEnvironment` di dropdown → klik ▶ **Run** → **Review permissions** → izinkan akses Drive & Sheets.
5. Buka **Execution log**. Catat:
   - link **Spreadsheet** dan **Folder Drive**,
   - baris **🔑 … sandi awal** (kata sandi sementara untuk admin).
6. Buka Spreadsheet → sheet **Admin_Users** → ganti `ganti-dengan-email-anda@gmail.com` dengan **email staf** (Kepala Puskesmas / Admin). Tambah baris lain untuk admin tambahan, kolom `password_awal` boleh diisi sandi pilihan sendiri (min. 8 karakter). Setelah login pertama, sandi otomatis diamankan (di-hash) dan teks aslinya dihapus.
7. **Deploy → New deployment → ⚙️ Web app**
   - *Execute as*: **Me**
   - *Who has access*: **Anyone**
   - **Deploy** → salin **URL yang berakhiran `/exec`**.

> ⚠️ Setiap kali `Kode.gs` diubah: **Deploy → Manage deployments → ✏️ → Version: New version → Deploy** (URL tetap sama).

**Upgrade dari versi lama:** tempel `Kode.gs` baru ke proyek yang sama, **hapus file HTML lama** (Admin, AdminStyle, AdminScript), jalankan `setupAppEnvironment` lagi (data lama aman; kolom baru ditambahkan otomatis; admin lama mendapat sandi awal di log), lalu buat deployment baru seperti langkah 7. Deployment "Admin" lama tidak dipakai lagi.

## BAGIAN B — Frontend: isi URL backend

1. Ekstrak ZIP → buka folder `puskesmas-pugung-raharjo`.
2. Buka `js/config.js` dengan Notepad → ganti `PASTE_URL_EXEC_DI_SINI` dengan URL `/exec` dari langkah A7 → simpan.

## BAGIAN C — Deploy ke GitHub Pages (lewat terminal)

1. Install Git (https://git-scm.com/download/win), lalu buka **PowerShell**.
2. Atur identitas (sekali saja):
   ```
   git config --global user.name "Nama Anda"
   git config --global user.email "email-akun-github@contoh.com"
   ```
3. Di github.com: **+ → New repository** → nama mis. `puskesmas-pugung-raharjo` → **Public** → **jangan** centang README/.gitignore/license → **Create**.
4. Masuk ke folder proyek. Cara cepat: buka folder `puskesmas-pugung-raharjo` di File Explorer → klik address bar → ketik `powershell` → Enter.
5. **Cek dulu:** ketik `dir` — **wajib terlihat `index.html`, `admin.html`, `css`, `js`**. Jika yang terlihat folder lain, Anda salah folder; jangan lanjut.
6. Jalankan satu per satu (ganti `USERNAME` dan `NAMA-REPO`):
   ```
   git init
   git add .
   git commit -m "Upload pertama"
   git branch -M main
   git remote add origin https://github.com/USERNAME/NAMA-REPO.git
   git push -u origin main
   ```
   Saat diminta *Password*, tempel **Personal Access Token** (bukan password akun): https://github.com/settings/tokens → *Generate new token (classic)* → centang **repo** → salin token. Saat menempel, layar tampak kosong — itu normal.
7. Di repo GitHub: **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**. Tunggu 1–2 menit; situs aktif di `https://USERNAME.github.io/NAMA-REPO/`.
8. **Update di kemudian hari** (dari folder yang sama): `git add .` → `git commit -m "update"` → `git push`. Jika tampilan lama masih muncul: **Ctrl+Shift+R**.

## BAGIAN D — Mengisi konten

1. Buka `https://USERNAME.github.io/NAMA-REPO/admin.html` → masuk dengan email + sandi awal.
2. Menu **Profil & Kontak** lebih dulu (nama, alamat, jam, WhatsApp, peta, banner), lalu **Tenaga Kesehatan**, **Jadwal**, **Berita**, **Pengumuman**, **Galeri**. Dashboard menampilkan daftar *“Yang perlu dilengkapi”*.
3. Ubah sandi di menu **Akun**. **Lupa sandi?** Di sheet `Admin_Users` kosongkan kolom `password_hash` dan `salt`, isi `password_awal` dengan sandi sementara, lalu login.

> Data contoh di Profil (sejarah, visi, misi) hanya placeholder — **ganti sebelum situs diumumkan**.

## BAGIAN E — Uji

| Skenario | Hasil yang diharapkan |
|---|---|
| Buka beranda (4G) | Muncul cepat; kunjungan berikutnya instan (cache lokal) |
| Cari berita — kata ada / tidak ada | Hasil relevan / “Berita tidak ditemukan” |
| Login email terdaftar / tidak | Masuk dashboard / “Email atau kata sandi salah” |
| 5× salah sandi | Dikunci 15 menit |
| Unggah foto > 5 MB | Peringatan, lalu dikompres otomatis |
| Tambah/ubah konten di admin | Tampil di situs maksimal dalam beberapa detik (cache dibersihkan otomatis) |
| HP 375 px | Menu hamburger, tabel jadwal jadi kartu, tidak terpotong |

## Troubleshooting

| Gejala | Penyebab / solusi |
|---|---|
| Situs 404 | `index.html` tidak di root repo → push ulang dari folder yang benar (Bagian C.5) |
| Tanpa gaya / CSS 404 | Folder `css/` dan `js/` tidak ikut → jangan upload lewat tombol “Upload files” di web GitHub |
| “GAS_URL belum diisi” | Isi `js/config.js` (B.2), lalu `git add . / commit / push` |
| “Tidak dapat terhubung ke server” | Deployment bukan **Anyone**, atau URL bukan `/exec` |
| Perubahan backend tidak berlaku | Buat **New version** pada deployment (catatan A) |
| “Folder Drive belum disiapkan” | Jalankan `setupAppEnvironment` |
| Foto tidak tampil | Folder/foto di Drive jangan dipindah/dihapus manual |
| Sesi admin habis | Normal: sesi berlaku 6 jam, cukup masuk lagi |
