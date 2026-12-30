# Tracker Permintaan GA

## Pasang di GitHub Pages
1. Masuk ke github.com, klik **New repository**, beri nama `tracker-ga`, pilih **Public**.
2. Klik **uploading an existing file**, unggah `index.html` dan `README.md`, lalu **Commit changes**.
3. Buka **Settings > Pages**. Pada **Branch** pilih `main` dan `/ (root)`, lalu **Save**.
4. Tunggu beberapa menit. Alamatnya: `https://USERNAME.github.io/tracker-ga/`

## Catatan data
- Data tersimpan di browser masing-masing perangkat, tidak tersinkron antar pengguna.
- Jangan unggah file backup, CSV, atau Excel berisi data asli ke repository publik.

## Sambungkan ke Google Sheets (data bersama)
1. Buat Google Sheet baru, buka **Extensions > Apps Script**, tempel isi `Code.gs`, ganti `KODE`, lalu simpan.
2. Klik **Deploy > New deployment > Web app**. **Execute as: Me**, **Who has access: Anyone**. Salin URL-nya.
3. Di `index.html`, tempel URL itu pada `const API=''`, lalu unggah ulang ke GitHub.

Siapa pun yang punya link bisa melihat semua data dan menambah permintaan. Ubah dan hapus perlu kode tim GA.
Jangan unggah `Code.gs` yang sudah berisi kode asli ke GitHub.
