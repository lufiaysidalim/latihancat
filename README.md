# CAT Latihan Soal

Aplikasi belajar, latihan, ulangan, dan ujian berbasis browser (mirip CAT) untuk anak sekolah. Satu file HTML, tanpa server, tanpa internet setelah dibuka, dan semua data tersimpan di browser perangkat sendiri.

## Isi repositori

| File | Fungsi |
|---|---|
| `index.html` | Aplikasinya (seluruh program ada di satu file ini) |
| `Template_Soal_CAT.xlsx` | Template soal Excel dengan contoh lengkap |
| `Prompt_Soal_CAT.txt` | Prompt untuk meminta AI membuatkan soal sesuai format |
| `.nojekyll` | Supaya GitHub Pages menyajikan file apa adanya |

## Cara menayangkan lewat GitHub Pages

1. Buat repositori baru di GitHub (boleh Public atau Private jika akun mendukung Pages).
2. Klik **Add file > Upload files**, tarik semua isi folder ini (termasuk `.nojekyll`), lalu **Commit changes**.
3. Buka **Settings > Pages**. Pada **Build and deployment**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu 1 sampai 2 menit. Alamatnya: `https://NAMA-AKUN.github.io/NAMA-REPO/`.

Alamat itu bisa dibuka di HP dan komputer. Di HP, pilih menu browser **Tambahkan ke layar utama** supaya seperti aplikasi.

## Hal penting

- **Data tersimpan per browser dan per akun.** Tiap akun Orang Tua atau Guru punya simpanan sendiri (soal, riwayat, soal salah, akun anak). Ganti HP atau browser berarti data tidak ikut, kecuali dipulihkan dari file cadangan lewat **Masuk > Pulihkan akun dari cadangan**. Unduh cadangan berkala di **Pengaturan > Cadangan Data**.
- **Jangan unggah data anak atau file cadangan ke repositori publik.** Repositori ini hanya berisi program dan contoh soal, tanpa data pribadi.
- **Akun dan PIN dibuat oleh Admin.** Akun Admin bawaan: username `admin`, password `password1234` (tombol **Masuk** di kanan atas). Segera ganti password-nya di Menu Admin. Admin membuat akun Orang Tua atau Guru (username, password, PIN) di **Menu Admin**. Tanpa Masuk, semua menu tetap bisa dipakai tetapi tidak ada yang tersimpan. Semua ini hanya pengaman sederhana di browser, bukan keamanan tingkat tinggi.
- Kalau soal ujian bersifat rahasia, jangan taruh file Excel-nya di repositori publik.

## Format soal Excel

Lihat menu **Panduan & Template** di dalam aplikasi, atau buka `Template_Soal_CAT.xlsx`. Soal berwacana memakai kolom U (teks wacana), V (gambar wacana, opsional), dan W (kode wacana, misalnya W1).

Sheet **Belajar** (opsional) berisi materi di kolom U dan 3 contoh soal per materi (kode materi di kolom W). Lihat template untuk contohnya.
