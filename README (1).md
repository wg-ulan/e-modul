# E-Modul Siaga Bencana

Membaca Penjelasan, Memahami Sebab-Akibat, Memilih Tindakan
Wulan Gustiani (2300956), PBSI FPBS Universitas Pendidikan Indonesia, 2026

E-modul ini di-hosting di GitHub Pages. Jawaban siswa disimpan ke Google Sheet melalui Google Apps Script,
dan mode guru (menu Data Jawaban Siswa) membaca data dari Google Sheet yang sama.

## Isi
- `index.html`: seluruh e-modul dalam satu berkas (tampilan, isi materi ketiga unit, dan gambar sudah tertanam)

## Menghubungkan ke basis data
1. Pasang proyek Apps Script (folder 1-Apps-Script) dan deploy sebagai aplikasi web.
2. Alamat aplikasi web sudah terpasang di `API_URL` dalam `index.html`. Bila alamat /exec berganti,
   buka `index.html` di GitHub > ikon pensil > cari `API_URL` > ganti alamatnya > Commit changes.

## GitHub Pages
Settings > Pages > Source: Deploy from a branch > Branch: `main`, folder `/ (root)` > Save.
Alamat e-modul: `https://<nama-pengguna>.github.io/<nama-repositori>/`
