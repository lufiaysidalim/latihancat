
## Batas akun murid dan pemulihan Admin

- Tiap akun guru, orang tua, atau dosen boleh membuat 50 akun murid, anak, atau mahasiswa. Admin mengubahnya lewat Pengaturan, Akun Orang Tua, Guru dan Dosen, tombol "Batas akun".
- Pemulihan Admin lewat email: jalankan `Skrip_Supabase_Pemulihan.sql`, lalu isi email di Pengaturan Admin, Email Pemulihan. Pakai email yang sama dengan akun Supabase proyek ini, karena email bawaan Supabase hanya terkirim ke anggota proyek.
- Di Supabase buka Authentication, Email Templates, lalu ubah "Magic Link" dan "Confirm signup" supaya isinya memuat `{{ .Token }}` (kode angka).
- Saat lupa password: di jendela Masuk pilih "Lupa password Admin?" (muncul otomatis setelah 3 kali salah), minta kode, masukkan kode, lalu buat password baru.
