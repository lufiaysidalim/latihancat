# Computerized Adaptive Testing (CAT)

Aplikasi latihan soal, ulangan, dan ujian untuk sekolah, kampus, lembaga, dan keluarga. Satu berkas `index.html` yang bisa dibuka di HP maupun komputer, tetap bisa dipakai tanpa internet untuk latihan, dan menyimpan akun serta hasil di Supabase.

Alamat: https://lufiaysidalim.github.io/latihancat/

## Tingkat akun

| Tingkat | Peran | Yang bisa dilakukan |
|---|---|---|
| Admin | Pemilik aplikasi | Membuat kelompok dan akun Sub Admin, mengatur batas akun, cadangan seluruh kelompok, penyimpanan server |
| Sub Admin | Pengelola satu kelompok | Mengatur akun guru dan murid, pembagian grup, laporan, cadangan, aktivitas dan rekapitulasi |
| Guru, orang tua, dosen, pengajar | Pemilik soal dan murid | Membuat paket belajar, latihan, ulangan, ujian, ujian online, laporan, pengumuman |
| Murid, anak, mahasiswa, peserta | Pengguna soal | Belajar, latihan, ulangan, ujian, melihat riwayat dan perkembangan |

Istilah menyesuaikan jenis kelompok: sekolah (Guru, Murid, Kelas), universitas (Dosen, Mahasiswa), keluarga (Orang Tua, Anak, Grup), institusi, organisasi, lembaga, dan umum (Pengajar, Peserta, Grup).

## Fitur utama

- Belajar, Latihan, Ulangan, Ujian, dan Ujian Online dari file Excel soal (lihat `Template_Soal_CAT.xlsx`, `Contoh_*.xlsx`, dan `Prompt_Soal_CAT.txt` untuk membuat soal dengan AI).
- Grup di dalam kelompok. Satu murid boleh masuk beberapa grup (misalnya beberapa mata pelajaran di lembaga bimbingan) dan tetap dihitung satu akun. Menghapus grup tidak menghapus akun: murid atau guru yang masih punya grup lain tetap di grup itu, yang tidak punya grup lain menjadi "Tanpa grup".
- Laporan Anak, Laporan Ulangan & Ujian, Peringkat Nilai, dan Laporan Belajar Mandiri, dengan filter grup. Hasil dari soal yang diunggah sendiri oleh murid ditulis dengan kode "mandiri".
- Halaman Prompt: di bawah Catatan tambahan ada pilihan Level soal (sangat mudah, mudah, sedang, sulit, sangat sulit, ultra sulit). Boleh memilih satu atau beberapa; bila beberapa, soal dibagi merata dan diurutkan dari yang termudah.
- Laporan per kode ujian (guru dan Admin): di bawah tab Ujian Umum / Ujian Online tampil daftar kode ujian yang bisa dicari, diurutkan (terbaru, terlama, kode A–Z, peserta terbanyak, rata-rata tertinggi, perlu dicek dulu) dan disaring. Membuka satu kode menampilkan semua peserta dengan nilai dan jawabannya, ringkasan nilai dan grafik sebaran, penanda data janggal (diskualifikasi, tidak menjawab, terlalu cepat, banyak pelanggaran, mengerjakan berulang), analisis per soal, serta tombol cetak PDF (rekap nilai, matriks jawaban, analisis, rincian per peserta) dan unduh CSV nilai atau CSV jawaban per soal. Data janggal bisa dipilih lalu disembunyikan, dan data yang disembunyikan tidak ikut tercetak atau terunduh. Menyembunyikan bisa dibatalkan (Pulihkan); Buang permanen terpisah.
- Laporan Admin hanya untuk ujian umum dan ujian online yang diunggah Admin sendiri. Admin tidak melihat atau mengubah hasil ujian milik guru, orang tua, atau dosen.
- Kendala Ulangan & Ujian: memberi jatah mengerjakan lagi, memulihkan peserta ujian online yang didiskualifikasi, dan riwayat tindakannya.
- Nilai dan pembahasan tersembunyi: bila guru mematikan "Tampilkan nilai" atau "Tampilkan pembahasan" pada sebuah kode, murid hanya melihat "Jawabanmu sudah terkirim". Di riwayat nilainya bertanda gembok, soal salahnya tidak bisa dilatih (tombol abu-abu), dan jawabannya tidak dibuka. Guru, orang tua, dan Admin tetap melihat semuanya. Guru dan orang tua selalu melihat daftar jawaban per soal di bawah nilai dan rekap, walau pembahasan dimatikan untuk murid. Halaman hasil yang dibuka dari Riwayat & Perkembangan punya tombol Kembali di kanan atas. Tab Ujian Online di Riwayat & Perkembangan sama dengan tab Ulangan dan Ujian: filter mata pelajaran, urutan, ringkasan, grafik nilai, rekap materi gabungan, dan tombol Lihat jawaban (perlu menjalankan Skrip Sub Admin terbaru).
- Kunci nama (Sub Admin, menu Profil): nama sekolah, universitas, institusi, dan sejenisnya dibuat sama untuk semua guru dan murid di kelompok. Isian nama di profil mereka ikut terkunci, dan ikut berubah bila nama kelompok diganti. Tidak tersedia untuk kelompok keluarga.
- Profil guru: nomor pegawai/NIP, sekolah atau lembaga, jenjang, jenis kelamin, tanggal lahir, bidang ajar, nomor kontak, dan target nilai untuk murid.
- Untuk kelompok selain sekolah, universitas, dan keluarga, istilah "Kelas" diganti "Grup" (isian murid, impor, dan "Pindah Grup" menggantikan "Naik Kelas").
- Pengumuman searah ke semua, ke akun tertentu, atau ke grup tertentu (oleh Sub Admin dan guru).
- Aktivitas dan Rekapitulasi (Sub Admin): siapa melakukan apa dan kapan, serta ringkasan jumlah akun, hasil, dan tindakan penting dalam 7 hari sampai 1 tahun. Menampilkan password akun juga dicatat di sini.
- Cadangan kelompok yang dibuat otomatis tiap Minggu pukul 00.05 WIB oleh server (2 salinan terakhir), serta cadangan manual yang bisa diunduh dan dipulihkan.
- Layar "Menyiapkan akun…" saat masuk, supaya tampilan tidak berganti tiba-tiba.

## Memasang di Supabase

1. Buat proyek Supabase, lalu salin alamat proyek dan kunci publishable ke `index.html` (kunci rahasia dan password database jangan pernah dibagikan atau dimasukkan ke GitHub).
2. Buka SQL Editor di Supabase dan jalankan skrip dari folder ini sesuai urutan. Semua skrip aman dijalankan berulang, jadi yang sudah pernah dijalankan boleh diulang.
   1. Skrip dasar proyek (tidak disimpan di GitHub karena memuat password awal Admin)
   2. `Skrip_Supabase_Murid.sql`
   3. `Skrip_Supabase_Ujian_Online.sql`
   4. `Skrip_Supabase_Banyak_Guru.sql`
   5. `Skrip_Supabase_Kelompok.sql`
   6. `Skrip_Supabase_Sub_Admin.sql`
   7. Skrip tambahan sesuai kebutuhan: `Ujian_Umum`, `Evaluasi`, `Pengumuman`, `Pemulihan`, `Ambil_Alih`, `Lihat_Kredensial`, `PIN_Admin`, `Dosen_Mapel`
3. Jika `Skrip_Supabase_Sub_Admin.sql` terpotong saat disalin di HP, jalankan `Skrip_Supabase_Sub_Admin_Bagian_1.sql` lalu `Skrip_Supabase_Sub_Admin_Bagian_2.sql` sebagai gantinya, masing-masing disalin dan dijalankan utuh (jangan hanya sebagian teks yang disorot).
4. Cadangan otomatis memakai pg_cron. Aktifkan di Database, Extensions, lalu jalankan `Skrip_Supabase_Sub_Admin.sql` sekali lagi. Jika tidak aktif, cadangan tetap dibuat saat aplikasi dibuka setelah Minggu pukul 00.00.
5. Unggah `index.html` ke GitHub Pages. Setelah memperbarui, tekan Ctrl+F5 supaya versi baru dimuat.

## Batas akun murid dan pemulihan Admin

- Tiap akun guru, orang tua, atau dosen boleh membuat 50 akun murid, anak, atau mahasiswa. Admin mengubahnya lewat Pengaturan, Akun Orang Tua, Guru dan Dosen, tombol "Batas akun".
- Pemulihan Admin lewat email: jalankan `Skrip_Supabase_Pemulihan.sql`, lalu isi email di Pengaturan Admin, Email Pemulihan. Pakai email yang sama dengan akun Supabase proyek ini, karena email bawaan Supabase hanya terkirim ke anggota proyek.
- Di Supabase buka Authentication, Email Templates, lalu ubah "Magic Link" dan "Confirm signup" supaya isinya memuat `{{ .Token }}` (kode angka).
- Saat lupa password: di jendela Masuk pilih "Lupa password Admin?" (muncul otomatis setelah 3 kali salah), minta kode, masukkan kode, lalu buat password baru.

## Keamanan

- Jangan membagikan kunci rahasia (service_role) atau password database. Hanya kunci publishable yang boleh ada di `index.html`.
- Melihat password akun lewat Kredensial aktif selalu dicatat dan hanya tersedia untuk Admin dan Sub Admin sesuai wewenangnya.
- Skrip dasar proyek berisi password awal Admin, jadi jangan diunggah ke GitHub. Ganti password itu saat pertama masuk.
