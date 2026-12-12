# CBT Online - SMA IT Menara Fitrah

Halaman depan (frontend) CBT yang dihosting di GitHub Pages. Data dan logika tetap berjalan di Google Apps Script + Google Spreadsheet.

## Isi repositori
- `index.html` : halaman CBT (login, admin, guru, siswa)
- `.nojekyll`  : agar GitHub Pages menyajikan file apa adanya

`Code.gs` **tidak** diunggah ke sini. File itu hanya dipasang di Apps Script.

## Langkah pasang

### 1. Deploy Apps Script sebagai Web App
1. Buka spreadsheet, lalu **Extensions -> Apps Script**.
2. Tempel `Code.gs` terbaru, jalankan `setup()` sekali (jika belum).
3. **Deploy -> New deployment -> Web app**
   - Execute as: **Me**
   - Who has access: **Anyone**
4. Salin URL Web app (berakhiran `/exec`).

> Setiap mengubah Code.gs: **Deploy -> Manage deployments -> ikon pensil -> Version: New version -> Deploy**. URL tetap sama.

### 2. Isi alamat server di index.html
Cari baris ini di `index.html`:

    const CBT_API='';

Isi dengan URL Web app tadi:

    const CBT_API='https://script.google.com/macros/s/XXXXXXXX/exec';

### 3. Publikasikan ke GitHub Pages
1. Buat repositori baru di GitHub (mis. `cbt-menara-fitrah`).
2. Unggah `index.html`, `.nojekyll`, dan `README.md` (tombol **Add file -> Upload files**).
3. **Settings -> Pages -> Build and deployment**: Source = **Deploy from a branch**, Branch = **main**, folder **/ (root)** -> Save.
4. Tunggu 1-2 menit. Alamat siswa: `https://USERNAME.github.io/NAMA-REPO/`

## Catatan
- Jika halaman menampilkan "Alamat server (CBT_API) belum diisi", berarti langkah 2 belum dilakukan.
- Jika muncul "Tidak dapat terhubung ke server", pastikan akses Web app = **Anyone** dan URL berakhiran `/exec`.
- Repositori publik berarti isi `index.html` (termasuk logo dan URL Web app) dapat dilihat siapa saja. Password dan data siswa tetap aman di Spreadsheet.
- Ganti password admin bawaan (`admin123`) di sheet **Config**.
- Opsional: isi `url_aplikasi` di sheet **Config** dengan alamat GitHub Pages agar tercetak di kartu ujian.
