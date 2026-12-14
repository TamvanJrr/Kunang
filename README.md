# Situs Kunang: Puzzle Cahaya

Folder ini berisi situs statis: `index.html` (promosi dan unduhan) dan `privasi.html` (kebijakan privasi), plus `style.css`, `img/` dan `fonts/`. Tidak ada server, database, atau layanan pihak ketiga. Font Baloo 2 memakai lisensi OFL (lihat `fonts/OFL-Baloo2.txt`).

## 1. Data pengembang

Nama pengembang (DONI) dan email kontak sudah terisi di `index.html` dan `privasi.html`. Bila ingin menggantinya, cari teks itu di kedua file. Google Play juga meminta email kontak di listing toko.

## 2. Pasang di alamat publik (gratis)

Membuat situs ini publik adalah langkahmu sendiri. Pilih salah satu:

**Netlify Drop (paling cepat)**
1. Buka https://app.netlify.com/drop dan masuk atau daftar.
2. Seret folder `website` ke halaman itu.
3. Netlify memberi alamat seperti `https://nama-acak.netlify.app`. Kamu bisa menggantinya di Site settings.

**GitHub Pages**
1. Buat repository publik baru di GitHub, lalu unggah isi folder `website` (bukan foldernya) ke cabang `main`.
2. Buka Settings > Pages, pilih Deploy from a branch, cabang `main`, folder `/ (root)`, lalu Save.
3. Setelah beberapa menit, situs ada di `https://namapengguna.github.io/nama-repo/`.

## 3. Masukkan ke Play Console

Alamat kebijakan privasi kamu adalah alamat situs ditambah `privasi.html`, misalnya `https://nama-acak.netlify.app/privasi.html`. Tempel alamat itu di Play Console: Policy and programs > App content > Privacy policy, dan di Store settings bila diminta.

## 4. Setelah aplikasi tayang di Google Play

Buka `index.html`, cari baris `const PLAY_URL = '';` di bagian `<script>` paling bawah, lalu isi dengan link aplikasimu, contoh:

```js
const PLAY_URL = 'https://play.google.com/store/apps/details?id=com.valkey.kunang';
```

Selama kosong, tombol menampilkan "Segera hadir di Google Play". Setelah diisi, semua tombol unduh membuka halaman Google Play. Unggah ulang folder ini ke Netlify atau GitHub.

## 5. Bila nanti iklan dipasang

Kebijakan di `privasi.html` menyatakan tidak ada iklan. Sebelum versi dengan iklan terbit, ganti isinya dengan teks dari `docs/privacy-policy-iklan.html`, perbarui tanggalnya, dan ubah jawaban "Apakah ada iklan?" di tanya jawab `index.html`.
