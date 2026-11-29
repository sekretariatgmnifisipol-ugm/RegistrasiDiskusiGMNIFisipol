# Panduan pasang: Registrasi Mimbar Bebas

Alamat halaman setelah online: **https://sekretariatgmnifisipol-ugm.github.io/RegistrasiDiskusiGMNIFisipol/**
QR code di folder `qr/` sudah mengarah ke alamat itu.

Urutan kerjanya: (1) siapkan Google Sheet, (2) pasang Apps Script, (3) tempel URL-nya ke `index.html`, (4) unggah ke GitHub, (5) tes dari HP.

---

## 1. Siapkan Google Sheet

1. Login ke akun Google GMNI, buka sheets.new.
2. Beri nama, misalnya **Registrasi Mimbar Bebas 2026**.
3. Tidak perlu membuat kolom. Sheet `Pendaftar` dan `Unduhan Zine` dibuat otomatis begitu pendaftar pertama masuk.

## 2. Pasang Apps Script

1. Di Google Sheet tadi: menu **Extensions → Apps Script**.
2. Hapus semua isi `Code.gs`, lalu tempel seluruh isi file `apps-script/Code.gs` dari folder ini. Tekan simpan.
3. Klik **Deploy → New deployment**.
4. Klik ikon roda gigi di samping "Select type", pilih **Web app**.
5. Isi:
   - Execute as: **Me**
   - Who has access: **Anyone**
6. Klik **Deploy**. Google akan minta izin akses ke spreadsheet: pilih akun GMNI, lalu **Advanced → Go to (nama proyek) → Allow**.
7. Salin **Web app URL** (berakhiran `/exec`).

Cek: buka URL `/exec` itu di browser. Kalau muncul `{"ok":true,"pendaftar":0,"unduhan_zine":0}`, skripnya sudah jalan. URL ini juga bisa dipakai selama acara untuk melihat jumlah pendaftar.

> Kalau nanti kamu mengubah `Code.gs`, deploy ulang lewat **Deploy → Manage deployments → Edit → Version: New version** supaya URL-nya tetap sama.

## 3. Tempel URL ke halaman

Buka `index.html`, cari bagian `KONFIGURASI` di dekat bawah file:

```js
SCRIPT_URL: "",   // tempel URL /exec di antara tanda kutip
ZINE_URL: "",     // isi nanti setelah zine di-scan
ZINE_PAGES: [],   // gambar halaman zine untuk mockup 3D
```

Selama `SCRIPT_URL` masih kosong, form berjalan dalam **mode uji**: kupon muncul dengan kode `MB-UJI` tapi data tidak tersimpan.

## 4. Unggah ke GitHub Pages

1. Login ke github.com dengan akun **sekretariatgmnifisipol-ugm**.
2. Klik **New repository**. Nama repo: **`RegistrasiDiskusiGMNIFisipol`**. Pilih **Public**, lalu Create.
3. Klik **uploading an existing file**, lalu seret **isi** folder `registrasi-mimbar-bebas` (bukan foldernya): `index.html`, folder `assets`, `zine`, dan `qr`. Folder `apps-script` dan file panduan ini tidak wajib diunggah. Klik **Commit changes**.
4. Buka **Settings → Pages**. Pastikan Source: *Deploy from a branch*, Branch: `main` / `(root)`.
5. Tunggu 1–2 menit, lalu buka https://sekretariatgmnifisipol-ugm.github.io/RegistrasiDiskusiGMNIFisipol/

## 5. Tes dari HP sebelum acara

- Scan `qr/qr-registrasi.png` dengan kamera HP. Halaman harus terbuka.
- Isi form dengan data uji. Kupon harus muncul dengan kode `MB-001`, dan baris baru harus masuk ke sheet `Pendaftar`.
- Hapus baris uji itu dari sheet sebelum acara. Kode berikutnya akan menyesuaikan jumlah baris.
- Pendaftar yang mengisi nomor WA yang sama akan mendapat kode yang sama, jadi jatah konsumsi tidak dobel.
- Di meja angkringan, centang kolom **Konsumsi Diambil** saat peserta menunjukkan kodenya.

## Saat zine selesai di-scan

1. Kompres PDF sampai di bawah 5 MB, beri nama `zine-mimbar-bebas.pdf`, letakkan di folder `zine/`.
2. Simpan 4 halaman pertama sebagai JPG (lebar sekitar 800 px), misalnya `zine/hal-1.jpg` sampai `zine/hal-4.jpg`.
3. Di `index.html`:
   ```js
   ZINE_URL: "zine/zine-mimbar-bebas.pdf",
   ZINE_PAGES: ["zine/hal-1.jpg","zine/hal-2.jpg","zine/hal-3.jpg","zine/hal-4.jpg"],
   ```
4. Unggah ulang file yang berubah ke repo GitHub. Mockup 3D otomatis memakai halaman hasil scan, dan tombol unduh aktif untuk yang sudah mendaftar. Setiap klik unduh tercatat di sheet `Unduhan Zine`.

## Bahan laporan setelah acara

- **Total pendaftar & demografi:** sheet `Pendaftar` (kolom Asal, Prodi & Angkatan).
- **Ketertarikan isu:** jumlah baris di sheet `Unduhan Zine`.
- **Jejak karbon:** kolom Transportasi bisa direkap dengan Pivot Table (Insert → Pivot table → Rows: Transportasi, Values: COUNTA).
