# CAT Latihan Soal

Aplikasi belajar, latihan, ulangan, dan ujian berbasis browser (mirip CAT) untuk anak sekolah. Satu file HTML, tanpa server, tanpa internet setelah dibuka, dan semua data tersimpan di browser perangkat sendiri.

## Isi repositori

| File | Fungsi |
|---|---|
| `index.html` | Aplikasinya (seluruh program ada di satu file ini) |
| `Template_Soal_CAT.xlsx` | Template soal Excel dengan contoh lengkap |
| `Prompt_Soal_CAT.txt` | Prompt untuk meminta AI membuatkan soal sesuai format |
| `Skrip_Supabase_Ujian_Umum.sql` | Tambahan database untuk ujian umum (opsional di repositori, wajib dijalankan di Supabase) |
| `.nojekyll` | Supaya GitHub Pages menyajikan file apa adanya |

## Cara menayangkan lewat GitHub Pages

1. Buat repositori baru di GitHub (boleh Public atau Private jika akun mendukung Pages).
2. Klik **Add file > Upload files**, tarik semua isi folder ini (termasuk `.nojekyll`), lalu **Commit changes**.
3. Buka **Settings > Pages**. Pada **Build and deployment**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu 1 sampai 2 menit. Alamatnya: `https://NAMA-AKUN.github.io/NAMA-REPO/`.

Alamat itu bisa dibuka di HP dan komputer. Di HP, pilih menu browser **Tambahkan ke layar utama** supaya seperti aplikasi.

## Hal penting

- **Data tersimpan di server (Supabase) per akun.** Tiap akun Orang Tua atau Guru punya simpanan sendiri (soal, riwayat, soal salah, akun anak) yang sama di semua perangkat. Perlu internet untuk masuk dan menyimpan. Tanpa masuk (tamu), semua menu tetap bisa dipakai tetapi tidak ada yang tersimpan. Paket gratis Supabase menjeda proyek yang tidak dipakai 1 minggu: aktifkan lagi lewat tombol Resume project di dashboard. Unduh cadangan berkala di **Pengaturan > Cadangan Data**.
- **Jangan unggah data anak atau file cadangan ke repositori publik.** Repositori ini hanya berisi program dan contoh soal, tanpa data pribadi.
- **Akun dan PIN dibuat oleh Admin** di **Menu Admin** (tombol **Masuk** di kanan atas). Password dan PIN disimpan terenkripsi di server, jadi tidak bisa dilihat, hanya bisa diganti. Password Admin awal bersifat sementara dan wajib diganti saat masuk pertama.
- **Ujian umum.** Admin mengunggah soal di **Menu Admin > Soal Ujian Umum**. Siapa pun, termasuk tamu tanpa akun, bisa mengerjakannya dengan kode ujian (menu Ujian). Kode contoh `000000` (Matematika SD) dan `000001` (TPA) dikelola di sana. Hasil peserta ada di **Hasil Ujian Umum** (rincian jawaban, unduh CSV, hapus dan kembalikan). Guru dan Orang Tua melihat peserta ujian miliknya di **Pengaturan > Hasil Ujian**. Soal ujian umum bisa dilihat siapa pun yang tahu kodenya, jadi jangan dipakai untuk ujian yang kuncinya harus rahasia.
- **Pembaruan database:** jalankan `Skrip_Supabase_Ujian_Umum.sql` sekali di SQL Editor Supabase (setelah skrip awal). File ini tidak berisi password.
- Kalau soal ujian bersifat rahasia, jangan taruh file Excel-nya di repositori publik.

## Format soal Excel

Lihat menu **Panduan & Template** di dalam aplikasi, atau buka `Template_Soal_CAT.xlsx`. Soal berwacana memakai kolom U (teks wacana), V (gambar wacana, opsional), dan W (kode wacana, misalnya W1).

Sheet **Belajar** (opsional) berisi materi di kolom U dan 3 contoh soal per materi (kode materi di kolom W). Lihat template untuk contohnya.


## Pengaturan tiap ujian
Setiap soal ujian (akun guru/orang tua maupun admin) punya pengaturan: nilai kelulusan (aktif/nonaktif), tampilkan nilai ke peserta atau hanya disimpan untuk guru/orang tua/admin, dan tampilkan pembahasan setelah selesai atau tidak.

## Pembaruan: peran Dosen & mata pelajaran dari Admin
Jalankan `Skrip_Supabase_Dosen_Mapel.sql` sekali di SQL Editor Supabase. Isinya menambah peran Dosen dan menyimpan daftar mata pelajaran di server (diatur Admin, dipakai semua pengguna termasuk tamu). Jenjang kini: SD/MI, SMP/MTs, SMA/MA, S1, S2, S3, Umum.

## Banyak test dalam satu ujian
Satu tipe soal boleh punya lebih dari satu sheet aktif. Isi sel I1 tiap sheet dengan nama test atau bab (misalnya Verbal, Numerik, Logika, Spasial). Tiap test punya waktu dan nilai minimal sendiri, dan nilai/pembahasan muncul setelah semua test selesai. Lihat `Contoh_Banyak_Test_TPA.xlsx`.

## Ujian Online (v1)
Jalankan sekali di Supabase SQL Editor (setelah tiga skrip lain): `Skrip_Supabase_Ujian_Online.sql`.
Admin memberi izin per akun lewat tombol "🌐 Ujian Online: boleh". Pembuat mengunggah Excel soal, mengatur kode, jadwal (WIB), PIN tiap test, navigasi bebas/satu arah, pengawasan layar penuh + batas detik. Soal dan penilaian ada di server; peserta wajib online. Pantauan langsung belum ada.

### Pembaruan Ujian Online
- Waktu tiap test: aktif/nonaktif dengan kotak menit. Nonaktif tampil ∞. Timer biru, kuning, lalu merah di detik terakhir.
- Batas keluar layar default 10 detik, hanya dihitung saat peserta mengerjakan soal, tidak di jeda antar test.
- Kolom X di Excel (opsional) = kode grup. Soal sekode tetap berkelompok dan berurutan saat diacak. Wacana (kolom W) otomatis berkelompok.
- Acak jawaban hanya untuk Pilihan Jawaban. Benar/Salah tetap Benar lalu Salah.
- Pantauan langsung (menu 📡) untuk pembuat ujian dan admin.
- Cetak / PDF di Hasil Ujian dan Hasil Ujian Online. Admin juga punya "Hasil Ujian Semua Akun".
- Jalankan ulang `Skrip_Supabase_Ujian_Online.sql` di Supabase SQL Editor (aman diulang).
