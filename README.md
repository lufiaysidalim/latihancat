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

### Ambil Alih Akun (Admin)
Jalankan sekali `Skrip_Supabase_Ambil_Alih.sql`. Admin memilih akun, memasukkan PIN akun itu, lalu masuk sementara (maksimal 3 jam). Tombol "Kembali ke Admin" ada di bawah layar. Setiap ambil alih dicatat.

### Lihat password & PIN akun (Admin)
Jalankan `Skrip_Supabase_Lihat_Kredensial.sql` SETELAH `Skrip_Supabase_Ambil_Alih.sql`. Di Admin, Akun, Ubah, ada kotak "Kredensial aktif". Akun lama belum tercatat sampai password/PIN-nya diisi ulang sekali. Password Admin tidak disimpan.

## Akun Murid (bertingkat)

Tiga tingkat akun: **Murid → Guru / Orang Tua / Dosen → Admin**.

- Guru/ortu/dosen membuat akun murid di Pengaturan → "Murid (akun login)" (username unik di seluruh aplikasi, password bisa dilihat pemilik akun). Admin bisa mengatur murid tiap akun lewat Menu Admin → "Murid per Akun".
- Murid masuk lewat tombol Masuk, lalu tidak perlu password lagi saat tes. Soal tersimpan, riwayat, dan latihan soal salah tersimpan per murid.
- Guru hanya menerima laporan dari muridnya sendiri. Kode ujian guru hanya bisa dipakai muridnya, kecuali dibagikan lewat tombol "Bagikan" (hanya kode; pengaturan tetap milik pemilik soal).
- Ujian Online punya pilihan "Siapa yang boleh ikut": Murid saja (bawaan) atau Siapa saja dengan kode.

Urutan skrip SQL: CAT → Ujian_Umum → Dosen_Mapel → **Murid** → Ujian_Online → Ambil_Alih → Lihat_Kredensial.

### Menu laporan, pantauan, dan profil (tanpa PIN)

- Guru/ortu/dosen: menu **Laporan Murid** (belajar, latihan, ulangan, ujian, ujian online per murid, unduh CSV atau cetak PDF), **Laporan Ujian** (daftar hasil ujian dan ujian online semua murid), dan **Pantauan Ujian Online**. Pengaturan ber-PIN hanya untuk hal penting.
- Murid: menu **Profil Saya** (nama, panggilan, nomor, sekolah, kelas, jenjang, wali, dll.) dan ganti password, tanpa PIN.
- Ujian dan ujian online buatan Admin terbuka untuk siapa saja. Milik guru/ortu/dosen hanya untuk muridnya (atau yang dibagikan).

### Pengumuman, analisis soal, dan Pengaturan yang dirapikan

- Tombol 🔔 di kiri nama akun: inbox pengumuman searah. Guru/ortu/dosen mengirim ke murid (semua atau dipilih), Admin ke guru/ortu/dosen, lewat menu **Pengumuman**.
- **Laporan Ujian → Analisis Soal**: persen benar, kategori mudah/sedang/sulit, persen kosong, jawaban salah terbanyak, dan daya pembeda per soal, untuk ujian dan ujian online (CSV/PDF).
- Pengaturan (PIN) dikelompokkan: Murid dan akun, Soal dan ujian, Aturan dan hasil, Data dan keamanan.
- Urutan skrip SQL: CAT → Ujian_Umum → Dosen_Mapel → Murid → Ujian_Online → **Pengumuman** → Ambil_Alih → Lihat_Kredensial.

### Pengaturan Admin berPIN

Menu Admin digabung menjadi **Pengaturan** dan dikunci PIN seperti akun guru/ortu/dosen. PIN awal Admin 1234, diganti di Pengaturan → PIN Pengaturan. Jalankan `Skrip_Supabase_PIN_Admin.sql` paling akhir (setelah Lihat_Kredensial).

### Paket Belajar / Latihan / Ulangan dari guru

Pengaturan → Soal → "Belajar, Latihan & Ulangan": guru upload sheet, memberi kode, memilih bagian yang boleh dipakai (Belajar, Latihan, Ulangan) dan mengatur Ulangan (waktu, nilai minimal, acak, nilai, pembahasan). Murid yang login mengisi kode di Mulai Belajar/Latihan/Ulangan. Ulangan dari file yang diupload murid sendiri diatur muridnya. Kode hanya untuk murid guru tersebut, kecuali dibagikan. Jalankan ulang `Skrip_Supabase_Murid.sql`.

### Laporan hasil Admin
Menu **Laporan Hasil Akun Terdaftar** dan **Laporan Hasil Di Luar Akun** (khusus Admin) memuat hasil Ujian Umum dan Ujian Online buatan Admin, dipisah antara peserta yang masuk dengan akun dan yang tidak. Hasil ujian buatan guru/orang tua/dosen dilihat pemiliknya di **Laporan Ulangan & Ujian**. Jalankan ulang `Skrip_Supabase_Ujian_Umum.sql` dan `Skrip_Supabase_Ujian_Online.sql`.

### Kelas, impor murid, percobaan, rumus, rekap
- **Kelas:** tiap murid/anak/mahasiswa punya kolom Kelas. Kode Belajar-Latihan-Ulangan, Ujian Umum milik guru, dan Ujian Online bisa dibatasi ke kelas tertentu (kosong = semua).
- **Impor Excel:** Pengaturan, Akun Murid, 📥 Impor dari Excel (.xlsx atau .csv). Kolom: Nama, Username, Password, Kelas, No. absen, Sekolah. Username/password kosong dibuatkan otomatis, daftar akun bisa diunduh.
- **Percobaan:** di pengaturan paket dan ujian guru ada "Boleh mengerjakan berapa kali". Laporan punya pilihan nilai tertinggi.
- **Rumus:** tulis `$\frac{a}{b}$` di sel mana pun (`$$...$$` untuk baris sendiri). Contoh lengkap: Panduan, Contoh Rumus Matematika.
- **Rekap orang tua:** Laporan Murid, Rekap untuk Orang Tua (PDF), satu halaman per anak, dengan catatan guru.
- **Mode ringan:** hasil ulangan murid yang gagal terkirim disimpan di perangkat dan dikirim otomatis saat ada internet.
- Jalankan ulang `Skrip_Supabase_Murid.sql` lalu `Skrip_Supabase_Ujian_Online.sql`.

## Pindah murid, naik kelas, cadangan otomatis, rumus Fisika dan Kimia

- **Pindah Murid** (Admin, Pengaturan > Akun): pilih akun asal, centang murid (atau "Pilih kelas"), pilih akun tujuan (Guru, Orang Tua, atau Dosen), kelas baru opsional. Nilai murid ikut pindah.
- **Naik Kelas** (Admin, Pengaturan > Akun): isi kelas baru untuk tiap kelas, atau tekan tombol isi otomatis (7A jadi 8A). Semua berubah serentak.
- **Cadangan otomatis**: tiap 7 hari, saat aplikasi dibuka, data akun (murid maupun Guru/Orang Tua/Dosen) disalin ke akun sendiri. Disimpan 2 salinan terakhir. Tombol "Buat salinan sekarang" dan "Pulihkan" ada di Profil (murid) atau Pengaturan > Cadangan (pemilik akun). Jalankan ulang `Skrip_Supabase_Murid.sql`.
- **Rumus Fisika dan Kimia**: selain Matematika. Kimia memakai `$\ce{H2O}$`, `$\ce{2H2 + O2 -> 2H2O}$`, `$\ce{SO4^2-}$`, `$\ce{N2 + 3H2 <=> 2NH3}$`. Fisika: satuan tegak `$5\ \mathrm{m\,s^{-2}}$`. Contoh: `Contoh_Fisika.xlsx`, `Contoh_Kimia.xlsx`. Prompt AI sudah memuat aturannya.
