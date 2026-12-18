# Sniper Arena

Game tembak 3D bergelombang (wave survival) dalam **satu file HTML**. Dimainkan langsung di browser, di HP (layar sentuh) maupun laptop (keyboard, mouse, atau kontroler). Dibuat dengan [three.js](https://threejs.org/) r128.

**Bertahanlah selama mungkin** dari gelombang musuh, bos, hantu, bencana alam, dan cuaca ekstrem, sambil mencari senjata dan perlengkapan di peta.

## Cara main

1. Buka `index.html` di browser (Chrome disarankan). Butuh internet karena three.js dimuat dari CDN.
2. Pilih **tingkat kesulitan** (Mudah / Normal / Susah) dan **mode**: **SOLO** atau **REKAN AI** (pilih sampai 3 rekan dengan tombol tambah, lalu tekan **MULAI**).
3. Di awal akan muncul pilihan **Peran Apa Yang Kamu Pilih?**: **Sebagai Karakter Utama** (permainan biasa) atau **Sebagai Agen Pendamping** (lihat bagian di bawah).
4. Bertahan hidup. Kamu mulai hanya dengan **Pisau** dan **Busur** (panah tak terbatas). Cari senjata lain di peta atau beli di toko dengan koin.

## Gerakan Serangan Agen
Agen jarak dekat maju ke musuh, mengayun senjatanya sesuai jenisnya (kapak membacok dari atas, pedang menebas menyamping, pisau menusuk, tinju memukul), lalu kembali ke posisinya. Badan maju sampai senjata benar-benar menjangkau musuh. Agen hewan menyerang dengan tubuh: MYRIL dan MYKRO (saat merasuki) menerkam, GAJARA menghentak, AURIX menukik, BUNGLO menjulurkan lidah, LUNA dan CAPING melesat ke musuh lalu kembali.

## Peran: Agen Pendamping

**Karakter utama (MC) yang dikendalikan AI selalu cerdas di semua tingkat kesulitan:** menghindari tembok dan bangunan, masuk/keluar bangunan lewat pintu dan tangga, mengambil senjata, amunisi, perlengkapan, dan medkit dalam jarak jauh, menyelesaikan misi, serta menyerang musuh dan bos dengan memperhitungkan garis tembak. Setiap bencana ditanggapi berbeda:
- **Topan**: berlari menyamping menjauhi pusat topan.
- **Badai petir** dan **badai salju abadi**: berlindung di dalam bangunan terdekat dan bertahan di sana.
- **Banjir**: naik ke dataran tinggi, atau ke lantai atas bangunan.
- **Kebakaran hutan**: berlari menjauhi api.

Kemampuan tambahan MC AI: menghindari peluru dan lingkaran skill musuh dengan menggeser badan ke samping, menjaga jarak dari musuh jarak dekat yang lambat, berlindung di bangunan bila HP rendah dan diserang musuh jarak jauh, menaiki menara dan tangga untuk mengambil item di atas, dan memburu musuh/bos yang jauh bila tidak ada tugas. Kerusakan bencana pada MC kini mengikuti situasi nyata: topan melemah menurut jarak, banjir hanya melukai bila MC terendam air, badai dan salju abadi melukai bila MC di luar bangunan.

Kebiasaan MC AI saat suasana aman: tidak langsung memungut semua barang; setelah mengambil satu barang ia memberi jeda sekitar 20 sampai 50 detik (kecuali sangat perlu, misalnya tidak punya medkit saat darah rendah atau peluru hampir habis) dan hanya mengambil yang dibutuhkan. Ia ke toko untuk membeli dan juga menjual kelebihan (senjata yang jauh lebih lemah, medkit atau granat berlebih, peluru untuk senjata yang tidak dibawa). Di sela itu ia berkegiatan santai: jalan-jalan tanpa tujuan, naik ke bukit untuk melihat pemandangan, menembak burung, hewan, dan buaya, atau naik truk berkeliling. Semua kegiatan santai berhenti begitu ada musuh, bencana, atau darahnya turun.

Pada peran ini kamu memegang satu agen (garis merah di menu; rekan AI lain terisi otomatis, biru). Karakter utama (MC) digerakkan AI dan menjalani Gelombang 1 sampai 50 seperti biasa.

- Musuh, gelombang, misi, dan bencana berpusat pada posisi MC; musuh mengincar MC dengan prioritas yang sama seperti pada permainan biasa.
- MC mengerjakan misi, memungut senjata, peluru, granat dan perlengkapan yang lebih baik, berbelanja di toko, menghindari bencana, dan melawan bos dengan menjaga jarak serta melempar granat.
- Koin dan skor dari bos dan misi dibagi dua (MC dan kamu). Kill musuh biasa memberi hadiah kepada yang membunuh. Misi membunuh dengan senjata tertentu dan menjual senjata tidak muncul pada peran ini.
- Senjata, peluru dan granat di tanah hanya diambil MC. Medkit bisa diambil keduanya. Perlengkapan dipakai bersama (siapa pun yang mengambil menaikkan levelnya).
- Jika MC tumbang: **LANJUTKAN** (boleh mengganti agen dengan koin) atau **MULAI DARI AWAL** (kembali ke gelombang 1).
- Agen pendukung (MUSTANG, SENTRA, PEBBLE, LUMIO, AUTO) melekat pada karakter utama, bukan pada TWIN. Efek MUSTANG dan LUMIO berlaku di sekitar MC; SENTRA melindungi MC dari bencana; PEBBLE dan AUTO otomatis melindungi MC saat nyawanya di bawah 20%.
- Permainan pada peran ini bisa disimpan dan dimuat.

### Serangan khusus agen yang kamu mainkan

BRUTUS, MEDIKA, KAGE, AXEL, dan VITO memakai serangan khusus yang sama saat kamu memainkannya: tiap jeda selesai, serangan pertama dengan tombol serang biasa otomatis menjadi serangan khusus (bidik musuh dalam jangkauan). Jedanya: BRUTUS lempar batu 15 dtk (damage 4, 18 m), MEDIKA suntikan 25 dtk (3,2, 16 m), KAGE shuriken 30 dtk (6, 18 m), AXEL kapak 40 dtk (6, 14 m), VITO tusuk belati 60 dtk (8, jarak 3 m). Sisa waktu jeda tampil di keterangan senjata.

## Fitur

- **Dunia:** pohon, semak, danau, genangan, dan bangunan yang bisa dimasuki (2–3 lantai, tangga, pintu, jendela, pagar bergerbang, serta menara 10 lantai).
- **Model senjata 3D:** 23 senjata (sniper, pistol, shotgun, rifle, senjata mesin, jarak dekat, granat, busur) memakai bentuk dari paket `SniperArena_Weapon_3D_Pack`, sudah dikonversi ke dalam kode game (tanpa file tambahan).
- **Cuaca dan waktu:** siang-malam, hujan, badai petir, salju, kabut, dan malam Jumat (bulan merah, kabut tebal). **Tiap gelombang = 1 hari 24 jam (2 menit)**: gel. 1 sampai 30 mulai 06.00, gel. 31 sampai 50 mulai 18.00; gelombang 0 adalah hari persiapan tanpa musuh. Pada gelombang bos jam mengikuti darah bos, dan ada gelombang penenang setelah bos gel. 10, 20, 30, 40. Cuaca khusus: gel. 17 hujan, gel. 18 gerhana, gel. 28 dan 30 mendung, gel. 31 sampai 40 hujan-kabut siang, babak 5 langit merah. Waktu dan cuaca terkunci selama permainan.
- **Bencana:** tornado, kebakaran hutan, banjir bandang, badai, dan badai salju abadi (paling banyak sekali per gelombang, berlangsung 20 sampai 35 detik; pada badai salju kecepatan gerak dan serangan semua turun 50% dan di luar bangunan kamu kehilangan 3 nyawa per detik). Ada peringatan 10 detik sebelumnya dan notifikasi saat akan berhenti. Berlindunglah di dalam bangunan.
- **Damage jatuh (semua makhluk: karakter utama, agen, hewan, musuh, bos):** damage total jatuh = 100 × (1,03^tinggi − 1) × (darah dasar ÷ 100). Setiap meter menambah damage 3% secara majemuk; damage tunggal tiap meter = 3 × 1,03^(tinggi−1) × (darah dasar ÷ 100). Contoh jatuh 20 m: darah dasar 100 total 80,61 (tunggal 5,26); darah dasar 10 total 8,06; darah dasar 1.000 total 806,1. Karakter utama berdarah dasar 100, agen dan musuh memakai darah maksimalnya, hewan 40. Berlaku untuk jatuh karena sebab apa pun: dari gedung, atap, tebing, tower, atau terbawa tornado (tornado kini juga mengangkat musuh biasa, hewan, rekan AI, dan karakter utama AI di dekat corongnya; bos tidak terangkat). Jatuh sampai 2 m diabaikan (lompatan dan turun tangga), jatuh ke air dalam tidak melukai, hantu dan makhluk terbang tidak terkena. Pengecualian: selama SENTRA hidup di tim, pasifnya melindungi karakter utama dari damage jatuh dengan parasut (berlaku untuk karakter utama saja, rekan dan musuh tetap terkena).
- **Dampak bencana:** semua bencana juga melukai musuh, bos, hewan liar, buaya, dan hewan lain (bukan hanya kamu dan rekan). Tornado mematikan yang terkena corongnya (bos hanya terluka 12 per 0,5 detik, tidak terdorong atau terbawa), kebakaran dan banjir melukai yang terkena, badai petir dan badai salju melukai pelan yang berada di luar bangunan. Rekan AI juga terkena badai petir dan badai salju di luar bangunan.
- **Banjir bandang:** diawali hujan sangat deras (lebih lebat dari hujan biasa) mulai dari peringatan 10 detik; hujan deras ini bukan bencana, hanya tanda alam sebelum banjir, dan berlanjut selama banjir.
- **Musuh:** 5 babak, tiap babak 10 gelombang dengan tema sendiri. Bos muncul tiap 5 gelombang. Musuh tiap babak naik bertahap dari yang paling lemah sampai bos terkuat.
  - Babak 1 Wabah Zombie: zombie, Zombie Tulang (melempar tulang), Kelinci/Rusa/Burung Zombie, Zombie Gajah, Zombie Penjagal. Bos: Cerberus, Oars.
  - Babak 2 Hutan Mutasi: monster (cepat, penyergap, racun, Monster Gajah) dan hewan mutasi (musuh gelombang, bukan ekosistem). Bos: Kebo Iwa, Minotaur.
  - Babak 3 Invasi Mesin: robot, drone, alien, laser robot, mecha robot, Robot Anjing, Robot Tank. Bos: Ultramo, UFO Raksasa.
  - Babak 4 Kebangkitan Gaib: kuntilanak, pocong, bayangan putih, tuyul, Banaspati, Kuyang (kepala wanita berambut panjang terbang dengan organ menjuntai), Gundul Pringis (kepala botak yang menggelinding), Wewe Gombel, Kuntilanak Merah, Hantu Kabut (massa kabut lebar bertangan panjang). Bos: Great Banaspati, Gendruwo.
  - Babak 5 Kiamat: campuran semua golongan. Musuh gelombang berlumur darah merah gelap yang pekat. Semua jenis musuh Babak 1 sampai 4 juga berkeliaran di peta sebagai makhluk berdarah (pasif, 25% menyerang duluan, menyerang jika diserang). Bos: Penjaga Neraka (membakar area luas), Raja Kiamat (malaikat berjubah putih bersayap dengan api putih, muncul malam, bisa terbang, memanggil semua jenis musuh, membakar sekitar dengan api putih, dan mengubah hewan menjadi zombie api putih).
  - Daftar lengkap tiap babak ada di menu Informasi (tombol i) dan di bagian Daftar Musuh di bawah.
- **Tambah rekan AI:** di mode Tim AI, setelah bos gelombang 10, 20, 30, 40, dan 50 kalah, batas tim naik 1 dan muncul pilihan menambah 1 rekan gratis (maksimal 3 sampai 8).
- **Rekan hewan kedua:** setelah bos gelombang 30 kalah, tim boleh berisi 2 rekan hewan. Skill hewan kedua punya tombol sendiri di kiri tombol skill hewan pertama (keyboard: B untuk pertama, K untuk kedua).
- **Tamat:** setelah adegan kematian Raja Kiamat (bos gelombang 50) dan tulisan tumbang, muncul ucapan selamat mewah selama 3 detik, lalu popup dengan dua pilihan: **MULAI DARI AWAL** atau **PERTARUNGAN TANPA AKHIR**. Jika memilih pertarungan tanpa akhir, muncul pilihan rekan AI (tim bertambah 1 rekan seperti bos gelombang 10, 20, 30, 40, atau ganti formasi dengan biaya) sebelum pertarungan dimulai.
- **Hewan (ekosistem):** hewan jinak (rusa, kelinci, bebek, burung, gagak) tidak menyerang. Hewan liar hidup di peta dan tampil di radar sebagai lingkaran kuning (siang: harimau, singa, beruang, ular, elang; malam: serigala, hyena, manusia serigala, kelelawar). Mereka tidak menyerang kecuali diserang, tetapi 25% bersifat agresif dan menyerang duluan. Siang: harimau, singa, beruang, ular, elang. Malam (nokturnal): serigala, hyena, manusia serigala, kelelawar. Buaya menjaga danau. Hewan mutasi di Babak 2 adalah musuh gelombang tersendiri.
- **Sungai:** sungai kini terlihat jelas (sebelumnya permukaannya menghadap ke bawah sehingga tak tampak dari atas), dengan tepi berbusa dan arus bergaris. Ada 6 bebek dan 2 buaya yang tinggal di sungai (lebih jarang dari danau); buaya sungai tetap berada di alur sungai.
- **Penanda lingkaran merah saat memainkan agen:** muncul hanya pada sasaran yang memang bisa diserang agen itu. Contoh: AXEL, BRUTUS, KAGE, MEDIKA, MR-WO, AUTO tidak menandai musuh terbang; CAPING hanya menandai musuh terbang; MYRIL hanya menandai musuh berdarah darat; hantu bisa ditandai oleh agen yang bisa menyerangnya, termasuk yang berada di balik tembok.
- **Simbol peta (radar dan peta penuh):** kamu segitiga putih, rekan AI segitiga kuning. Hewan jinak lingkaran abu-abu, hewan buas lingkaran kuning, musuh lingkaran oranye, bos lingkaran merah. Senjata kotak penuh (sniper biru, pistol kuning, shotgun merah, machine gun hijau, rifle pink, jarak dekat abu-abu) dan peluru kotak kecil tepian saja dengan warna yang sama. Medkit tanda + merah, granat (ledak dan asap) tanda + kuning, perlengkapan tanda + oranye. Bencana lingkaran merah terang tepian saja, misi lingkaran ungu berkedip. Danau dan sungai area biru muda transparan, hutan area hijau terang transparan, bangunan kotak coklat muda transparan seukuran denahnya (makin tinggi makin pekat), tower kotak yang sama dengan huruf T coklat gelap, toko ikon rumah merah.
- **Efek suara:** hewan jinak, hewan buas, musuh, bos, tembakan musuh, rekan AI, serangan yang mengenai pemain, dan bencana punya suara berbeda yang pendek dan pelan (tanpa dengung terus-menerus, dibatasi 5 suara sekaligus dan ada jeda per jenis). Tombol "Efek suara" di bawah tombol Suara menyalakan atau mematikannya (tersimpan).
- **Menu dan simpan:** tombol jeda membuka Menu: Lanjutkan, Permainan baru, Simpan permainan (3 slot), Buka permainan, Pengaturan (Suara, Efek suara, Getar, Kualitas grafis), dan Informasi. Tombol ✕ di kanan atas menutup menu dan kembali ke game. "Buka permainan" juga ada di menu awal. Simpanan berisi gelombang, skor, koin, senjata, peluru, perlengkapan, tim, posisi, dan peta (peta dibuat dari benih, jadi sama persis saat dibuka; jika berbeda halaman dimuat ulang otomatis). Musuh dan barang di tanah dibuat ulang saat dibuka. Disimpan di penyimpanan browser perangkat ini.
- **Rekan AI lebih cerdas:** di semua tingkat kesulitan, rekan AI memilih sasaran yang tepat (musuh yang mudah dihabisi dan yang sesuai jangkauan senjatanya lebih dulu), menghindari lingkaran api, api hutan, dan topan, berlindung di balik bangunan atau benda saat menembak dari jauh, mundur saat darahnya rendah, dan penembak berdarah kecil mundur sebentar setelah menyerang. Yang berdarah besar maju menarik serangan musuh, KAGE menyerang lalu lari, dan AURIX mengincar musuh utama lebih dulu. Penembak menjaga jarak di belakang tank, KAGE memakai skill saat musuh berkumpul, dan rekan berdarah rendah berlari ke MEDIKA. Rekan juga mencari, mengambil, dan memakai Medkit saat darahnya di bawah 50%. Saat terlalu jauh, rekan berlari kembali ke arahmu lewat pohon dan semak, tidak lagi menghilang lalu muncul di dekatmu.
- **Suara senjata:** tiap senjata api punya letusan sendiri. Sniper keras dengan gema panjang (AWP paling berat, Kar98k tajam, M24 tipis), 50 Cow dan HMG M2 paling dalam, Desert Eagle berat, Glock dan USP kecil, shotgun lebar dan berat (Remington dan SPAS-12 ada bunyi pompa), rifle dibedakan nada (AK dalam, M4A1 sedang, FAMAS tinggi), MP5 pendek dan ringan.
- **Truk:** ada 1 truk (ikon mobil di peta) di dekat titik awal, dan jalan cokelat transparan yang landai (tidak banyak berkelok) melintasi peta. Dekati truk: tombol lompat jadi ⬆ naik, di dalam jadi ⬇ turun; di dalam truk senjata tidak bisa dipakai, serang lewat tabrakan. Pemain dan rekan AI (maks 4, bukan hewan) bisa naik. Kecepatan 120% kecepatan lari. Pemain tidak bisa memakai senjata di truk; hanya rekan jarak menengah-jauh (HA-YHA, SENA, RUMI, JAGRA, TWIN) yang menembak dengan akurasi -60%. Darah truk 80, hanya musuh jarak jauh yang melukai truk. Di POV Mata truk memakai bingkai besi di tepian layar (tanpa kaca yang menutupi) plus spion atas kecil yang menampilkan area belakang, dan menabrak tong merah meledakkannya (truk terkena damage tabrakan + ledakan). Truk juga bisa ditembak dari luar (dari jauh sekalipun) untuk meledakkannya dekat bos. Menabrak musuh atau hewan memberi damage 0 sampai 12 sesuai kecepatan dan truk ikut terluka sebesar itu; menabrak pohon atau bangunan hanya melukai truk. Saat darah truk 0, hitung mundur 5, 4, 3, 2, 1, 0 untuk turun dan menjauh sebelum meledak (damage 50 ke siapa pun dalam radius 10 m: pemain, rekan AI, hewan, musuh, dan bos, jadi bisa dipakai sebagai bom melawan bos); truk lalu muncul lagi 120 detik kemudian.
- **Misi sampingan:** generator, jimat, tong meledak, buru hantu, dan buru mesin. Lokasinya ditandai di peta radar.
- **Perlengkapan (4 jenis, level 1–3, tiap pungutan menaikkan 1 level):**
  - Shoes: kecepatan +10% / +25% / +50%.
  - Vest: damage musuh ke badan dan bencana -10% / -25% / -50%.
  - Helm: damage musuh ke kepala -10% / -25% / -50%, waktu reload -10% / -25% / -50%.
  - Glasses: bidikan dan goyangan -10% / -25% / -50%; level 2 sedikit auto aim, level 3 auto aim. Setelah tembakan pertama mengenai musuh, arah tembakan ikut mengikuti musuh itu (selama 2,5 detik sejak kena terakhir); makin tinggi level Glasses, makin tepat dan makin kuat mengikuti.
  - Ikon dan levelnya tampil di kanan bawah, di bawah tombol isi ulang. Medkit memulihkan 50% nyawa.
- **Rekan AI (maks 3, tiap tipe sekali):**

| Tipe | Peran | Kelebihan | Kelemahan |
|---|---|---|---|
| BRUTUS | Raksasa hijau bercelana pendek | Darah 350%, gerak, serangan, dan damage hanya 40%. Paling diincar setelah BUNGLO yang berubah (di atas Bravo) | Tidak bisa melawan musuh jarak jauh |
| AURIX | Elang emas | Tombol kemampuan (bersama BUNGLO): pusaran angin 10 detik radius 13 m, musuh terdorong keluar dan yang mencoba masuk kehilangan 5% dari darahnya yang tersisa per detik. Cooldown 120 detik (berkurang Helm) | Darah 80%, hanya diserang musuh jarak jauh dan terbang. |
| TWIN | Kembaran pemain | Memanah (reload 3x lebih lama), mengerjakan misi: genset, jimat, tong | Bisa diserang, kena damage bencana, darah 100% |
| MEDIKA | Perawat berpisau | Saat kamu diam (tidak bergerak/menyerang/terkena serangan) menyembuhkan kamu dan tim 1% per detik | Hanya jarak dekat, diincar setelah Bravo dan Axel, darah 60% |
| MUSTANG | Hewan pembawa | Slot senjata 10, peluru x4, rekan lain +20% gerak dan jeda serang −10%, tidak bisa mati dan tidak diserang | Tidak menyerang |
| HA-YHA | Sniper berpakaian hitam, 50 Cow, bersembunyi di semak saat musuh mendekat | Sangat akurat di jarak jauh | Reload lama, tidak bisa jarak dekat, darah 80% |
| SENTRA | Robot anti bencana | Perahu banjir, pagar anti tornado, shield badai, anti petir, parasut otomatis; damage bencana berkurang 60% | Tidak bisa melawan musuh, darah 120% |
| BRAVO | Tentara, Remington 870 dan pentungan | Ahli jarak dekat sampai menengah, darah 150% | Lemah di jarak jauh, paling diincar musuh |
| KAGE | Pendekar pedang berpakaian merah | Tim menghilang 5 detik (cooldown 120 detik, berkurang oleh Helm) | Pedang juga menyerang musuh bersenjata jarak jauh, tetapi harus mendekat dulu dan berisiko terkena tembakan lebih dulu; darah 80% |
| AXEL | Pegulat berkapak besar | Damage tim +15% (ke hantu −15%), damage diterima tim −10% | Serangan lambat, diincar setelah Bravo, darah 125% |
| AUTO | Robot humanoid, darah 150% | Menyatu menjadi armor 15 detik saat nyawamu di bawah 20%: musuh melukai Auto, kamu pulih 1 HP per detik dan damage +50% | Kecepatan 75%, tidak bisa lari, cooldown 100 detik |
| PEBBLE | Awan abu-abu di atas kepala | Saat nyawamu di bawah 20%, tim dalam 12 m berlindung 15 detik; serangan musuh dipantulkan 100% di detik 1, turun ke 0% di detik 10, lalu hanya melindungi | Tim tidak bisa menyerang atau disembuhkan di dalam, cooldown 90 detik |
| BOUNCE | Bola hitam putih yang melontarkan tubuhnya ke musuh lalu menggelinding balik, darah 50% | Damage naik 10% berlipat tiap kill (20 tumpukan), menghindar 35%, kritis 35% | Jarak menengah (sampai 13 m), rapuh |

  Musuh dan bencana menyerang rekan juga. Rekan yang gugur kembali setelah 40 sampai 60 detik. Peluru rekan tidak habis. Shoes, Vest, Helm, dan Glasses milikmu ikut menguat rekan (kecepatan, daya tahan, reload, akurasi).
- **Musuh jarak menengah dan jauh:** Laser Robot dan Alien (siang-malam); Mecha Drone, UFO, dan Penyihir kini menjadi bos.
- **Slot senjata:** maksimal 5 senjata termasuk Pisau dan Busur (10 jika membawa MUSTANG). Busur permanen dan tidak bisa dijual. Pisau boleh dijual. Peluru dibatasi per jenis (Pistol 250, Rifle 240, Sniper 40, Shotgun 60, MG 400), naik 4x lipat jika membawa MUSTANG.
- **Toko:** membuka toko otomatis menjeda game. Semua senjata, peluru, granat dan Medkit dijual dari termurah ke termahal. Setiap barang punya tombol Beli dan Jual. Jual hanya aktif untuk barang yang kamu punya, dengan harga 50% dari harga beli.
- **Granat:** dua tombol bulat kecil di kiri tombol isi ulang, dengan angka sisa granat. Granat ledak memberi damage area. Granat asap membuat musuh bingung dan tidak bisa melihat selama berada di dalam asap. Granat tersebar acak di peta. Tombol abu-abu jika kosong.
- **Saat kalah:** pilih LANJUTKAN (tetap di tempat, nyawa penuh, tapi semua senjata api, peluru, dan perlengkapan hilang) atau MULAI DARI AWAL. Dengan LANJUTKAN semua rekan AI hidup lagi dan muncul pilihan rekan: tiap rekan baru berbiaya 50 koin x nomor gelombang (gelombang 1 = 50, gelombang 50 = 2.500), tanpa ganti gratis.
- **Scope:** Assault Rifle 3x (satu tombol). Sniper 3x lalu 9x, tekan lagi untuk kembali normal. Damage semua senjata api sudah dinaikkan 150%.
- **Efek:** getaran HP saat terluka dan terkena bencana, penglihatan berkurang di asap, kabut, dan badai, bercak darah saat sekarat, kilat terang saat petir dekat.
- **Kontrol:** layar sentuh, keyboard dan mouse, serta kontroler (gamepad) USB atau Bluetooth.
- **POV:** pandangan mata atau pandangan belakang avatar (tubuh terlihat).

## Senjata

Peluru dibagi per kategori (Pistol, Assault Rifle, Sniper, Shotgun, Machine Gun). Tiap senjata punya mode tembak, kapasitas magasin, waktu reload, damage, dan jarak efektif sendiri. Di luar jarak efektif, damage berkurang.

| Kategori | Senjata | Mode tembak | Magasin | Reload | Damage | Jarak |
|---|---|---|---|---|---|---|
| Awal | Busur | 1 panah, jeda pasang 1,5 dtk | ∞ | – | Normal | Pendek–menengah |
| Jarak dekat | Pisau, Pedang, Pentungan Bisbol, Kapak Besar, Tongkat Panjang | Ayun | – | – | Normal–Sangat tinggi | Dekat |
| Pistol | Glock 17 | Semi | 17 | 1,4 dtk | Rendah | Pendek |
| | Desert Eagle | Semi | 7 | 1,9 dtk | Tinggi | Pendek–menengah |
| | USP Tactical | Semi | 12 | 1,5 dtk | Normal | Pendek–menengah |
| Assault Rifle | AK-47 | Otomatis / semi | 30 | 2,5 dtk | Tinggi | Menengah |
| | M4A1 | Otomatis / semi | 30 | 2,0 dtk | Normal | Menengah–jauh |
| | FAMAS | Burst 3 / semi | 25 | 2,2 dtk | Normal | Pendek–menengah |
| Sniper | AWP | Bolt | 5 | 2,8 dtk | Sangat tinggi | Jauh–sangat jauh |
| | Kar98k | Bolt | 5 | 3,0 dtk | Tinggi | Menengah–jauh |
| | M24 | Bolt | 5 | 2,6 dtk | Tinggi | Jauh–sangat jauh |
| | 50 Cow (.50 BMG) | Semi | 10 | 3,0 dtk | Sangat tinggi | Jauh–sangat jauh |
| Shotgun | SPAS-12 | Pump / semi | 8 | 2,6 dtk | Tinggi | Pendek |
| | Remington 870 | Pump | 6 | 2,4 dtk | Tinggi | Pendek |
| | AA-12 | Otomatis | 20 | 3,0 dtk | Normal | Pendek |
| Machine Gun | MP5 SMG | Otomatis / semi / burst | 30 | 1,9 dtk | Rendah | Pendek–menengah |
| | LMG M249 | Otomatis | 100 | 3,0 dtk | Normal | Menengah–jauh |
| | HMG M2 Browning | Otomatis | 100 | 3,0 dtk | Tinggi | Menengah–jauh |

## Kontrol

### Layar sentuh
Tombol di layar: joystick analog di kiri bawah (geser sedikit = jalan pelan, geser penuh = cepat), lompat, tembak, isi ulang, ganti senjata, scope, lari, senter, meditasi, Medkit, toko, jeda, dan mulai ulang. Geser layar untuk membidik. Ketuk teks senjata di kiri atas untuk mengganti mode tembak.

### Keyboard dan mouse

| Tombol | Fungsi |
|---|---|
| ↑ ↓ | Maju / mundur |
| ← → | Menoleh |
| Spasi | Tembak |
| Shift | Lompat |
| N | Peta penuh (ketuk lagi untuk kembali) |
| Z (tahan) | Lari (1,5× lebih cepat, memakai stamina) |
| C atau B (tahan) | Meditasi: memulihkan nyawa, tidak bisa bergerak atau menembak |
| R | Isi ulang |
| Q | Ganti senjata |
| 1–8 | Pilih jenis senjata (8 = Busur) |
| X | Ganti mode tembak |
| E | Scope |
| F | Senter |
| G | Granat ledak |
| Y | Granat asap |
| H | Medkit |
| T | Toko |
| V | Ganti POV (mata / tubuh) |
| M | Matikan / nyalakan suara |
| Esc atau P | Jeda (hanya Lanjutkan dan Mulai awal, mulai awal meminta konfirmasi) |

Kualitas **Grafis** (Tinggi, Sedang, Rendah) dipilih di menu awal. **Jarak gambar:** semua jangkauan serang senjata (pemain, rekan, dan musuh) dikurangi 20% (kecuali pisau dan senjata jarak dekat), jadi senjata terjauh 50 Cow turun dari 300 m menjadi 240 m. Game menggambar sampai 250 m (jangkauan terjauh + 10 m) hanya di arah depan pemain; ke samping jaraknya menyempit dan di belakang hanya 50 m (90 m di dalam truk). Di luar area itu tanah, bangunan, pohon, musuh, hewan, dan barang tidak digambar (hanya penanda di peta). Tanah dipecah menjadi petak, dan pohon, semak, serta bangunan hanya digambar di arah pandang. Di HP, game otomatis dibatasi 30 FPS dan resolusi render diturunkan sesuai grafis (Tinggi 100%, Sedang 85%, Rendah 70%; HUD tetap tajam). Tingkat grafis juga mengatur bayangan dan jumlah partikel: Tinggi (bayangan sampai 48 m, partikel darah, percikan, dan asap 100%, hujan dan salju penuh), Sedang (bayangan sampai 28 m, partikel 60%, hujan dan salju 60%, noda darah di tanah maksimal 55), Rendah (tanpa bayangan matahari, partikel 30%, hujan dan salju 30%, noda darah maksimal 25). Saat jeda atau menu, render turun ke sekitar 9 FPS. Musuh jauh (>75 m) diperbarui lebih jarang. Tombol **Hemat baterai** (di HP: resolusi x0,9 dan bayangan mati) dan **Suara** ada di sisi layar di bawah tombol Getar. Bayangan hanya digambar di sekitar pemain, dan asap kebakaran hutan hanya terasa dekat api.

| Roda mouse | Maju / mundur |
| Klik kiri tahan + geser | Membidik |
| Klik kanan | Tembak |

### Kontroler (gamepad)
Stik kiri jalan (LB lempar granat ledak, atau asap jika ledak habis), stik kanan membidik, **RT** tembak, **LT** scope, **A** lompat, **B** meditasi (tahan), **L3** lari (tahan), **X** isi ulang, **Y** atau D-pad kanan ganti senjata, D-pad kiri senjata sebelumnya, D-pad atas Medkit, D-pad bawah senter, **LB** granat, **RB** mode tembak, **R3** ganti POV, **Back** toko, **Start** jeda. Menu bisa dinavigasi dengan D-pad dan A.

> Kontroler hanya terdeteksi jika game dibuka langsung di browser (bukan di dalam pratinjau yang melarang akses gamepad).

## Tips bertahan

- Masuk ke dalam bangunan saat tornado, banjir, atau badai. Naik ke lantai 2 saat banjir.
- Jatuh dari ketinggian lebih dari sekitar 4 m melukai kamu.
- Setelah terluka ada jeda 1 detik sebelum luka berikutnya.
- Nyawa tidak pulih sendiri. Pakai Medkit atau meditasi.
- Lari bisa menghindari hampir semua musuh darat, tetapi stamina terbatas.
- Senter melukai hantu.

## Menjalankan secara lokal

Tidak perlu build. Unduh `index.html` lalu buka di browser, atau jalankan server sederhana:

```bash
python3 -m http.server 8000
# buka http://localhost:8000
```

## Teknologi

- HTML, CSS, dan JavaScript dalam satu file
- [three.js](https://threejs.org/) r128 (dimuat dari cdnjs)
- WebAudio untuk suara sintetis, Vibration API dan Gamepad API untuk getaran dan kontroler

## Lisensi

Belum ditentukan. Tambahkan berkas `LICENSE` jika ingin membagikannya secara terbuka.


**Semak:** hanya muat 1 orang (pemain atau 1 rekan AI). Jika HA-YHA sudah bersembunyi di semak, pemain tidak bisa masuk semak itu. SENTRA memakaikan mantol pelindung saat kebakaran hutan; damage kebakaran tetap ada tetapi berkurang 60%, sama seperti bencana lain.

**Tombol informasi (i):** tombol bulat kecil di kanan atas peta. Isinya 15 slide bergambar (geser dengan ◀ ▶): kontrol, senjata, peluru & item, perlengkapan, tim AI, musuh, bos, simbol peta, misi, bencana, dan lainnya. Gambar senjata, musuh, dan rekan AI dirender dari model 3D game. Saat panel terbuka, game berhenti. Di menu pilih rekan hanya tampil nama; penjelasan lengkap ada di tombol (i).

**Misi tambahan:** naik ke atap tower terdekat (tower tengah atau bangunan beratap); bunuh 3 musuh dengan senjata tertentu; jual senjata tertentu ke toko; kumpulkan 3 perlengkapan (jadi level 3). Untuk senjata dan perlengkapan, TWIN bisa mencari dan menyerahkannya kepadamu (perlengkapan langsung terpasang); membunuh dan menjual dilakukan pemain. TWIN diincar musuh setelah Bravo, Axel, dan Medika. Jarak antar bencana kini 2x lebih lama.

**Batas jarak rekan AI dari pemain (meter):**

| Rekan | Jarak maks |
|---|---|
| BRUTUS | 16 |
| MUSTANG | 8 (selalu mengikuti) |
| HA-YHA | 18 (hanya bersembunyi di semak dalam 20 m darinya dan dalam batas jaraknya; tanpa semak tidak bisa bersembunyi) |
| SENTRA | 8 |
| BRAVO | 14 |
| KAGE | 18 |
| AXEL | 12 |
| AURIX | Elang emas | Tombol kemampuan (bersama BUNGLO): pusaran angin 10 detik radius 13 m, musuh terdorong keluar dan yang mencoba masuk kehilangan 5% dari darahnya yang tersisa per detik. Cooldown 120 detik (berkurang Helm) | Darah 80%, hanya diserang musuh jarak jauh dan terbang |
| TWIN | 26 (hanya mengerjakan misi yang targetnya dalam jarak ini dari pemain) |
| MEDIKA | 8 |
| AUTO | 12 |
| PEBBLE | 3 (di atas kepalamu) |
| BOUNCE | 14 |

Rekan tidak mengejar musuh melewati batas ini; jika terlalu jauh mereka kembali ke dekat pemain. Tombol tembak dipindah ke bawah tombol senter dan lari.

**Musuh Monster** sekarang berbentuk humanoid bertanduk yang berdiri seperti manusia.

**Rekan AI tambahan:**

| Rekan | Darah | Kemampuan |
|---|---|---|
| BUNGLO | 60% | Bunglon, kecepatan 70% pemain, menyerang dengan lidah (damage pisau, jeda 1,5 detik), paling terakhir diincar musuh. Tombol bulat 🦎 di kiri granat ledak (muncul jika memilih BUNGLO, atau tekan B): berubah menjadi kamu 12 detik, memakai semua senjatamu dengan kecepatan, damage, jeda tembak, reload, dan darah 120%, memakai pelurumu (pindah senjata jika habis). Saat berubah dia paling diincar musuh (di atas Bravo), petir, dan tornado. Cooldown 120 detik. |
| VITO | 100% | Berjas hitam. Pendapatan koin (musuh dan misi) dan harga jual barang naik 50% selama hidup, bisa jual beli di mana saja. Pistol Colt M1911 (damage 4, tembak tiap 4 detik) dan belati saat musuh terlalu dekat (damage 8, cooldown 60 detik). Jarak maks 16 m. |

| MYRIL 🐾 | 80% | Kera ekor sangat panjang berbulu merah maroon, bergerak melompat seperti anjing. Cakar damage 8, jeda 6 detik. **Skill (cooldown 60 detik, tombol hewan B/K):** meloncat ke punggung musuh darat atau hewan buas yang darahnya paling banyak yang punya darah (zombie, mutan, alien, monster; tidak bisa ke hantu, robot, atau drone) dan menghisap darah 4 damage per detik sampai habis. Ke bos juga bisa, tetapi menempel maksimal 20 detik lalu lepas sendiri. 50% darah yang terhisap dibagi rata untuk MYRIL dan semua anggota tim (karakter utama dan seluruh agen AI, termasuk agen yang kamu mainkan). Musuh yang digigit tidak bisa menyerang MYRIL (musuh lain bisa). MYRIL lepas jika menerima total 20 damage (akumulasi luka, bukan selisih darah); luka itu ikut mengenai musuh yang digigit. |
| MR-WO | 40% | Pria gemuk berjas dan celana pendek hitam, berpeci hitam bentuk tabung, bertumpu pada tongkat. Tank jarak pendek: damage 2 per detik, prioritas diincar musuh setara AXEL. Tiap kali gugur lalu kembali, darah dan damage naik 20% dari sebelumnya (bertumpuk). |

Jarak maks dari pemain: BUNGLO 10 m, VITO 16 m, MYRIL 12 m, MR-WO 10 m.

**Rekan hewan** (MUSTANG, AURIX, BUNGLO, WEBRA, SPIKO, MYKRO) hanya boleh dipilih satu. AURIX dan BUNGLO memakai satu tombol kemampuan yang sama (kiri granat ledak, atau tombol B); MUSTANG pasif tanpa tombol.

**Kekuatan musuh:** darah dan damage musuh 2x lipat dari sebelumnya; damage musuh naik 4% tiap gelombang (maksimal +100%). Damage bencana tidak ikut berubah.

**Slide Kontrol & Tampilan** pada tombol (i) kini berupa gambar mini layar bernomor dengan keterangan di bawahnya.

## Peta Dunia
Peta seluas 480 × 480 m. Bukit tinggi bertebing jurang di barat laut punya danau di puncaknya; air terjun mengalir ke danau di kaki bukit, lalu sungai panjang membawanya ke danau berpulau di tenggara. Jalur landai bukit ada di sisi seberang tebing. Vegetasi beragam (akasia, baobab, willow, cemara tinggi, bambu, maple, pakis, semak bunga, alang-alang, jamur) dan bangunan baru (zigurat, menara kayu, kincir angin, gereja, lumbung, benteng, lingkaran batu, obelisk, perkemahan, jembatan).

**Toko:** ada 4 bangunan toko, masing-masing di tengah satu dari 4 persegi sama besar pembagi peta (tidak di pinggir). Tombol toko hanya aktif di dalamnya.

**Benda di peta:** jumlah senjata, peluru, Medkit, granat, dan perlengkapan 3 kali lipat dan tersebar merata di seluruh peta. Benda yang tidak segera diambil menghilang (sekitar 70 sampai 150 detik) dan muncul tiba-tiba di tempat acak lain, seperti game FPS. Tiap permainan dimulai, semua benda disebar ulang di tempat acak yang berbeda. Jumlah senjata, peluru, granat, dan perlengkapan mengikuti kesulitan: Mudah 1,5 kali, Normal 1 kali (jumlah dasar), Susah 0,5 kali (Medkit tidak berubah). Tong, semak, rumput, dan tanaman kecil lain juga ditata ulang di lokasi acak setiap permainan baru, disebar merata ke seluruh peta. Di Susah pun semua jenis senjata tetap tersedia (tiap senjata selalu muncul setidaknya satu di peta), dan penyebaran senjata dibuat merata antarjenis.

**Peta penuh:** ketuk bagian tengah radar (atau tekan N di keyboard). Game dijeda dan tampil peta utuh: air (danau dan sungai, biru transparan), air terjun, bukit, bangunan, toko (rumah merah), tower (T putih = tower tengah, T jingga = gedung 10 lantai), benda, musuh, rekan, dan posisimu. Ketuk lagi untuk kembali bermain.

**Tombol lompat:** kini di kanan atas tombol isi ulang, ukuran 80% dari sebelumnya, berikon orang melompat.

## Peringkat Agen (terkuat sampai terlemah)

Peringkat ini penilaian saya dari angka di kode dan hasil simulasi: kontribusi damage ke musuh dan bos, perlindungan tim, kegunaan khusus (ekonomi, bencana, hantu), serta ketahanan. Peringkat bisa berubah mengikuti situasi, jadi tiap agen diberi kemungkinan naik dan turun beserta alasannya. Ini bukan aturan permainan, hanya panduan memilih formasi.

**Tingkat kesulitan penggunaan:** *Mudah* = otomatis atau pasif, tinggal pilih. *Sedang* = ada syarat posisi atau tombol skill yang perlu ditekan di saat yang tepat. *Sulit* = bergantung pada kondisi dan keputusanmu.

| No | Agen | Mengapa kuat atau lemah | Bisa naik ke | Bisa turun ke | Kesulitan |
|---|---|---|---|---|---|
| 1 | MUSTANG | Tidak bisa mati dan tidak diserang; rekan +20% gerak dan jeda serang −10%, slot senjata 10, peluru x4. Menguatkan seluruh tim tanpa risiko apa pun (terlalu kuat). | Tetap 1 | 3, jika senjata dan pelurumu sudah melimpah | Mudah |
| 2 | AXEL | Damage seluruh tim +15%, damage diterima tim −10%, darah 125%, pukul 6 damage/dtk. Efeknya ke semua orang sekaligus. | 1, jika timmu berisi banyak penyerang | 6, saat musuh hantu mendominasi (damage ke hantu −15%) | Mudah |
| 3 | AURIX | Pusaran 10 dtk radius 13 m: 5% darah tersisa per detik ke semua musuh (sekitar 40% darah bos, termasuk hantu dan mesin). Persentase, jadi makin kuat melawan bos (cenderung terlalu kuat). | 1, di gelombang bos | 10, jika musuh banyak yang terbang jauh atau slot hewan terpakai | Sedang |
| 4 | BUNGLO | Berubah jadi kamu 12 dtk dengan senjata dan peluru tanpa batas, statistik 120%. Kekuatannya ikut senjatamu. | 2, jika kamu membawa senjata kelas atas | 14, jika senjatamu lemah (darah hanya 60%) | Sulit |
| 5 | HA-YHA | 18 damage per tembakan sampai 100 m (kepala x2,4), bersembunyi di semak. Pembunuh bos jarak jauh. | 3, jika semak banyak dan musuh jarang mendekat | 13, jika musuh cepat menempel dan semak sedikit | Sedang |
| 6 | CAPING | Pusaran 20 dtk (kena semua musuh, bos, dan hewan sekitar): 5% darah tersisa yang menurun ke 0%, sekitar 39% darah per pusaran. Lempar diri hanya ke musuh udara, sehingga kuat bila ada pengatur musuh bergerombol. | 3, di gelombang bos dengan pasukan | 20, melawan satu sasaran tanpa kerumunan | Mudah |
| 7 | SENTRA | Damage semua bencana berkurang 60% (25% kemungkinan berkurang 80%), perahu, pagar, shield petir, parasut. Tidak melawan musuh; tak tergantikan di gelombang bencana. | 3, di gelombang penuh bencana | 20, di gelombang bos tanpa bencana | Mudah |
| 8 | PEBBLE | Tidak bisa mati; saat nyawamu <20%, tim berlindung 15 dtk dan serangan dipantulkan (100% turun ke 0%). Penyelamat terakhir. | 3, di tingkat sulit | 14, di tingkat mudah (jarang terpakai) | Mudah |
| 9 | SENA | Sniper tanpa reload, 13 damage per 2 dtk, akurasi 85%, mengincar bos lebih dulu. Stabil di 25–80 m. | 6, di gelombang bos | 15, jika musuh sering menempel | Mudah |
| 10 | KAGE | Pedang cepat (sekitar 6,9 damage/dtk) kini juga ke penembak jarak jauh; tim menghilang 5 dtk dan +20% gerak. | 6, di gelombang musuh dekat yang ramai | 16, melawan banyak penembak (harus mendekat dan terkena tembakan) | Mudah |
| 11 | FELOUR | Sayap penyembuh: 5 HP/dtk tim 8 dtk, dan mengangkut karakter utama kabur saat nyawa <15%. Satu-satunya penyelamat MC dari dekat kematian. | 6, di peran Agen Pendamping (MC sering sekarat) | 19, jika MC jarang terluka | Mudah |
| 12 | TWIN | Menyelesaikan misi, koin misi +50%, peluang 40% senjata mahal. Penghasil ekonomi terbaik. | 5, di gelombang awal sampai tengah | 18, di gelombang akhir saat misi sudah sedikit | Mudah |
| 13 | MYRIL | Sedot darah 4 damage/dtk dari musuh berdarah (bos maksimal 20 dtk), 50% hisapan menyembuhkan seluruh tim. Penyembuh sekaligus penyerang. | 8, di gelombang bos atau musuh besar | 20, jika tidak ada musuh berdarah darat | Mudah |
| 14 | BRAVO | Darah 150%, shotgun (sekitar 6 damage/dtk), paling sering diincar sehingga melindungi pemain. | 9, di gelombang banyak musuh dekat | 19, melawan musuh jarak jauh | Mudah |
| 15 | GAJARA | Getaran Tanah 10 damage area, pukulan 2x lebih cepat 8 dtk, damage hewan musuh ke tim berkurang 40% (termasuk hewan zombie dan mutasi). Gerak lambat (70%). | 8, di gelombang hewan | 20, di gelombang tanpa hewan | Sedang |
| 16 | MYKRO | Merasuki musuh berdarah terkuat (bukan bos): darah 500% dan damage 250% 11 dtk, hewan udara membuatnya terbang. Kelinci aslinya sangat rapuh. | 9, jika ada musuh kuat nonbos | 24, jika tidak ada sasaran yang cocok | Sulit |
| 17 | MEDIKA | Menyembuhkan tim 0,5%/dtk (3% saat kamu diam), pisau 4 damage/dtk, darah 60%. Kini bersaing dengan FELOUR dan MYRIL. | 11, di tingkat sulit | 22, jika tidak ada yang terluka | Mudah |
| 18 | VITO | Satu-satunya yang bisa jual beli di mana saja dan koin serta harga jual +50%. Damage kecil (sekitar 1/dtk) tetapi tak tergantikan untuk ekonomi. | 12, jika kamu sering kekurangan koin | 24, jika koin sudah melimpah | Mudah |
| 19 | JAGRA | Karabin otomatis stabil (4 damage/dtk, 8–30 m). Tidak punya kelebihan khusus. | 14, jika kamu butuh damage tambahan | 22, jika ada penyerang lain yang lebih kuat | Mudah |
| 20 | RUMI | Tiga proyektil energi (9 damage jika semua kena) tiap 2,2 dtk, percikan 2 m, kena udara dan darat. | 15, melawan gerombolan | 22, melawan satu sasaran | Mudah |
| 21 | AUTO | Darah 150%; saat nyawamu <20% menyatu jadi armor 15 dtk (kamu pulih 1 HP/dtk, damage +50%). Lambat (75%). | 12, di tingkat sulit | 24, saat nyawamu jarang rendah | Mudah |
| 22 | BOUNCE | Damage dasar 1,7/dtk, naik 10% berlipat tiap kill (sampai 20 tumpukan, bisa 6,7x), menghindar 35%. Rapuh (darah 50%). | 12, di gelombang banyak musuh | 25, saat kill jarang | Sedang |
| 23 | LUMIO | Malam: hantu dalam 18 m kehilangan 4% darah tersisa/dtk; lampu menembak musuh terbang. Siang lemah. | 10, di gelombang hantu (malam) | 27, di siang hari tanpa musuh terbang | Mudah |
| 24 | MR-WO | Tank pendek: darah 40%, pukul 2 damage/dtk, tiap gugur lalu kembali darah dan damage naik 20%. | 18, jika sering gugur di permainan panjang | 26, jika jarang gugur | Mudah |
| 25 | BRUTUS | Darah 350% dan paling sering diincar, tetapi damage dan gerak hanya 40% (sekitar 1 damage/dtk). Tiap gugur lalu kembali, damage naik 1 tetapi darah turun 5%. Pasif Tameng Hidup: peluru musuh yang mengenai badannya (area +20%) terserap, satu-satunya pelindung tembakan. Penahan, bukan penyerang. | 16, jika kamu sering terjepit | 28, saat musuh jauh dan tidak ada yang diincar | Mudah |
| 26 | MBAHAKA | Air suci ke semua musuh (hantu 100%, mesin 66,7%, lainnya 33,3%; sekitar 1,7 damage/dtk) dan 25% membatalkan bencana (−35% damage jika tetap terjadi). | 14, di gelombang hantu dengan bencana | 28, tanpa hantu dan bencana | Mudah |
| 27 | SPIKO | Duri 1,5 damage/dtk dan Duri Badai 6 dtk (sekitar 21 damage per musuh). Serangan biasa lemah, 120 dtk cooldown. | 19, di gelombang gerombolan | 29, jika musuh tersebar | Sedang |
| 28 | WEBRA | Tidak ada damage: jaring menahan musuh diam (bos 3 dtk), hantu hanya melambat 40%. Jatuhkan Terbang: musuh terbang yang terjaring jatuh ke tanah dan tidak bisa terbang 8 dtk (satu-satunya penjatuh musuh udara). | 21, di gelombang gerombolan besar | Tetap 28 | Sedang |
| 29 | LUNA | Kucing kecil: 3 damage per 3 dtk (tiap kena damage naik 5% dan gerak 3% berlipat, maks 50 tumpukan), gerak 60%, darah 50%. Pasif Tanda Pemburu: musuh yang ditandai menerima +25% damage dari semua sumber (unik). | 20, jika sering kena beruntun | Tetap 29 | Mudah |
| 30 | CABBAGE | Tank penahan: kubis kecil 3 damage per 3 dtk (20 m, darah 40). Saat mati berubah jadi kobis raksasa 30 dtk (6 damage per 1,5 dtk, 38 m, darah 160); waktu habis = kembali kecil seketika, gugur sungguhan hanya jika darah raksasa habis. Darah dasar kecil turun 10% tiap mati. | 21, jika sering jadi raksasa | Tetap 30 | Sedang |

## Online (tahap 1: lobi dan room)
Saat game dibuka muncul pilihan **OFFLINE** (bermain sendiri seperti biasa) dan **ONLINE**.

- **Masuk online:** isi nama pemain dan **PIN**. PIN disimpan di database Supabase milikmu dan diperiksa oleh server, bukan di kode game. Ganti PIN dengan `update app_cfg set v = '654321' where k = 'pin';` di SQL Editor Supabase.
- **Daftar room:** menampilkan nama room, host, kesulitan, aturan peran, dan jumlah pemain. Ikon gembok berarti room pakai kode.
- **Kode join:** tiap room baru mendapat kode 6 angka yang hanya diketahui host dan orang yang diberi tahu. Kode salah berarti tidak bisa masuk. Host bisa memilih room terbuka tanpa kode.
- **Buat room (pengaturan host):** tingkat kesulitan, aturan peran (Bebas, Semua MC, atau 1 MC + agen pendamping), jumlah rekan/agen per pemain (1–3), maksimal pemain (2–4), koin bersama atau pribadi, serta daftar agen yang dilarang. Pengaturan bisa diubah host selama di lobi.
- **Lobi:** daftar pemain dengan peran dan agen pilihannya, tanda siap, obrolan teks, dan tombol keluarkan pemain untuk host. Satu agen hanya boleh dipilih satu pemain dalam satu room. Pemain peran agen memainkan satu agen; pemain MC membawa rekan AI sebanyak batas room.
- **Mulai:** host bisa memulai bila semua siap dan aturan terpenuhi (mode 1 MC + agen butuh tepat 1 MC).
- **Perlengkapan online:** di permainan room, senjata, amunisi, granat, medkit, dan perlengkapan yang beredar serta peluang jatuh dari musuh hanya 50% dari permainan biasa.
- **Setelah kalah atau mengulang:** kamu kembali ke lobi room (menu awal permainan tidak muncul). Jika host menutup room saat bermain, permainan jalan terus dan perlengkapan kembali normal.
- **Dunia bersama (tahap 2A):** saat host menekan Mulai, semua pemain memuat ulang halaman dengan benih dunia yang sama lalu tersambung kembali ke room secara otomatis. Peta, pohon, dan bangunan jadi sama bagi semua pemain. Game dimulai setelah semua pemain tersambung kembali (maksimal 40 detik, pemain yang tidak kembali dikeluarkan).
- **Pemain saling terlihat:** posisi dan arah tiap pemain dikirim 5 kali per detik (1 kali per detik bila diam). Pemain lain tampil sebagai model MC atau agen yang dipilihnya, lengkap dengan nama di atas kepala. Bila tidak ada kabar 12 detik, avatar hilang dan muncul pesan "terputus".
- **Musuh bersama (tahap 2B):** hanya host yang menjalankan gelombang, musuh, bos, dan bencana alam; pemain lain melihat salinan musuh (diperbarui 5 kali per detik). Tembakan pemain lain mengurangi darah musuh di host, koin dan skor kill diberikan ke pemain yang menembak. Serangan musuh ke pemain lain dikirim host ke pemain tersebut. Hewan liar dan item tetap lokal tiap pemain.
- **Skala musuh:** jumlah musuh per gelombang ×1,5 (2 pemain), ×1,75 (3 pemain), ×3 (4 pemain). Bos tetap 1 ekor dengan darah ×1,25 / ×1,5 / ×2.
- **Nyawa MC:** tiap pemain MC punya 3 nyawa. Setelah tumbang menunggu 15 detik, lalu 25 detik, lalu 40 detik untuk bangkit; setelah nyawa ketiga habis pemain menonton rekan. Tim kalah jika semua MC kehabisan nyawa. Agen pendamping bebas gugur seperti biasa selama MC hidup.
- **Lobi:** nama dan PIN selalu diminta setiap menekan ONLINE. Pilih peran dan agen (boleh diganti), lalu tekan KUNCI PILIHAN; setelah semua pemain mengunci, permainan mulai otomatis dalam hitung mundur 5 detik (batal jika ada yang membuka kunci). Host boleh menekan MULAI kapan saja tanpa menunggu kunci; tetap ada hitung mundur 5 detik (bisa dibatalkan host). Obrolan terbaca semua pemain.
- **Toko, info, dan menu jeda tidak menjeda game di mode online:** dunia terus berjalan walau host (atau pemain mana pun) membuka menu; slow-motion sinematik juga dimatikan.
- **Tema gelombang** di mode online hanya berupa notifikasi (tanpa pop-up dan tanpa menjeda host).
- **Sasaran musuh dan bos:** semua pemain beserta agen-agennya (bukan hanya host). Bantingan area bos juga mengenai semua pemain di jangkauan.
- **Hidupkan kembali:** rekan yang berdiri dalam jarak 3 m dari pemain tumbang selama 4 detik akan menghidupkannya (darah 60%), tanpa menunggu waktu tumbang habis. Nyawa yang sudah terpakai tidak kembali.
- **Skala musuh mengikuti pemain yang masih hidup:** pemain yang gugur permanen atau terputus tidak dihitung, sehingga gelombang berikutnya menyesuaikan.
- **Ping:** tekan N atau tombol 📍 di panel tim untuk menandai lokasi (tiang berwarna dan nama selama 10 detik, terlihat semua pemain).
- **Panel tim:** menampilkan nama, darah, dan status (⬇ tumbang, ☠ gugur, 📡 terputus) tiap pemain, plus tombol 🪙100 untuk mengirim 100 koin ke rekan (koin tetap pribadi).
- **Terputus:** karakter pemain yang terputus ditahan 60 detik (tidak bisa diserang, tidak dihitung dalam skala musuh); jika tersambung kembali ia lanjut, jika tidak dikeluarkan.
- **Papan skor** pemain muncul di akhir permainan (kill, skor, koin, jumlah menghidupkan rekan, jumlah tumbang).
- **Lobi:** tiap agen diberi ikon peran (🛡 tank, ✚ penyembuh, ⚔ penyerang, ✦ dukungan) dan ada ringkasan komposisi tim dengan peringatan bila belum ada penyembuh atau tank.
- **Ringan:** host hanya mengirim musuh dalam radius 200 m dari pemain mana pun, dengan laju adaptif (5 / 3 / 2,5 kali per detik menurut jumlah musuh) dan angka dipadatkan. Salinan musuh jauh dianimasikan lebih jarang dan disembunyikan di atas 210 m. Pesan jaringan dikurangi agar aman di batas gratis Supabase. Panel tim menampilkan ping (📶 ms).
- **Seru:** bonus koin tim tiap gelombang baru (15 + 2 × nomor gelombang), bonus tiap kelipatan 25 kill tim, +50 koin dan +100 skor untuk yang menghidupkan rekan, chat dalam game (tekan Enter, Esc untuk batal), dan 🏆 untuk pemain terbaik di papan skor.
- **Nyawa tim bersama (opsional, dipilih host saat membuat room):** kuota tim = 2 + 2 × jumlah pemain, tiap tumbang memakai 1 kuota dan bangkit 15 detik. Saat kuota habis, pemain yang tumbang berikutnya menonton rekan. Kuota tampil di panel tim.
- **Serangan area musuh** (sinar UFO, jeritan Dracula, bantingan bos) kini mengenai semua pemain dalam jangkauan; bencana alam berjalan di tiap pemain.
- **Host keluar atau terputus:** pemain lain mendapat layar "Permainan online berakhir" dengan skor dan gelombang terakhir, lalu bisa memulai permainan offline.
- **Jaringan lambat:** ping dikirim ke host; bila ping pemain di atas 300 ms, host memperlambat kiriman musuh (×1,6, atau ×2,5 di atas 600 ms) dan pemain tersebut mengirim data lebih jarang. Batas putus koneksi dalam permainan dilonggarkan menjadi 30 detik, dengan peringatan "Koneksi ke host lemah" setelah 6 detik. Indikator ping berwarna hijau/kuning/merah.
- **Info rekan:** banner saat rekan tumbang, gugur, atau bangkit; panel tim menampilkan jarak ke tiap rekan. Layar "Menyambung kembali" punya tombol BATAL dan MULAI TANPA YANG BELUM TERSAMBUNG.
- **Belum ada:** migrasi host (host keluar = permainan berakhir) dan masuk kembali ke permainan yang sedang berjalan setelah halaman dimuat ulang.
- **Pengaturan server:** jalankan `supabase_setup.sql` di Supabase, lalu isi `SB_URL` dan `SB_KEY` di kode game.

## Bangunan Lebih Lega dan Gerak Anti-Macet

- **Bangunan:** tinggi tiap lantai 4,6 m (langit-langit bersih 4,3 m), pintu standar 3,4 m lebar x 4,1 m tinggi, tangga 2,6 m lebar dengan 10 anak tangga. Gudang dan lumbung punya pintu lebih lebar lagi. Lubang plafon di atas tangga diperpanjang di sisi bawah supaya agen tinggi tidak membentur plafon. Agen besar seperti Brutus (monster) dan Matengga bisa masuk lewat pintu dan naik tangga di semua bangunan.
- **Bos dan musuh raksasa** (misalnya Oars, Gendboss) tetap terlalu besar untuk masuk bangunan, itu disengaja.
- **Gerak anti-macet:** hewan liar, musuh, bos, dan agen pendamping sekarang mendeteksi hambatan di depan (dinding, pohon, tong, batu, silo), memutar mencari arah yang bebas, mengikuti sisi dinding, dan keluar sendiri bila terjebak atau tidak maju. Musuh berukuran sedang memakai pintu dan tangga bangunan lewat titik rute.

## Tampilan Terbaru

- **Angka damage** di menu Info (senjata, musuh, bos) dibulatkan ke bilangan bulat, tanpa koma.
- **Peta online:** pemain lain ditandai segitiga pink muda di radar dan peta penuh (hanya pemainnya, agen pendampingnya tidak).
- **Menu pilih agen** (offline maupun online): semua tombol berwarna putih di latar gelap dengan ikon peran (🛡 tank, ✚ penyembuh, ⚔ penyerang, ✦ dukungan). Pembeda hewan dan agen aktif saat kritis dibaca di menu Info; batas pilihan tetap berlaku.
- **Tombol ← Kembali** di menu awal (kesulitan, mode, pilih agen): kembali ke pilihan peran (Karakter Utama / Agen Pendamping / Buka Permainan) supaya bisa memilih ulang.
- **Mulai dari awal / Permainan baru** (tombol kotak merah dan menu Jeda): setelah memilih Ya, halaman dimuat ulang bersih. Posisi, peta, tampilan, sisa HUD online (Ping, nama rekan), dan sambungan room semuanya kembali ke awal.
- **HP mendatar:** tombol POV, Getar, Hemat baterai, Suara, dan Efek suara diperkecil 50%.
- **HUD tim online** (nama, darah, jarak, kirim koin, Ping, sinyal) kini sangat kecil, di kanan bawah ikon perlengkapan.

## Daftar Agen AI (lengkap)

Ada 30 agen. Maksimal 3 dipilih per permainan, tiap agen sekali. Agen hewan (MUSTANG, AURIX, BUNGLO, GAJARA, WEBRA, SPIKO, MYKRO) hanya boleh satu, dan tombol kemampuannya dipakai bersama (kiri granat ledak, atau tombol B).

### Aturan umum

- **Darah:** 100% = 100 poin (nyawamu juga 100). Musuh dan bencana menyerang agen juga. Saat bencana dan kamu berlindung di dalam bangunan, semua rekan ikut masuk ke bangunan dan lantai yang sama (lewat pintu dan tangga, bila belum masuk setelah sekitar 3,5 detik mereka langsung dipindahkan ke dekatmu), tidak mengejar musuh keluar, dan tidak terkena angin topan selama di dalam. Setelah terkena serangan, agen kebal 0,5 detik. Agen gugur kembali setelah 40 sampai 60 detik di dekatmu.
- **Kecepatan:** kecepatan jalanmu 4,5 m/s (100%). Sepatu (Shoes) level 1/2/3 menaikkan kecepatan agen x1,1 / x1,25 / x1,5.
- **Jeda serang dan cooldown:** Helm level 1/2/3 mengalikan jeda serang dan cooldown skill dengan 0,9 / 0,75 / 0,5.
- **Damage:** semua damage ke musuh (kamu dan rekan) dikali 1,15 jika AXEL hidup, kecuali ke hantu dikali 0,85. Satuan damage sama dengan senjatamu (zombie Normal berdarah 9, harimau 10, beruang 28).
- **Prioritas diincar:** musuh memilih sasaran berdasarkan jarak dikurangi prioritas (dalam 48 m). Makin besar angkanya makin sering diincar. Kamu sendiri bernilai 3. Angka minus = paling terakhir diincar.
- **Jarak maksimal dari kamu:** tiap agen tidak mau menjauh melebihi batas ini (kolom Jarak Ikut). Sniper (HA-YHA dan SENA) boleh menjauh sampai 4× lebih jauh agar bisa bersembunyi dan membantu dari jauh. Jika terlalu jauh (55 m), agen langsung diteleport ke dekatmu.
- **Peluru:** semua agen berpeluru tidak habis.

### Ringkasan

| Agen | Darah | Gerak (m/s dan %) | Skill | Aktif | Lama skill | Cooldown | Jarak ikut |
|---|---|---|---|---|---|---|---|
| AURIX | 80% | 8 (178%), terbang | Pusaran angin | Manual | 10 s | 120 s | 10 m |
| BUNGLO | 60% | 3,15 (70%) | Berubah jadi kamu | Manual | 12 s | 120 s (berkurang Helm) | 10 m |
| BRUTUS | 350% | 2,08 (46%) | Tidak ada | - | - | - | 16 m |
| SENTRA | 120% | 5,0 (111%) | Anti bencana (damage berkurang 60%, peluang 25% berkurang 80%) | Otomatis | Selama bencana | - | 8 m |
| TWIN | 100% | 5,0 (111%) | Misi dan antar barang (hanya busur dan belati); tiap misi selesai: koin bonus +50% dan peluang 40% senjata mahal | Otomatis | - | - | 26 m |
| HA-YHA | 80% | 4,6 (102%) | Sembunyi di semak | Otomatis | maks 10 s | - | 72 m |
| SENA | 90% | 4,5 (100%) | Sniper energi presisi | Otomatis | - | - | 88 m |
| RUMI | 100% | 4,6 (102%) | Tiga proyektil energi dengan percikan | Otomatis | - | - | 16 m |
| JAGRA | 110% | 4,8 (107%) | Karabin energi otomatis | Otomatis | - | - | 14 m |
| MUSTANG | 100% (tidak bisa mati) | 6,8 (151%) | Slot senjata +5, peluru x4, rekan +20% gerak dan jeda serang −10% | Pasif | Selalu | - | 8 m |
| VITO | 100% | 5,0 (111%) | Koin dan harga jual +50%, jual beli di mana saja | Pasif | Selalu | - | 16 m |
| GAJARA | 150% | 3,15 (70%) | Getaran Tanah; damage hewan ke tim berkurang 40% | Manual + pasif | 8 s (pukulan 2x lebih cepat) | 90 s | 12 m |
| MBAHAKA | 100% | 4,4 (98%) | Batalkan bencana 25% | Otomatis | Tiap bencana | - | 14 m |
| LUMIO | 50% | Mengikuti kamu | Lampu malam, lukai hantu | Otomatis | Malam | - | 3 m (di atasmu) |
| KAGE | 80% | 7,4 (164%) | Tim menghilang, seluruh tim +20% gerak | Otomatis | 5 s | 120 s | 18 m |
| MEDIKA | 60% | 5,0 (111%) | Menyembuhkan 0,5% (bertarung) / 3% rekan, 1,5% kamu (diam) per detik | Otomatis | Selalu | - | 8 m |
| MYKRO | 5 (kelinci), 100% musuh asal, 500% saat boost | 5,5 (122%) | Merasuki musuh | Manual | 11 s (boost), lalu permanen | 100 s | 12 m |
| SPIKO | 120% | 4,5 (100%) | Duri 1,5/dtk, Duri Badai | Manual | 6 s | 120 s | 9 m |
| BRAVO | 150% | 5,0 (111%) | Tidak ada | - | - | - | 14 m |
| AUTO | 150% | 4,6 (102%) | Armor Auto: menyatu denganmu saat nyawamu di bawah 20% | Otomatis | 15 s | 100 s (sejak aktif; berkurang Helm) | 12 m |
| PEBBLE | tidak bisa mati | melayang di atas kepalamu | Berlindung dalam awan, serangan dipantulkan 100% turun ke 0% | Otomatis | 15 s | 90 s (berkurang Helm) | 3 m |
| AXEL | 125% | 4,4 (98%) | Tim +15% (hantu −15%) | Pasif | Selalu | - | 12 m |
| WEBRA | 70% | 6,0 (133%) | Jaring massal | Manual (+ otomatis) | 10 s | 120 s | 10 m |
| BOUNCE | 50% | 6,6 (147%) | Tumpukan damage tiap kill, menghindar 35%, kritis 35% | Pasif | Selalu | - | 14 m |
| CAPING | 70% | 7,0 (156%) | Melempar diri ke musuh; pusaran area saat musuh berkumpul | Otomatis | 20 s | 100 s (berkurang Helm) | 10 m |
| LUNA | 50% | 2,7 (60%) naik berlipat per tumpukan | Terkam musuh yang menyerangmu dan sasaran bertanda lingkaran merah | Otomatis | - | - | 6 m |
| CABBAGE | 40% (raksasa 160%) | 4,0 (90%) | Lontar kobis 3/3 dtk, raksasa 6/1,5 dtk | Otomatis (transformasi saat mati) | 30 s | - | 10 m |

### Detail per agen

#### AURIX (elang emas, hewan)
- **Darah:** 80%. **Gerak:** 8 m/s, terbang (2x saat mengikuti, 2,6x saat mengejar). Saat tidak bertarung ia terbang melingkar di sekitarmu pada ketinggian berubah-ubah (sekitar 3 sampai 11 m). Saat mengejar musuh ia naik tinggi lalu menukik menyambar. Diincar hanya oleh musuh jarak jauh dan terbang.
- **Serangan otomatis:** cakar, damage 2 sekali serang, jeda 1,5 s (1,33 per detik), jarak 2,6 m. Hanya melawan **hewan**: Serigala, Harimau, Beruang, Elang, Buaya, Ular, Singa, Kelelawar, Manusia Serigala, dalam 14 m darimu.
- **Skill manual (tombol hewan / B):** Pusaran Angin, 10 detik, cooldown 120 s, radius 13 m. Musuh terdorong keluar (16 m/s). Musuh yang menyentuh pusaran kehilangan **5% dari darah tersisa per detik** (50 darah menjadi 47,5 dalam 1 detik). Kuat melawan musuh berdarah besar dan bos.
- **Kekurangan:** tidak melawan hantu, robot, dan manusia. Rapuh.

#### BUNGLO (bunglon hijau, hewan)
- **Darah:** 60%. **Gerak:** 3,15 m/s (70%). Paling terakhir diincar (prioritas -30).
- **Serangan otomatis:** lidah, damage 2,4 sekali serang (damage pisau), jeda 1,5 s (1,6 per detik), jarak 4,2 m. Musuh darat dalam 14 m.
- **Skill manual:** berubah menjadi kamu selama 12 detik, cooldown 120 s (berkurang oleh Helm: 108 / 90 / 60 s). Bunglon memilih otomatis senjata terbaik dari **semua senjata yang kamu punya** sesuai jarak musuh (jarak dekat memakai senjata dekat), dengan damage x1,2 dan jeda tembak dibagi 1,2 (DPS x1,44). Bunglon memakai pelurumu: tiap tembakan mengurangi cadangan peluru milikmu, dan senjata yang pelurunya habis tidak dipakai (dia pindah ke senjata lain, terakhir pisau). Contoh DPS wujud kamu: AK-47 sekitar 65, LMG M249 sekitar 55, HMG M2 sekitar 88, 50 Cow sekitar 30, AWP 13, pisau 7,7. Memakai semua senjatamu dengan damage, kecepatan, jeda tembak, reload, dan darah 120% (darah 120, gerak 5,4 m/s). Musuh terjauh 95 m. Saat berubah dia paling diincar (prioritas 60) dan bencana juga mengincarnya. Setelah kembali, darah dibagi dua.
- **Kekurangan:** lambat, sangat rapuh dalam wujud bunglon.

#### BRUTUS (raksasa hijau)
- **Lemparan batu:** melempar batu ke musuh darat sejauh 5 sampai 18 m, damage 4, cooldown 15 s.
- **Darah:** 350%. **Gerak:** 2,08 m/s (46%). Prioritas diincar 45 (di atas Bravo).
- **Serangan:** pukulan, damage 2,8 sekali serang, jeda 2,75 s (1,0 per detik), jarak 2,7 m. Musuh darat dalam 32 m.
- **Kekurangan:** lambat, tidak bisa melawan musuh jarak jauh atau terbang. Berfungsi sebagai tameng.

#### SENTRA (robot anti bencana)
- **Darah:** 120%. **Gerak:** 5,0 m/s. Tidak menyerang.
- **Skill otomatis:** perahu saat banjir, pagar anti tornado, shield badai (anti petir), parasut otomatis saat jatuh, mantol saat kebakaran hutan. **Damage semua bencana ke tim berkurang 60%**, dan tiap bencana punya peluang **25%** berkurang **80%** (tim termasuk kamu).
- **Kekurangan:** tidak ikut bertarung.

#### TWIN (kembaranmu)
- **Darah:** 100%. **Gerak:** 5,0 m/s. Prioritas 8.
- **Serangan:** hanya memakai **busur** dan **belati**. Damage 150% dan kecepatan serangan 150% dari pemain (jeda pemain dibagi 1,5). Busur: damage 3,9 (kepala x2,2, peluang kepala 18%), jeda 1,17 s (0,86 per detik), jangkauan 34 m, jarak optimal 8 sampai 34 m (mundur jika musuh lebih dekat dari 8 m). Belati: damage 3,6, jeda 0,3 s (12 per detik), jarak 3 m, dipakai otomatis jika musuh darat sudah menempel. Akurasi busur dasar 80%. TWIN kini juga penyerang, selain mengerjakan misi.
- **Skill otomatis:** mengerjakan misi (berdiam di genset, ambil jimat, tembak tong meledak, ambil dan antar barang senjata atau perlengkapan) dalam 26 m.
- **Bonus misi:** setiap misi selesai selagi TWIN hidup, hadiah koin misi bertambah **50%**, dan ada peluang **40%** mendapat **satu senjata mahal** (level tertinggi Sniper, Shotgun, Assault Rifle, atau Machine Gun yang belum kamu punya), asalkan slot senjata belum penuh.
- **Misi tower:** jika kamu masuk ke dalam tower saat ada misi naik tower dan TWIN hidup, dia ikut menyelesaikan misinya setelah 4 detik, tanpa kamu harus sampai ke atap.
- **Kekurangan:** busur lebih lambat dari sebelumnya, belati hanya berguna saat musuh menempel.

#### HA-YHA (sniper hitam)
- **Darah:** 80%. **Gerak:** 4,6 m/s.
- **Serangan:** 50 Cow, damage 18 (kepala x2,4, peluang kepala 28%), jeda 1,5 s (12 per detik saat menembak), magasin 5, reload 10 s. Rata-rata dengan reload sekitar 5,1 per detik. Jangkauan sampai 100 m. Akurasi dasar 78%.
- **Skill otomatis:** bersembunyi di semak saat ada musuh dalam 45 m. Mencari semak dalam 20 m darinya. Saat bersembunyi tidak terlihat dan menembak dari sana. Menyingkir jika musuh lebih dekat dari 20 m.
- **Isi ulang cerdas:** saat peluru tinggal kurang dari 2, HA-YHA langsung mengisi ulang (10 detik, berkurang Helm), dan ia juga mengisi ulang sambil kabur dari musuh yang mendekat (kurang dari 20 m).
- **Kekurangan:** reload sangat lama (10 detik), lemah jarak dekat, damage turun jika semak tidak ada.

#### SENA (sniper presisi wanita)
- Senjata: senapan energi presisi. Damage 13 per tembakan, jeda 2 detik, akurasi 85%, jangkauan 90 m, jarak ideal 25 sampai 80 m. Tanpa reload.
- Prioritas target: bos yang terlihat, kalau tidak ada maka musuh terkuat (darah terbesar) yang terlihat.
- Tidak menembak musuh yang kurang dari 12 m dan mundur menjauh jika ada musuh kurang dari 25 m. Maju mendekat jika sasaran lebih jauh dari 80 m.
- Berbeda dari HA-YHA: tidak butuh semak dan tidak punya reload panjang, tetapi damage per tembakan lebih kecil dan lebih lambat.
- Darah 90%, gerak 4,5 m/s, jarak ikut 88 m.

#### RUMI (penembak energi wanita berambut panjang)
- Senjata: pelontar energi tiga proyektil. Damage 3 per proyektil (9 jika ketiganya kena), jeda antar rentetan 2,2 detik, akurasi 75%, jangkauan 70 m.
- Percikan energi radius 2 m, damage percikan 40% dari damage langsung (1,2 per proyektil) ke musuh lain di sekitar sasaran.
- Bisa menyerang musuh darat dan terbang. Memilih sasaran yang paling banyak musuh di sekitarnya (radius 2,5 m), dengan sedikit prioritas ke musuh terbang.
- Mundur jika musuh kurang dari 8 m, maju jika lebih jauh dari 45 m.
- Darah 100%, gerak 4,6 m/s, jarak ikut 16 m.

#### JAGRA (ranger tempur)
- Senjata: karabin energi otomatis. Damage 4,5 per tembakan, jeda 0,9 detik, akurasi 80%, jarak ideal 8 sampai 30 m, jangkauan maksimum 38 m.
- Prioritas target: musuh yang paling dekat dengan kamu.
- Mundur jika musuh kurang dari 6 m. Tidak sekuat BRAVO di jarak dekat, tetapi lebih berguna untuk serangan berkelanjutan dari jarak menengah.
- Darah 110%, gerak 4,8 m/s, jarak ikut 14 m.

#### MUSTANG (hewan)
- **Darah:** 100%, tidak bisa mati dan tidak diincar. **Gerak:** 6,8 m/s.
- **Pasif:** slot senjata 10 (biasa 5), batas peluru x4. **Semua rekan AI lain bergerak 20% lebih cepat (hanya gerak) dan jeda antar serangannya 10% lebih singkat** (serangan sekitar 1,11x lebih sering) selama MUSTANG ada. Tidak menyerang dan tidak punya tombol.
- **Saat kamu kalah:** MUSTANG langsung kabur ke tempat paling aman di peta (titik terjauh dari semua musuh), tidak dikejar dan tidak diserang, baik saat biasa maupun saat kabur. Jika kamu memilih LANJUTKAN, kamu muncul di dekat MUSTANG di tempat aman itu.
- **Kekurangan:** tidak bertarung.

#### BRUTUS: bonus kebangkitan
- **Tameng Hidup:** peluru musuh (bukan ledakan) yang masuk ke area badan BRUTUS (diperluas 20%) terserap tanpa damage, jadi tim di belakangnya terlindung. Satu-satunya agen yang menyerap tembakan.
- Tiap kali BRUTUS gugur lalu kembali, damage pukulan dan lemparan batunya naik 1, tetapi darahnya turun 5% dari darah sebelumnya (berlipat).

#### FELOUR dan sistem terbang
- **FELOUR** (🛡️, darah 75%): sepasang sayap pink muda berbulu. Tenang: menyatu menutup di punggung karakter utama. Saat perang: terbang mengitari dan menyerang (damage 4, jeda 2 detik). Darah karakter utama <50%: lingkaran penyembuh 8 detik (5/detik untuk karakter utama dan tim dalam 12 m, 2/detik untuk musuh sekitar; cooldown 90 detik; manual dengan tombol B saat kamu memainkannya). Darah <15%: menyatu ke punggung dan membawa karakter utama terbang kabur 10 detik (jika kamu yang memainkan FELOUR: terbang menjemput dulu, lalu kamu mengarahkan terbangnya 10 detik). Dengan FELOUR hidup di tim, karakter utama bisa terbang sendiri (klik ganda lompat).
- **Kontrol terbang** (AURIX, FELOUR, karakter utama berFELOUR): klik ganda tombol lompat untuk terbang atau hinggap/lepas landas. Saat terbang, klik ganda lagi: terbang otomatis ke tempat mendarat terdekat, tombol berubah ⬇; tekan ⬇ sekali untuk langsung mendarat di bawah (di atas 8 m ada luka jatuh).
- Yang terbang hanya bisa diserang musuh terbang atau musuh berserangan jarak jauh.
- Saat kamu memainkan LUNA, AURIX, atau FELOUR dan dekat karakter utama, tombol lompat jadi ⬆ (menyatu: LUNA/AURIX di bahu, FELOUR di punggung); lepas dengan klik ganda (AURIX/FELOUR langsung terbang, LUNA turun ke tanah).

#### Warna peran di pemilihan agen
- Hijau: penyembuh (MEDIKA, MYRIL, FELOUR). Biru: penahan (BRUTUS, AXEL, GAJARA, BRAVO, MR-WO, CABBAGE). Merah: penyerang (HA-YHA, SENA, JAGRA, RUMI, BOUNCE, AURIX, KAGE, SPIKO, MYKRO, BUNGLO). Oranye: pendukung (SENTRA, MBAHAKA, MUSTANG, VITO, AUTO, PEBBLE, LUMIO, CAPING, LUNA, TWIN, WEBRA). BUNGLO dan WEBRA kini ikut dipertimbangkan saat rekan AI diisi otomatis menurut peran; TWIN dan MYKRO tidak diisi otomatis.

#### Tombol Buka Permainan
- Tombol **📂 Buka Permainan** ada di paling bawah pop-up pilihan peran, pop-up "Kamu kalah", pop-up kemenangan, serta pop-up "Karakter utama tumbang" dan pemilihan formasi agen. Tombol ini membuka daftar slot simpanan; pilih **Buka** pada slot yang diinginkan (🗑 menghapus slot).

#### Agen yang tidak bisa dimainkan (khusus agen AI)
- Saat kamu bermain sebagai agen (pendamping), amunisi, senjata, dan granat tidak muncul dan tidak bisa diambil, karena peluru agen tak terbatas. Dari item di lapangan dan jatuhan musuh, agen hanya bisa mengambil medkit (untuk dirinya sendiri) dan perlengkapan bersama (helm, vest, sepatu, kacamata). Item misi tetap bisa diambil.
- Agen tanpa serangan dasar tidak bisa dipilih sebagai agenmu di pemilihan peran: **PEBBLE, MUSTANG, SENTRA, WEBRA, LUMIO, dan AUTO**. Di menu mereka bertanda 🤖. Mereka tetap bisa menjadi rekan AI dan terikat ke karakter utama.
- **BUNGLO** justru bisa kamu pilih. Skill (tombol B, cooldown 120 detik) dijalankan manual: selama 12 detik kamu berubah menjadi karakter utama dengan senjata MC (statistik 120%, peluru tak terbatas, nyawa +40), tombol 🔁 mengganti senjata MC. Setelah itu kembali menjadi bunglon (serangan lidah, damage 2,4 tiap 1,5 detik), yang bisa kamu pakai untuk bersembunyi.

#### TWIN sebagai agen yang kamu mainkan
- TWIN yang kamu mainkan ikut mengerjakan misi: berdiri dekat generator, mengambil jimat, naik ke atap tower, dan mengantar item misi. Hadiah misi dibagi dua dengan karakter utama (koin dan skor), ditambah bonus misi TWIN.

#### Truk
- Tombol lompat berubah menjadi tombol naik (⬆) saat dekat truk dan turun (⬇) saat di dalam. Di dalam truk senjata tidak bisa dipakai; serangan hanya lewat tabrakan truk.

#### Agen pertahanan 🛡️
- AUTO, PEBBLE, dan FELOUR bertanda 🛡️ di menu informasi dan pemilihan tim. Skill mereka aktif saat karakter utama lemah, sehingga tim hanya boleh berisi **satu** agen pertahanan, sama seperti aturan rekan hewan.

#### VITO (berjas hitam)
- **Darah:** 100%. **Gerak:** 5,0 m/s.
- **Serangan:** pistol Colt M1911 (pistol khusus VITO), damage 4 (kepala x2, peluang 12%), jeda 4 s (1,0 per detik di akurasi penuh), magasin 12, reload 1,96 s. Jarak optimal 7 sampai 16 m, jangkauan 34 m. Akurasi dasar 78%.
- **Belati:** saat musuh terlalu dekat (di bawah sekitar 3 m) VITO berhenti mundur dan menusuk dengan belati, damage 8, cooldown 60 s. Selama belati dalam cooldown dia mundur sambil menembak seperti biasa.
- **Pasif:** selama hidup, koin dari musuh dan misi serta harga jual barang naik 50%. **Bisa jual beli di mana saja** (tombol 🛒 atau T) tanpa pergi ke toko.
- **Kekurangan:** damage kecil dan tembakan lambat (tiap 4 s).

#### GAJARA (gajah, hewan)
- **Darah:** 150%. **Gerak:** 3,15 m/s (70%). Prioritas diincar 45 (setara BRUTUS). Sekarang **agen hewan**: memakai slot hewan (hanya satu hewan) dan tombol kemampuan bersama.
- **Serangan otomatis:** pukulan belalai/tubrukan, jeda 3 s, jarak 2,9 m. **Ke hewan** (Serigala, Harimau, Beruang, Elang, Buaya, Ular, Singa, Kelelawar): damage 7,5 per serangan (2,5 per detik). **Ke musuh lain:** damage 2,4 per serangan (0,8 per detik). Musuh darat dan musuh terbang yang rendah (kurang dari 5 m di atasnya) dalam 26 m.
- **Skill manual (Getaran Tanah):** tombol bulat di kiri granat ledak. Radius 16 m dari GAJARA: **10 damage ke semua musuh darat** dan **5 (kejutan) ke musuh udara**. Setelah itu selama **8 detik** jeda pukulan menjadi **1,5 s** (2x lebih cepat: hewan 7,5 per 1,5 s = 5 per detik, lainnya 2,4 per 1,5 s = 1,6 per detik). **Cooldown 90 s** (berkurang oleh Helm).
- **Pasif:** damage dari **musuh hewan** ke seluruh tim hanya **25%** (berkurang 75%), baik saat biasa maupun saat skill aktif.
- **Pasif tornado:** saat ada tornado, semua rekan otomatis merapat ke kamu (termasuk GAJARA), dan kamu tidak bisa diterbangkan angin karena GAJARA terlalu berat, jadi tidak terlempar dan jatuh sampai mati. Tornado tetap melukai jika kamu berada tepat di pusatnya.
- **Kekurangan:** lambat, pukulan jarang di luar skill, tidak bisa memukul musuh terbang yang tinggi (5 m atau lebih), memakai slot hewan.

#### MBAHAKA (orang tua berbaju batik)
- **Darah:** 100%. **Gerak:** 4,4 m/s.
- **Serangan otomatis:** air suci, damage 2 sekali serang, jeda 1,2 s (1,7 per detik), jarak optimal 6 sampai 14 m, jangkauan 20 m, menembus tembok. Bonus: bos hantu (Gendruwo) x1,5 = 3 (2,5 per detik); **Banaspati x3 = 6** (api padam oleh air suci, 5 per detik). Hanya **hantu**: Kuntilanak, Pocong, Bayangan Putih, Banaspati, Great Banaspati (bos, x2 x1,5 = 3 per tembakan), dan Gendruwo.
- **Pasif bencana:** tiap bencana (tornado, kebakaran hutan, banjir, badai, badai salju abadi) punya peluang 25% dibatalkan tepat saat peringatan habis. Jika tetap terjadi, damage bencana ke tim berkurang 35% (bertumpuk dengan SENTRA: tersisa sekitar 20%, atau 13% pada peluang 25% SENTRA).
- **Kekurangan:** tidak melawan musuh selain hantu.

#### LUMIO (robot lampu)
- **Darah:** 50%, hanya terluka serangan udara (tembakan Drone dan musuh terbang, cakaran Elang, sentuhan Bayangan Putih, tembakan Banaspati). **Gerak:** selalu melayang di atasmu, tidak bisa diincar musuh darat.
- **Pasif malam:** lampu menyala (tanpa cooldown) saat gelap. Hantu dalam 18 m (Kuntilanak, Pocong, Bayangan Putih, Banaspati, Great Banaspati) kehilangan **4% dari darah tersisa per detik**.
- **Serangan otomatis:** laser, jeda 1,4 s, jangkauan 32 m. Siang damage 1,4 (1 per detik), malam damage 2,8 (2 per detik). Hanya musuh terbang.
- **Kekurangan:** siang hari lampu mati, tidak bisa menyerang musuh darat.

#### KAGE (berpakaian merah)
- **Lemparan shuriken:** melempar shuriken ke musuh penembak sejauh 3 sampai 18 m, damage 6, cooldown 30 s.
- **Darah:** 80%. **Gerak:** 7,4 m/s (tercepat).
- **Serangan:** pedang, damage 4,5, jeda 0,65 s (6,9 per detik), jarak 1,9 m. Musuh darat yang tidak menembak (jarak jauh dilewati), dalam 26 m.
- **Skill otomatis:** tim menghilang 5 detik (musuh kehilangan sasaran), aktif saat ada musuh waspada dalam 22 m (jarak jauh) atau 9 m (jarak dekat). Seluruh tim (termasuk kamu) bergerak 20% lebih cepat selama menghilang. Cooldown 120 s.
- **Kekurangan:** tidak melawan penembak jauh atau musuh terbang. Rapuh.

#### MEDIKA (perawat)
- **Lemparan suntikan:** melempar suntikan ke musuh darat sejauh 5 sampai 16 m, damage 3,2, cooldown 25 s.
- **Darah:** 60%. **Gerak:** 5,0 m/s. Prioritas diincar 12.
- **Serangan:** pisau bedah, damage 3,2, jeda 0,8 s (4 per detik), jarak 1,9 m. Musuh darat dalam 14 m.
- **Pasif:** menyembuhkan kamu dan tim **0,5% per detik** terus-menerus, termasuk saat bertarung. Jika kamu diam (tidak bergerak, tidak menembak, tidak reload, tidak terkena serangan 2,5 detik) menjadi **3% per detik** untuk rekan dan **1,5% per detik** untuk kamu (dari darah maksimal masing-masing).
- **Kekurangan:** rapuh, hanya jarak dekat.

#### MYKRO (kelinci berjamur, hewan)
- **Wujud kelinci:** darah 5 (satu serangan mati), gerak 5,5 m/s. **Tidak diincar musuh** dan **tidak bisa menyerang**.
- **Skill manual:** merasuki musuh terkuat (darah tertinggi) yang bukan bos, bukan musuh terbang, dan bukan hantu, dalam 30 m darimu. **Selain musuh, dia juga bisa merasuki hewan liar**: buaya danau, rusa, dan kelinci (yang paling kuat dipilih; rusa dan kelinci lemah, jadi hanya terpilih bila tidak ada musuh atau hewan yang lebih kuat). Musuh atau hewan itu hilang dari dunia dan menjadi temanmu dengan jamur di kepala. Cooldown 100 s.
  - **11 detik pertama (boost):** darah **500%** dan damage **250%** dari musuh yang dirasuki. Kecepatan gerak dan jeda serang tetap. Prioritas diincar 40 (salah satu sasaran utama musuh).
  - **Setelah itu:** darah dan damage kembali **100%** musuh aslinya (sisa darah dihitung proporsional), lemah, prioritas diincar -30 (sasaran paling akhir).
  - **Damage:** jarak dekat = damage gigit musuh per serangan (jeda 1,1 s). Contoh zombie 8 (20 saat boost), harimau 16 (40). Jarak jauh = damage tembak musuh dengan jeda aslinya.
  - **Gerak:** kecepatan musuh itu, minimal 4,4 m/s.
  - **Boost lagi:** jika cooldown selesai saat dia masih merasuki musuh (belum mati), tekan tombol: jika ada musuh lain yang lebih kuat dalam 30 m, dia pindah merasuki yang lebih kuat. Jika tidak ada yang lebih kuat atau tidak ada yang bisa dirasuki, wujud saat ini kembali ke boost 11 detik (darah penuh 500%).
  - **Yang bisa dirasuki:** hanya musuh biasa. Raksasa dan Gendruwo hanya muncul sebagai bos, jadi tidak bisa. Yang terkuat: Beruang (28), Mecha Robot (24), Manusia Serigala (14), Singa (12), Harimau (10).
  - **Jika gugur:** 40 sampai 60 detik kemudian kembali menjadi kelinci.
- **Kekurangan:** hanya satu hewan, tidak bisa merasuki bos, tidak ada musuh atau hewan liar dekat = skill gagal (cooldown tidak terpakai). Setelah boost darahnya kecil mengikuti musuh asalnya (zombie hanya 9).

#### SPIKO (landak)
- **Darah:** 120%. **Gerak:** 4,5 m/s. Prioritas 5.
- **Serangan otomatis:** duri, damage 1,5 per detik (tiap 1 detik), jangkauan 20 m, jarak optimal 5 sampai 14 m. Semua musuh, darat dan terbang, harus terlihat.
- **Skill manual:** Duri Badai 6 detik, cooldown 120 s. Semua musuh dalam radius 20 m darinya terkena damage per detik yang makin tinggi jika makin dekat: 5 per detik di dekatnya, turun merata sampai 2 per detik di jarak 20 m (total 30 sampai 12 per musuh dalam 6 s), serentak.
- **Kekurangan:** damage duri kecil, tidak sekuat serangan massal tanpa skill.

#### BRAVO (tentara)
- **Darah:** 150%. **Gerak:** 5,0 m/s. Prioritas diincar 30 (paling diincar setelah BRUTUS).
- **Serangan:** shotgun, 8 peluru x 1,65 (sekitar 10 per tembakan pada akurasi 70%, maksimal 13), jeda 1,05 s (sekitar 9,4 per detik), magasin 6, reload 2,4 s (rata-rata dengan reload sekitar 6,8 per detik). Efektif penuh di jarak sampai 11 m, turun sampai 20% di 23 m, jangkauan 19 m. Pentungan jarak dekat: damage 3,6, jeda 0,65 s (5,5 per detik), jarak 2,8 m.
- **Perilaku:** mundur jika musuh kurang dari 4 m, maju jika lebih dari 10 m.
- **Kekurangan:** lemah di jarak jauh, reload lama.

#### AUTO (robot humanoid)
- **Darah:** 150%. **Gerak:** 4,6 m/s.
- **Serangan:** jarak pendek, damage 5 tiap 3 detik, hanya musuh darat.
- **Skill otomatis (armor):** saat nyawamu di bawah 20%, Auto menyatu denganmu selama 15 detik. Serangan musuh melukai darah Auto, bukan darahmu. Rompi, Helm, dan Sepatu tetap berlaku. Kamu pulih 1 HP per detik (hanya kamu, Auto tidak ikut pulih), damage seranganmu +50%, kecepatan 75% dan tidak bisa lari. Cooldown 100 detik dihitung sejak armor aktif (berkurang Helm).
- **Jika gugur di dalam armor:** armor lepas, Auto kembali 40 sampai 60 detik kemudian, dan tidak bisa menjadi armor sampai cooldown selesai.
- **Kekurangan:** serangannya lemah, tameng habis oleh bos, kamu tetap rawan setelah armor berakhir.

#### PEBBLE (awan abu-abu)
- **Darah:** tidak bisa mati, tidak diincar musuh. Melayang tepat di atas kepalamu.
- **Skill otomatis:** saat nyawamu di bawah 20%, awan membesar dan kamu serta rekan dalam 12 m berlindung di dalamnya 15 detik. Semua serangan musuh tidak melukai. Detik 1 serangan dipantulkan 100% ke penyerangnya, turun bertahap sampai 0% di detik 10; detik 10 sampai 15 hanya melindungi tanpa pantulan. Cooldown 90 detik (berkurang Helm).
- **Batasan di dalam awan:** tidak bisa bergerak atau menyerang (kamu dan tim), tidak ada penyembuhan (meditasi, MEDIKA, Auto) selain Medkit untukmu. Damage bencana tetap 66,6%. Rekan di luar 12 m tidak terlindungi.
- **Kekurangan:** hanya berguna jika kamu punya Medkit atau penyembuh, pantulan hanya kuat di awal (detik 1 sampai 5), setelah itu mengecil.

#### AXEL (pegulat)
- **Lemparan kapak:** melempar kapak ke musuh darat sejauh 5 sampai 14 m, damage 6 (lebih kecil dari kapak biasa 9), cooldown 40 s.
- **Darah:** 125% hanya untuk dirinya sendiri (tidak menambah darah karakter utama dan rekan lain). **Gerak:** 4,4 m/s. Prioritas diincar 18.
- **Serangan:** kapak, damage 9, jeda 1,5 s (6 per detik), jarak 2,2 m. Musuh darat dalam 28 m.
- **Pasif:** semua damage ke musuh (kamu dan rekan) x1,15, tetapi ke hantu (Kuntilanak, Pocong, Tuyul, Bayangan Putih, Banaspati) x0,85. Damage yang diterima tim dikali 0,9 (berkurang 10%).
- **Kekurangan:** serangan lambat, tidak bisa menyerang musuh terbang.

**Adegan kematian bos (gelombang 5, 10, sampai 50):** begitu darah bos terakhir di gelombang itu habis, permainan masuk slow motion sekitar 10 detik dengan kecepatan 25% (ada tombol **LANJUT** di bawah layar untuk melewatinya). Bos yang berdarah menyemburkan darah dari luka, yang bertubuh mesin atau energi menyemburkan percikan api dan asap yang makin lama makin padam. Bos goyah, lalu jatuh tersungkur dan menghantam tanah dengan guncangan layar (bos terbang jatuh menukik ke tanah). Pasukan gelombang itu ikut mati perlahan satu per satu: sebagian roboh, sebagian terbakar dan menyusut seperti hantu. Musuh gelombang berikutnya yang sudah muncul lebih awal tidak ikut mati. Menjelang akhir slow motion muncul tulisan **BOS (nama) TELAH TUMBANG** selama 2 detik dengan latar masih slow motion. Lalu muncul pilihan rekan AI: tambah 1 rekan gratis pada bos gelombang 10, 20, 30, 40, atau ganti formasi dengan biaya (50 koin x gelombang per rekan baru). Pada bos gelombang 50, setelah tulisan itu muncul ucapan selamat dulu (lihat bagian Tamat).

**Animasi serangan fisik rekan AI:** agen yang menyerang dengan senjata dekat atau tubuhnya kini bergerak saat menyerang. AXEL dan BRAVO menebas dari atas, BRUTUS menghantam dengan dua tangan, KAGE menebas menyamping, MEDIKA, VITO, TWIN, dan BUNGLO (wujud kamu) menusuk, AUTO meninju, GAJARA membanting, AURIX menukik, dan BUNGLO biasa menerjang. Badan agen maju ke arah musuh saat mengenai, lalu kembali ke tempatnya. LUNA melompat menerkam dan CAPING terbang menyambar, lalu keduanya kembali ke posisi awal. Di mode coba agen, gerakan yang sama muncul saat kamu menyerang.

#### CAPING (topi caping merah terbang)
- **Darah:** 70%. **Gerak:** 7,0 m/s. Terbang di dekatmu dan tidak bisa dipukul musuh darat jarak dekat.
- **Serangan:** melempar diri dengan cepat ke musuh dalam jarak dekat–menengah (sampai 14 m), damage 6, jeda 3 detik, lalu terbang kembali.
- **Skill otomatis:** jika 3 musuh atau lebih berkumpul dalam 5 m, CAPING berputar di atas mereka selama **20 detik** (radius 6,5 m, area mengikuti kerumunan). Damage per detik dimulai dari 5% darah musuh yang tersisa di detik pertama, lalu turun merata sampai 0% di detik terakhir. Cooldown 100 s (berkurang Helm).

#### LUNA (kucing hitam)
- **Tanda Pemburu (pasif):** selama LUNA hidup di tim, musuh yang ditandai (sasaran karakter utama, atau yang baru menyerang karakter utama) menerima +25% damage dari semua sumber. Tidak ada agen lain yang memberi pengali damage ke sasaran.
- **Darah:** 50%. **Gerak awal:** 2,7 m/s (60% gerak pemain). Diincar musuh paling akhir.
- **Serangan:** menyerang musuh yang menyerangmu dan sasaran yang kamu tandai dengan lingkaran merah (dalam 22 m darimu): mengejar, menerkam, lalu kembali. Damage 3, jeda 3 detik.
- **Tumpukan:** tiap serangan yang kena menambah damage 5% dan kecepatan gerak 3% secara eksponensial (berlipat, maks 50 tumpukan). Jika LUNA gugur, tumpukan berkurang 20.
- **Saat aman:** LUNA naik dan duduk di bahu kananmu (terlihat di POV tubuh), lalu turun begitu ada musuh.

#### CABBAGE (kubis, penahan)
- **Wujud kecil:** kubis sebesar kelinci, hijau muda memutih ke atas, berkaki sepasang, pelontar kobis kecil di atasnya. Menyerang musuh dan hewan di darat maupun udara sejauh **20 m**, damage **3 tiap 3 dtk**. Darah **40** (40%). Gerak 4,0 m/s. Prioritas diincar 24.
- **Berubah saat mati:** begitu darah kecil habis ia tidak gugur, melainkan langsung menjadi **kobis raksasa** (sekitar 6 kali ukuran, sebesar beruang) selama **30 detik**: berkaki sepasang, lengan berotot kiri dan kanan yang bergantian melempar kobis besar sejauh **38 m** (darat dan udara), damage **6 tiap 1,5 dtk**, darah **160**, prioritas diincar 50.
- **Kembali kecil:** jika 30 detik berakhir sementara darah raksasa masih ada, CABBAGE langsung menjadi kobis kecil lagi tanpa jeda 40 sampai 60 detik (darah kecil penuh sesuai darah dasarnya).
- **Gugur sungguhan:** hanya terjadi saat darah raksasa habis; ia kembali sebagai kobis kecil setelah 40 sampai 60 detik.
- **Darah dasar menurun:** tiap kali kobis kecil mati, darah dasarnya turun **10%** dari sebelumnya (40, 36, 32,4, … sampai paling rendah 4). Makin sering mati, makin sedikit lawan yang perlu dilewati sebelum ia berubah menjadi raksasa.
- **Kamu memainkannya:** tembak untuk melempar kobis (jangkauan dan damage mengikuti wujudnya). Saat darahmu habis kamu berubah menjadi raksasa 30 detik dengan darah penuh; setelah waktunya habis kamu langsung kembali kecil dengan darah penuh; hanya jika darah raksasa habis berlaku aturan tumbang agen seperti biasa.
- Tidak memakai tombol kemampuan, tidak termasuk agen hewan (boleh bersama agen hewan lain).

#### WEBRA (laba-laba, hewan)
- **Jatuhkan Terbang:** jaring tunggalnya juga mengincar musuh terbang (bukan hantu) dengan jangkauan 24 m untuk musuh darat dan 36 m untuk musuh terbang; yang terjaring jatuh ke tanah, terluka akibat jatuh dari ketinggian (bukan dari jaring), dan tidak bisa terbang 8 detik (bos 3 detik). Jaring massal tetap hanya untuk musuh darat.
- **Darah:** 70%. **Gerak:** 6,0 m/s. Prioritas -10.
- **Otomatis:** menembak jaring ke satu musuh darat dalam 24 m tiap 4 s, musuh terjerat dan diam 3 detik. Tidak ada damage. Menjaga jarak minimal 7 m.
- **Skill manual:** jaring radius 20 m darimu, semua musuh darat terjerat **8 detik** (bos darat hanya **3 detik**), cooldown 120 s. Musuh terjerat tetap bisa dilukai oleh seranganmu.
- **Kekurangan:** tidak berdamage, musuh terbang dan hantu tidak terjerat.

#### BOUNCE (bola hitam putih)
- **Inisiatif berburu:** di awal permainan, saat tidak ada musuh dalam 45 m dan tumpukannya masih di bawah 8, BOUNCE AI memburu hewan jinak (rusa, kelinci, bebek) agar cepat menumpuk damage. Tumpukan bertambah tiap membunuh siapa pun, termasuk hewan.
- **Darah:** 50%. **Gerak:** 6,6 m/s (sedikit di bawah Kage).
- **Serangan:** menembakkan dirinya seperti bola ke musuh sampai 13 m (jarak menengah), damage awal 1,7 per detik. Tiap membunuh musuh (last hit milik Bounce sendiri) damage naik 10% berlipat, sampai 20 tumpukan (1,7 jadi sekitar 11,4; dengan kritis rata-rata 15,4 per detik).
- **Pasif:** menghindar 35% (tidak berlaku untuk serangan area dan bencana), kritis 35% (menyerang 2 kali sekaligus).
- **Jika gugur:** tumpukan berkurang 10, kembali 40 sampai 60 detik kemudian.
- **Kekurangan:** darah kecil, jarak menengah saja, mudah mati oleh serangan area dan bos.

### Efek lain yang perlu diketahui

- **Badai salju abadi (20 sampai 35 detik):** gerak dan kecepatan serang kamu, semua agen, dan semua musuh turun 50%; di luar bangunan kamu juga kehilangan 3 nyawa per detik (cooldown skill agen tidak ikut melambat). SENTRA tidak memberi perlindungan karena badai ini tidak memiliki damage.
- **Tuyul:** ada di musuh malam dan boleh dijaring WEBRA. Prioritaskan membunuhnya agar koin tidak berkurang.
- **Ular memanjat pohon:** GAJARA dan AURIX dapat melukainya saat ia memanjat atau turun.

### Catatan perbandingan cepat

- **Penjaga tim:** BRUTUS, GAJARA, BRAVO (diincar duluan). Agen yang paling aman: BUNGLO biasa, MYKRO kelinci, WEBRA.
- **Tertinggi damage per detik:** KAGE 6,9, AXEL 6,0, BRAVO 5,5 sampai 9,4, HA-YHA 5,1 sampai 12, tetapi tiap agen punya syarat musuh (lihat Bisa menyerang).
- **Khusus hantu:** MBAHAKA dan LUMIO. **Khusus hewan:** AURIX dan GAJARA. **Khusus musuh terbang:** LUMIO.

## Daftar Musuh (lengkap, dari yang paling mudah sampai bos terkuat)

## Sistem Babak dan Gelombang (terbaru)

Permainan terdiri dari 5 babak, tiap babak 10 gelombang. **Popup tema muncul sebelum gelombang 1, 11, 21, 31, dan 41** (game dijeda sampai kamu menekan MULAI). Tiap babak punya 12 varian musuh. Di bawah ini musuh tiap babak diurutkan **dari yang terlemah ke yang terkuat**, lalu bos babak itu. Hewan jinak dan hewan liar (termasuk hewan mutasi Babak 2) ada di file terpisah **Daftar_Hewan.md**. Darah = darah dasar x2 (Normal), sebelum pengali gelombang (x1 sampai x2) dan pengali kesulitan. Damage sebelum pengali kesulitan (Mudah x0,7 · Normal x1 · Susah x1,3).

### Babak 1: Wabah Zombie (gelombang 1 sampai 10, siang 80% / malam 20%)

| Urutan | Musuh | Muncul | Darah | Kecepatan | Serangan | Hadiah koin | Ciri |
|---|---|---|---|---|---|---|---|
| 1 | Zombie Cepat | gel. 2 sampai 10, siang | 6 | 4,2 | Gigit 5, jeda 1 s | 5 | kurus |
| 2 | Kelinci Zombie | gel. 1 sampai 10, siang | 4 | 6 | Gigit 4, terkam 10 | 5 | - |
| 3 | Burung Zombie | gel. 6 sampai 10, siang | 5 | 6,5 | Menukik mematuk 8, jeda 3 s (terbang) | 8 | - |
| 4 | Zombie Tulang | gel. 4 sampai 10, siang | 8,4 | 2 | Lempar tulang 6, jeda 2 s, jarak 18 m | 8 | - |
| 5 | Zombie | gel. 1 sampai 10, siang | 9 | 1,9 | Gigit 6, jeda 1 s | 5 | - |
| 6 | Zombie Pelempar | gel. 6 sampai 10, siang | 10,6 | 1,6 | Lempar batu 5, jeda 2,2 s | 8 | - |
| 7 | Rusa Zombie | gel. 3 sampai 9, siang | 10 | 5,2 | Gigit 7, terkam 13 | 7 | - |
| 8 | Zombie Pelindung | gel. 8 sampai 10, siang | 19,8 | 1,7 | Gigit 8, jeda 1 s | 5 | berpelindung |
| 9 | Zombie Penjagal | gel. 10, siang | 23,4 | 1,4 | Gigit 10,2, jeda 1 s | 5 | zombie besar kemerahan, ukuran x1,45 |
| 10 | Zombie Kuat | gel. 5 sampai 10, siang | 22,5 | 1,6 | Gigit 12, jeda 1 s | 5 | besar |
| 11 | Zombie Gajah | gel. 10, siang | 28,8 | 1,3 | Gigit 12, jeda 1 s | 5 | abu, berbelalai dan bergading, ukuran x1,5 |
| 12 | Zombie Rusa Tulang | gel. 9, siang atau malam | 24 | 5,2 | Gigit 11,2, terkam 20,8 | 7 | putih tulang, ukuran x1,25 |

**Bos babak ini:**

| Gel. | Bos | Waktu | Darah (Normal) |
|---|---|---|---|
| 5 | ZOMBIE UTAMA | Siang | 180 |
| 10 | ZOMBIE PANGLIMA | Siang | 300 |

### Babak 2: Hutan Mutasi (gelombang 11 sampai 20, siang 65% / malam 35%)

| Urutan | Musuh | Muncul | Darah | Kecepatan | Serangan | Hadiah koin | Ciri |
|---|---|---|---|---|---|---|---|
| 1 | Kelelawar Mutasi | gel. 17 sampai 18, malam | 7,5 | 7 | Serangan 0 | 10 | - |
| 2 | Elang Mutasi | gel. 12 sampai 20, siang | 7,5 | 8 | Serangan 0 | 10 | - |
| 3 | Monster Racun | gel. 17 sampai 20, siang dan malam | 8 | 2,5 | Lempar racun 6, jeda 2,4 s | 14 | penyembur racun |
| 4 | Ular Mutasi | gel. 11 sampai 20, siang | 9 | 4,4 | Serangan 5 | 12 | - |
| 5 | Monster Cepat | gel. 12 sampai 20, siang dan malam | 5,9 | 7 | Gigit 8,1, terkam 13,5 | 10 | kurus |
| 6 | Serigala Mutasi | gel. 17 sampai 18, malam | 12 | 6,2 | Serangan 9 | 10 | - |
| 7 | Monster | gel. 11 sampai 20, siang dan malam | 9 | 5,4 | Gigit 9, terkam 15 | 10 | - |
| 8 | Monster Penyergap | gel. 14 sampai 20, siang dan malam | 7,6 | 5,1 | Gigit 12,2, terkam 20,2 | 10 | penyergap |
| 9 | Harimau Mutasi | gel. 13 sampai 20, siang | 15 | 6 | Serangan 16 | 18 | - |
| 10 | Singa Mutasi | gel. 15 sampai 20, siang | 18 | 6,4 | Serangan 18 | 25 | - |
| 11 | Monster Gajah | gel. 13 sampai 20, siang dan malam | 19,8 | 3,2 | Gigit 15,3, terkam 25,5 | 10 | abu, berbelalai dan bergading, ukuran x1,35 |
| 12 | Beruang Mutasi | gel. 19 sampai 20, siang | 42 | 3,6 | Serangan 22 | 30 | - |

#### Hewan mutasi di Babak 2 (gelombang 11 sampai 20)

**Aturan waktu:** serigala dan kelelawar (biasa maupun mutasi), serta manusia serigala, hanya keluar di gelombang malam (gelombang 17 dan 18). Harimau, singa, beruang, ular, dan elang hanya di gelombang siang.

Hewan liar yang bermutasi: tubuh 15% lebih besar dan berwarna kehijauan (hewan terbang hanya lebih besar).
- **Darah 150%** dari hewan acuan (tidak dikali pengali babak).
- **Damage 100%** dari hewan acuan.
- **Jeda serang 50%**: menyerang dua kali lebih cepat dari hewan biasa.

| Hewan mutasi | Muncul di gelombang | Darah Normal | Damage | Jeda serang |
|---|---|---|---|---|
| Serigala Mutasi | 17, 18 | 12 | Terkam 9 | Terkam tiap 1,6 s (biasa 3,2 s), gigit tiap 0,45 s |
| Harimau Mutasi | 13, 14, 15, 19, 20 | 15 | Terkam 16 | Terkam tiap 1,6 s, gigit tiap 0,45 s |
| Singa Mutasi | 15, 16, 19, 20 | 18 | Terkam 18 | Terkam tiap 1,6 s, gigit tiap 0,45 s |
| Beruang Mutasi | 19, 20 | 42 | Cakar 22 | 0,65 s (biasa 1,3 s) |
| Ular Mutasi | 11, 15, 19, 20 | 9 | Gigit 5, terkam 15 | Gigit tiap 0,5 s (biasa 1 s) |
| Elang Mutasi | 12, 16, 20 | 7,5 | Menukik 15 | 2 s (biasa 4 s) |
| Kelelawar Mutasi | 17, 18 | 7,5 | Menukik 12 | 1,5 s (biasa 3 s) |

Hadiah koin sama dengan hewan aslinya. Hewan mutasi bisa dirasuki MYKRO seperti musuh lain.

**Bos babak ini:**

| Gel. | Bos | Waktu | Darah (Normal) |
|---|---|---|---|
| 15 | RAKSASA BATU | Siang | 400 |
| 20 | BERSERK MONSTER | Siang | 500 |

### Babak 3: Invasi Mesin (gelombang 21 sampai 30, siang 60% / malam 40%)

| Urutan | Musuh | Muncul | Darah | Kecepatan | Serangan | Hadiah koin | Ciri |
|---|---|---|---|---|---|---|---|
| 1 | Drone | gel. 22 sampai 30, siang dan malam | 5 | 5,5 | Tembak 6, jeda 1,5 s (terbang) | 10 | - |
| 2 | Robot Cepat | gel. 21 sampai 30, siang dan malam | 6,3 | 4,2 | Tembak 7,2, jeda 1,5 s | 8 | ringan |
| 3 | Alien | gel. 26 sampai 30, malam | 10 | 2,7 | Laser 4, jeda 0,5 s | 12 | - |
| 4 | Robot | gel. 21 sampai 30, siang dan malam | 9 | 2,8 | Tembak 8, jeda 1,5 s | 8 | - |
| 5 | Laser Robot | gel. 24 sampai 30, siang dan malam | 10 | 2,6 | 2 laser 7 | 15 | - |
| 6 | Drone Berat | gel. 26 sampai 29, siang atau malam | 10 | 5 | Tembak 8,4, jeda 1,5 s (terbang) | 10 | berlapis baja |
| 7 | Alien Gemuk | gel. 23 sampai 30, siang dan malam | 22 | 1,5 | Laser 4,8, jeda 0,5 s | 12 | hijau, tubuh lebar |
| 8 | Drone Pemburu | gel. 28 sampai 30, malam | 14,5 | 6,1 | Tembak 10,2, jeda 1,5 s (terbang) | 10 | merah |
| 9 | Mecha Robot | gel. 27 sampai 29, malam | 24 | 1,5 | 3 tembakan 8 | 25 | - |
| 10 | Robot Tank | gel. 30, malam | 18 | 1,6 | Meriam 14 (ledakan radius 3 m), jeda 2,8 s, jarak 24 m | 30 | robot tank |
| 11 | Robot Penghancur | gel. 30, malam | 23,4 | 2,8 | Tembak 12,8, jeda 1,5 s | 8 | abu gelap |
| 12 | Robot Anjing | gel. 30, malam | 14,4 | 6,8 | Gigit 14, terkam 22,4 | 15 | biru baja, berkaki empat |

**Bos babak ini:**

| Gel. | Bos | Waktu | Darah (Normal) |
|---|---|---|---|
| 25 | TITAN MECHA ROBOT | Siang | 650 |
| 30 | UFO RAKSASA | Malam | 800 |

### Babak 4: Kebangkitan Gaib (gelombang 31 sampai 40, siang 35% / malam 65%)

| Urutan | Musuh | Muncul | Darah | Kecepatan | Serangan | Hadiah koin | Ciri |
|---|---|---|---|---|---|---|---|
| 1 | Tuyul | gel. 33 sampai 40, malam | 6 | 4,6 | Lempar batu 5, curi koin 2 per detik | 20 | - |
| 2 | Banaspati | gel. 34 sampai 40, malam | 8 | 3,6 | Bola api 8, sentuh 8 | 25 | - |
| 3 | Kuyang | gel. 36 sampai 40, malam | 12 | 4,6 | Lempar batu 6,5, curi koin 2 per detik | 20 | wanita berambut panjang, hanya kepala terbang, paru-paru dan usus menjuntai |
| 4 | Bayangan Putih | gel. 31 sampai 40, malam | 10 | 3,4 | Sentuh 10, jeda 1,4 s | 25 | - |
| 5 | Kuntilanak | gel. 31 sampai 40, malam | 12 | 2,3 | Jeritan 12, jeda 3 s | 20 | - |
| 6 | Gundul Pringis | gel. 36 sampai 38, malam | 10,8 | 5,9 | Tubrukan 12, jeda 1,5 s | 20 | kepala botak menyeringai, menggelinding seperti bola |
| 7 | Pocong | gel. 32 sampai 40, malam | 12 | 4,2 | Tubrukan 12, jeda 1,5 s | 20 | - |
| 8 | Banaspati Biru | gel. 40, malam | 15,2 | 3,6 | Bola api 11,2, sentuh 11,2 | 25 | api biru |
| 9 | Hantu Kabut | gel. 40, malam | 18 | 3,7 | Sentuh 13, jeda 1,4 s | 25 | kabut lebar, ekor menjuntai, lengan panjang bercakar |
| 10 | Wewe Gombel | gel. 37 sampai 40, malam | 20,4 | 2,8 | Jeritan 15, jeda 3 s | 20 | biru pucat |
| 11 | Pocong Merah | gel. 37 sampai 40, malam | 20,4 | 4,8 | Tubrukan 15,6, jeda 1,5 s | 20 | hitam, bermahkota duri, ukuran lebih besar |
| 12 | Kuntilanak Merah | gel. 38 sampai 39, malam | 26,4 | 2,1 | Jeritan 18, jeda 3 s | 20 | merah darah |

**Bos babak ini:**

| Gel. | Bos | Waktu | Darah (Normal) |
|---|---|---|---|
| 35 | GREAT BANASPATI | Malam | 900 |
| 40 | GENDRUWO PENGUASA HUTAN | Malam | 1100 |

### Babak 5: Kiamat dan Penguasa Dunia (gelombang 41 sampai 50, siang 50% / malam 50%)

| Urutan | Musuh | Muncul | Darah | Kecepatan | Serangan | Hadiah koin | Ciri |
|---|---|---|---|---|---|---|---|
| 1 | Zombie | gel. 41 sampai 50, siang dan malam | 9 | 1,9 | Gigit 6, jeda 1 s | 5 | - |
| 2 | Zombie Pelempar | gel. 46 sampai 50, siang dan malam | 10,6 | 1,6 | Lempar batu 5, jeda 2,2 s | 8 | - |
| 3 | Banaspati | gel. 44 sampai 50, malam | 8 | 3,6 | Bola api 8, sentuh 8 | 25 | - |
| 4 | Robot | gel. 42 sampai 50, siang dan malam | 9 | 2,8 | Tembak 8, jeda 1,5 s | 8 | - |
| 5 | Monster | gel. 41 sampai 50, siang dan malam | 9 | 5,4 | Gigit 9, terkam 15 | 10 | - |
| 6 | Kuntilanak | gel. 43 sampai 50, siang dan malam | 12 | 2,3 | Jeritan 12, jeda 3 s | 20 | - |
| 7 | Alien Gemuk | gel. 46 sampai 50, siang dan malam | 22 | 1,5 | Laser 4,8, jeda 0,5 s | 12 | hijau, tubuh lebar |
| 8 | Pocong | gel. 45 sampai 50, siang dan malam | 12 | 4,2 | Tubrukan 12, jeda 1,5 s | 20 | - |
| 9 | Mecha Robot | gel. 44 sampai 50, malam | 24 | 1,5 | 3 tembakan 8 | 25 | - |
| 10 | Zombie Penjagal | gel. 47 sampai 48, malam | 23,4 | 1,4 | Gigit 10,2, jeda 1 s | 5 | zombie besar kemerahan, ukuran x1,45 |
| 11 | Monster Gajah | gel. 46 sampai 50, siang dan malam | 19,8 | 3,2 | Gigit 15,3, terkam 25,5 | 10 | abu, berbelalai dan bergading, ukuran x1,35 |
| 12 | Ratu Kuntilanak Hitam | gel. 46, siang | 31,2 | 2,8 | Jeritan 21,6, jeda 3 s | 20 | serba hitam, bermahkota duri dan bertanduk, mata merah menyala, cakar panjang, jubah compang-camping dan rantai |

#### Ekosistem Kiamat: makhluk berdarah di seluruh peta

Selama gelombang 41 sampai 50, semua jenis musuh dari Babak 1 sampai 4 (zombie, monster dan hewan mutasi, robot, hantu) juga hidup di peta sebagai makhluk liar berlumur darah, sekitar 20 makhluk sekaligus (14 di HP). Perilakunya seperti hewan liar:

- **Pasif:** tidak menyerang selama tidak diganggu. Jika ditembak, ditikam, atau terkena ledakan, ia langsung menyerang.
- **25% agresif:** ditentukan saat lahir; menyerang duluan jika kamu mendekat dalam sekitar 26 m (30 m yang terbang).
- **Tenang kembali:** berhenti mengejar jika kamu lebih dari 44 m, dan setelah 10 detik menjadi pasif lagi.
- **Siang dan malam:** hantu hanya muncul di malam hari; golongan lain siang dan malam. Yang mati diganti pelan-pelan tiap 8 sampai 14 detik.
- **Bukan musuh gelombang:** tidak dihitung dalam gelombang, tetapi memberi koin dan skor. Kekuatannya mengikuti gelombang saat itu.
- **Noda darah:** makhluk ekosistem berlumur darah merah (7 noda). Musuh gelombang di babak ini berlumur darah merah gelap yang lebih pekat dan lebih banyak (15 noda).
- Tampil di radar sebagai titik hijau muda (kuning saat menyerang).

**Bos babak ini:**

| Gel. | Bos | Waktu | Darah (Normal) |
|---|---|---|---|
| 45 | PENJAGA NERAKA | Siang | 1200 |
| 50 | RAJA KIAMAT | Malam | 2500 |

Sistem musuh "elite" acak sudah dihapus. Musuh yang lebih kuat adalah jenis tersendiri dengan nama dan warna berbeda, dan muncul di gelombang akhir tiap babak.

### Aturan umum angka

- **Darah musuh** = nilai dasar × pengali tingkat kesulitan: **Mudah x1,4 · Normal x2 · Susah x3**. Semua angka darah di bawah memakai **Normal** (dasar dalam kurung). Satuan sama dengan damage senjatamu (Sniper 13,5 per tembakan, Pistol 1,95, Pisau 2,4).
- **Damage ke kamu dan agen** = damage dasar × pengali kesulitan (Mudah x0,7 · Normal x1 · Susah x1,3) × pelindung. **Pengali damage gelombang lama (x2 sampai x3) sudah dihapus**: damage tidak lagi naik hanya karena nomor gelombang. Angka "Gel.1" dan "x2" pada tabel di bawah sudah tidak berlaku; pakai damage dasar.
  - Gantinya, **Kekuatan musuh biasa naik per babak (10 gelombang) dan sedikit demi sedikit di dalam babak.** Tiap babak punya pengali dasar, lalu naik 2% (darah dan damage) atau 1% (kecepatan serang) tiap gelombang di dalam babak. Pengali dasar babak 1 sampai 5: darah x1,0 / x1,15 / x1,35 / x1,6 / x1,9; damage x1,0 / x1,1 / x1,25 / x1,4 / x1,6; kecepatan serang (jeda serang dibagi) x1,0 / x1,0 / x1,06 / x1,12 / x1,2; kecepatan gerak x1,0 / x1,0 / x1,02 / x1,04 / x1,06. Contoh: gelombang 1 semua x1,0; gelombang 20 darah x1,36, damage x1,30; gelombang 50 darah x2,24, damage x1,89, kecepatan serang x1,31, kecepatan gerak x1,06. Setelah gelombang 50 (siklus berikutnya) darah +50% dan damage +30% per siklus. Hewan mutasi tidak dikali pengali ini.
  - **Bos:** darah bos naik 10% untuk setiap rekan di atas 3 (bos 15 dan 20 +10%, bos 25 dan 30 +20%, bos 35 dan 40 +30%, bos 45 dan 50 +5% per rekan: +20% dan +20%). Damage bos juga naik mengikuti gelombang (60% dari kenaikan musuh biasa) dan kecepatan serangnya 50% dari kenaikan musuh biasa. Penyesuaian khusus: UFO damage x1,25 dan serang 1,35x lebih sering; Ultramo gerak 1,25x dan serang 1,1x lebih sering; Kebo Iwa serang 1,05x; Gendruwo serang 1,1x; Penjaga Neraka dan Raja Kiamat damage x0,9.
  - Pelindung: Vest level 1/2/3 mengalikan damage badan x0,9 / x0,75 / x0,5. Helm sama untuk tembakan kepala.
- **Kebal setelah terkena serangan:** kamu 1 detik, agen 0,5 detik. Artinya kamu **paling banyak menerima 1 serangan per detik**, dari musuh sebanyak apa pun. Yang menentukan bahayanya adalah **besar satu serangan**, bukan jumlah musuh.
- **Darah kamu 100 poin**, tanpa pemulihan alami (lihat Medkit +50, meditasi, MEDIKA).
- **Waktu gelombang:** gelombang baru muncul **tiap 2 menit (120 detik)**, tanpa perlu menghabiskan musuh dulu, jadi musuh yang tersisa menumpuk (maksimal 150 musuh hidup). Saat bos hidup, waktu gelombang berhenti. Saat darah bos tinggal 10%, gelombang berikutnya langsung masuk (hanya satu, contoh bos gelombang 5 masuk gelombang 6), lalu berhenti lagi sampai bos mati. Setelah bos mati, 2 menit kemudian gelombang berikutnya masuk (contoh gelombang 7). Bos masih menunggu siang atau malam sesuai bosnya. Peluru terisi 35% tiap gelombang baru.
- **Munculnya:** jumlah musuh tiap gelombang mengikuti rancangan 50 gelombang (gel. 1: 8 × 2 = 16 musuh, gel. 10: 48, gel. 30: 80, gel. 50: 100, dikali pengali jumlah Mudah x0,75 · Normal x1 · Susah x1,3). Komposisi tiap gelombang ditentukan tema babak (lihat bagian Babak). Musuh biasa tersebar merata di seluruh peta (minimal 34 m dari kamu, bukan di dalam toko); musuh yang jauh dari deteksimu hanya berkeliaran sampai kamu mendekat. Maksimal 150 musuh hidup (100 di HP) hidup bersamaan. Mecha Robot maksimal 6 per gelombang. Waktu dominan tiap gelombang (siang atau malam) dicapai dengan mempercepat waktu.
- **Mengamuk (khusus bos):** darah di bawah 30% lalu kecepatan x1,4 dan memanggil pasukan lebih cepat. Pasukan panggilan tiap bos berbeda (lihat bagian Bos).
- **Salju dan badai salju abadi:** salju biasa memperlambat musuh 10%. Badai salju abadi (20 sampai 35 detik) memperlambat gerak dan serang semua pihak 40%.
- **Skill musuh semuanya otomatis** (tidak ada yang manual). Lama skill dan cooldown tertera pada tiap musuh. Hadiah = koin / skor (koin dikali 1,5 jika VITO hidup).

### Tabel serangan: darah, damage, jarak, rata-rata per detik, dan sasaran

**Toko:** ada 4 bangunan toko, di tengah tiap seperempat peta (tombol toko hanya aktif di dalamnya). Musuh jarak dekat, hantu penyerang jarak dekat, Kelelawar, Elang, dan Tuyul tidak bisa masuk. Penembak jarak jauh (Drone, Robot, Alien, Laser Robot, Mecha Robot, Penyihir, Banaspati, UFO, dan lainnya) tetap bisa menembak ke dalam.

**Tembakan kepala:** serangan musuh terbang (Drone, Kelelawar, Elang, Banaspati, Great Banaspati, Bayangan Putih) punya peluang 25% mengenai kepalamu. Kena kepala berarti damage 140% dan dikurangi oleh Helm, bukan Vest. Serangan area (Mecha Drone, UFO, lingkaran api) selalu dihitung badan. Musuh darat hanya mengenai kepala jika pelurunya tepat di atas 1,45 m dari tanah.

Semua angka **Normal**. "Dasar" adalah damage sebelum pengali kesulitan (Mudah x0,7 · Normal x1 · Susah x1,3). Pengali damage gelombang lama sudah dihapus.

**Hewan tidak ada di daftar ini.** Hewan jinak, hewan liar, dan hewan mutasi ada di **Daftar_Hewan.md**. Penyihir Agung dan Mecha Drone tidak lagi muncul sebagai musuh gelombang. Darah musuh biasa di tabel di atas belum dikali pengali darah per babak (lihat aturan umum di atas).

**Siapa yang diserang:** semua musuh hanya menyerang **kamu dan rekan AI yang bisa diserang** (MUSTANG tidak pernah diserang, LUMIO hanya oleh serangan udara). Sasaran dipilih lewat jarak dikurangi prioritas agen dalam 48 m. Musuh tidak menyerang hewan liar atau sesama musuh. Pengecualian: **Buaya** hanya menyerang kamu (bukan rekan AI) dan hanya dekat danau; **Tuyul** mencuri koin hanya darimu.

| Musuh | Muncul di gelombang | Darah Normal (dasar) | Serangan (dasar) | Jarak serang | Rata-rata per detik |
|---|---|---|---|---|---|
| Zombie biasa | 1 sampai 50 | 9 (4,5) | Gigit 6, jeda 1 s | 1,9 m | 6 |
| Zombie cepat | 3 sampai 50 | 6 | Gigit 5 | 1,9 m | 5 |
| Zombie kuat | 5 sampai 50 | 22,5 | Pukul 12 | 1,9 m | 12 |
| Zombie pelempar | 6 sampai 50 | 10,6 (5,3) | Lempar batu 5, jeda 2,2 s | 19 m | 2,3 |
| Zombie pelindung | 8 sampai 50 | 19,8 | Pukul 8 | 1,9 m | 8 |
| Zombie Tulang | 4 sampai 50 | 8,4 (4,2) | Lempar tulang 6, jeda 2 s | 18 m | 3 |
| Rusa Zombie | 3 sampai 50 | 10 (5) | Gigit 7, terkam 13 | gigit 1,9 m, terkam 3 sampai 9 m | 7 |
| Kelinci Zombie | 1 sampai 50 | 4 (2) | Gigit 4, terkam 10 | sama | 4 |
| Burung Zombie | 6 sampai 50 | 5 (2,5), terbang | Mematuk 8, jeda 3 s | menukik | 2,7 |
| Monster biasa | 11 sampai 50 | 9 (4,5) | Gigit 9, terkam 15 | gigit 1,9 m, terkam 3 sampai 9 m | 9 |
| Monster cepat | 12 sampai 50 | 5,9 | Gigit 8, terkam 14 | sama | 8 |
| Monster Gajah | 13 sampai 50 | 19,8 | Gigit 15, terkam 23 | sama | 15 |
| Monster penyergap | 14 sampai 50 | 7,7 | Gigit 12, terkam 19 | sama | 12 |
| Monster racun | 17 sampai 50 | 8 (4) | Lempar racun 6, jeda 2,4 s | 21 m | 2,5 |
| Robot biasa | 21 sampai 50 | 9 (4,5) | Tembak 8, jeda 1,5 s | 19 m | 5,3 |
| Drone | 22 sampai 50 | 5 (2,5), terbang | Tembak 6, jeda 1,5 s | 18 m | 4 |
| Alien Gemuk | 23 sampai 50 | 22 | Laser 4,8, jeda 0,5 s | 27 m | 9,6 |
| Laser Robot | 24 sampai 50 | 10 (5) | 2 laser 7, jeda sekitar 1,85 s | 35 m | 7,6 |
| Alien | 26 sampai 50 | 10 (5) | Laser 4, jeda 0,5 s | 27 m | 8 |
| Mecha Robot | 27 sampai 50 (maks 6 per gelombang) | 24 (12) | 3 tembakan 8, jeda sekitar 2,9 s | 24 m | 8,3 |
| Drone Pemburu | 28 sampai 50 | 14,5, terbang | Tembak 10 | 22 m | 6,8 |
| Kuntilanak | 31 sampai 50 | 12 (6) | Jeritan 12, jeda 3 s | 2,6 m | 4 |
| Bayangan Putih | 31 sampai 50 | 10 (5) | Sentuh 10, jeda 1,4 s | 1,8 m | 7,1 |
| Pocong | 32 sampai 50 | 12 (6) | Tubrukan 12, jeda 1,5 s | 2 m | 8 |
| Tuyul | 33 sampai 50 | 6 (3) | Lempar batu 5, jeda 1,8 sampai 2,8 s; curi koin 2 per detik | batu 24 m, curi koin 3 m | 2,2 (+2 koin) |
| Banaspati | 34 sampai 50 | 8 (4), terbang | Bola api 8 (jeda 1 s), sentuh 8 (jeda 1,5 s) | bola api 3 sampai 24 m, sentuh 2,2 m | 8 |
| Gundul Pringis / Kuntilanak Merah / Wewe Gombel / Pocong Merah / Kuyang / Hantu Kabut / Banaspati Biru | 36 sampai 40 | sekitar x1,7 sampai x2 dari biasa | x1,25 sampai x1,4 dari biasa | sama | - |
| Robot Gigant Tank | 10 sampai 50 | 28,8 | Meriam 18 (ledakan 3 m), jeda 2,8 s | 24 m | 6,5 |
| Ratu Kuntilanak Hitam | 46 sampai 50 | 31,2 | Jeritan 21,6, jeda 3 s | 2,6 m | 7,2 |
| UFO Raksasa (bos, gel. 30) | - | 800 (400) | Laser ledak area radius 7 m: 20 (jeda 5 s), sinar cahaya di bawah UFO 9 per 1 s | 76 m, sinar radius 4 m | 4 |
| Dracula (bos, gel. 35) | - | 880 (440) | Sambaran gigit 34 (menyembuhkan 2% darahnya), jeritan sonik area 16 (tiap 9 s) | sambar sampai 56 m, jeritan 32 m | 10 |
| Gendruwo (bos, gel. 40) | - | 1200 (600) | Bantingan area radius 16 m (maks 63, jeda 2 s), rekan dalam 16 m terkena 29 | area 16 m | 12,5 |
| Penjaga Neraka (bos, gel. 45) | - | 1200 (600) | Bantingan area 9 m (maks 34), bola api 3 sekaligus 20 (area 5,5 m, tiap 3,6 s), lautan api 3 zona radius 12 m 14 per detik (tiap 9 s), ledakan neraka radius 14 m (maks 34, tiap 13 s) | sampai 55 m | tinggi |
| Kebo Iwa (bos, gel. 15) | - | 440 (220) | Hantam palu batu area radius 12 m (maks 52, jeda 2 s) | area 12 m | 15 |
| Ultramo (bos, gel. 25) | - | 670 (335) | 3 tembakan beruntun 11, semburan 5 sinar area 19 tiap 7 s | 48 m | 4 |
| Minotaur (bos, gel. 20) | - | 540 (270) | Ketapel 3 batu beruntun 15 (area 3,5 m), seruduk 44, tanduk 34 | batu 62 m, seruduk 10 sampai 26 m | 10 (batu) |
| Cerberus (bos, gel. 5) | - | 190 (95) | Gigitan 3 kepala 31 (jeda 1,2 s), terkam 30 | gigit 4,4 m, terkam sampai 15 m | 26 (gigit) |
| Oars (bos, gel. 10) | - | 340 (170) | Bantingan area radius 14 m (maks 42, jeda 2 s), lempar batu 22 (area 4,5 m) | area 14 m, batu 40 m | 21 (batu) |
| Raja Kiamat (bos, gel. 50) | - | 2500 (1250) | Pukul 22, bantingan area 25 | area 9 m | 12,5 |

### Ringkasan

Ringkasan per babak ada di bagian **Sistem Babak dan Gelombang** di atas, dan angka lengkap tiap musuh ada di tabel serangan. Hadiah koin / skor: Zombie 5 / 10, Monster 10 / 20, Robot 8 / 15, Drone 10 / 20, Laser Robot 15 / 30, Alien 12 / 22, Mecha Robot 25 / 40, Kuntilanak dan Pocong 20 / 40, Bayangan Putih 25 / 50, Tuyul 20 / 35, Banaspati 25 / 50; bos 100 sampai 300 koin.

Catatan: darah bos = angka rancangan pada Normal (dasar dikali pengali kesulitan); setelah gelombang 50 bos mengulang dengan darah +50% tiap putaran 50 gelombang. "Skor" bertambah 1,5x untuk tembakan kepala.

### Detail per musuh

Bagian ini adalah catatan perilaku. Untuk angka damage dan darah yang berlaku, pakai tabel serangan di atas. Catatan perilaku hewan ada di Daftar_Hewan.md.

#### 1. Zombie (siang)
- **Darah:** 9. **Gerak:** 1,9 m/s (42% kecepatanmu), paling lambat.
- **Serangan:** gigit jarak 1,9 m, damage dasar 6, jeda 1 s. Berjalan memutari rintangan lewat navigasi.
- **Skill:** tidak ada. **Kekurangan:** lambat, tidak bisa naik atau melompat, mudah dikalahkan dari jauh.
- **Counter:** jaga jarak, tembak dari jauh. Dalam jumlah banyak menjadi tembok yang memperlambat gerak.

#### 2. Drone (siang dan malam, terbang)
- **Darah:** 5. **Gerak:** 5,5 m/s, mengorbit sasaran radius 13 m di ketinggian sekitar 5 m.
- **Serangan:** tembakan, damage dasar 6, kecepatan peluru 26 m/s, jeda tetap 1,5 s, jangkauan 22 m. Butuh garis pandang.
- **Kekurangan:** darah kecil. Peluru lambat dan bisa dihindari.
- **Counter:** tembakan senapan, LUMIO, AURIX, SPIKO (duri kena yang terbang).

#### 3. Robot (siang dan malam)
- **Darah:** 9. **Gerak:** 2,8 m/s (mundur dan menyamping saat menembak).
- **Serangan:** tembakan, damage dasar 8, peluru 34 m/s, jeda tetap 1,5 s, jangkauan 24 m.
- **Counter:** berlindung di balik bangunan; jarak jauh.

#### 4. Alien (siang dan malam)
- **Darah:** 10. **Gerak:** 2,7 m/s. Laser damage dasar 4, peluru 55 m/s, jeda tetap 0,5 s, jangkauan 27 m (paling sering menembak).
- **Counter:** tembak dari jarak lebih dari 27 m.

#### 5. Monster (siang)
- **Darah:** 9. **Gerak:** 5,4 m/s. Humanoid bertanduk. Gigit damage dasar 8; terkam damage dasar 14 (jeda 3,2 s).
- **Counter:** tembak sebelum jarak 9 m.

#### 6. Tuyul (malam, baru)
- **Darah:** 6. **Gerak:** 4,6 m/s. Anak kecil botak berkulit hijau, bukan hantu (bisa kena semua senjata).
- **Serangan jarak jauh:** melempar batu, damage dasar 5, peluru 17 m/s, jeda 1,8 sampai 2,8 s, jangkauan 24 m. Mendekat sampai 2,4 m.
- **Skill otomatis (mencuri koin):** jika berada dalam 3 m darimu dalam keadaan hidup, koinmu **berkurang 2 per detik** (muncul peringatan saat pertama kali). **Pencurian berhenti** jika kamu menyorotnya dengan senter (jarak 22 m, kerucut sorot), dan hanya terjadi **saat koinmu di atas 25**.
- **Kekurangan:** darah kecil, damage batu kecil.
- **Counter:** bunuh sebelum dekat (prioritas tinggi), granat, shotgun. WEBRA dapat menjerat.

#### 7. Kuntilanak (malam, hantu)
- **Darah:** 12. **Gerak:** 2,3 m/s, melayang dan menembus tembok.
- **Skill otomatis (teleportasi):** tiap 3,5 sampai 6,5 detik, jika jarak lebih dari 9 m, berpindah ke titik 40 sampai 60% lebih dekat, disertai tawa.
- **Serangan:** jeritan jarak 2,6 m, damage dasar 15, jeda 3 s, menimbulkan rasa takut (layar bergetar).
- **Kekurangan:** rentan **senter** (damage 1,6 darah per detik jika kena, jarak 22 m), LUMIO, MBAHAKA.

#### 8. Pocong (malam, hantu)
- **Darah:** 12. **Gerak:** 4,2 m/s dengan melompat (siklus 1,2 s, melompat 0,75 s). Tubrukan jarak 2 m damage dasar 14, jeda 1,5 s.
- **Kekurangan:** senter, LUMIO, MBAHAKA. Berhenti sesaat tiap lompatan.

#### 9. Bayangan Putih (malam, hantu, terbang)
- **Darah:** 10. **Gerak:** 3,4 m/s, terbang. **Skill otomatis (melesat):** jika sasaran 5 sampai 20 m, melesat 0,75 detik berkecepatan 4,4x, jeda 5 sampai 8 detik. Sentuhan damage dasar 10 (jeda 1,4 s).
- **Kekurangan:** senter, LUMIO, MBAHAKA.

#### 10. Laser Robot (siang dan malam)
- **Darah:** 10. **Gerak:** 2,6 m/s. Laser 7 damage dasar beruntun 2 tembakan (jeda 0,15 s antar tembakan, 1,7 s antar rentetan), peluru 75 m/s, jangkauan 44 m.
- **Counter:** berlindung; satu tembakan sniper tidak membunuhnya (10 darah, sniper 13,5, tembak kepala langsung mati).

#### 11. Banaspati (malam, hantu, terbang, api)
- **Darah:** 8. **Gerak:** 3,6 m/s, melayang 2,6 m di atas sasaran, menjaga jarak 5 sampai 12 m.
- **Skill otomatis:** melempar bola api (parabola), damage dasar 6, jeda 1 s, jarak 3 sampai 24 m. Bola api menyalakan api lokal kecil yang tidak menyebar (damage api tidak dikali pengali gelombang). Sentuhan jarak 2,2 m damage dasar 12, jeda 1,5 s.
- **Kekurangan:** MBAHAKA dengan air suci damage x3, senter, LUMIO.

#### 12. Mecha Robot (siang dan malam, maksimal 2 per gelombang)
- **Darah:** 24. **Gerak:** 1,5 m/s. Rentetan 3 tembakan damage dasar 7 (peluru 30 m/s, jeda tiap tembakan 0,15 s, jeda rentetan 2,6 s), jangkauan 30 m.
- **Counter:** lambat, tembak dari jauh, tembak kepala.

### Bos (gelombang 5, 10, 15, ... 50)

Darah bos (Normal) sama dengan angka di rancangan; bos tidak memakai pengali darah gelombang. Mengamuk di bawah 30% darah (kecepatan x1,4, memanggil lebih cepat). Setelah gelombang 50, bos mengulang dengan darah +50% tiap putaran 50 gelombang.

- **B1 Cerberus (gel. 5, siang):** zombie anjing besar berkepala tiga, ukuran sebesar Brutus. Menerkam cepat (30), menggigit dengan tiga kepala sekaligus (31); memanggil 2 zombie tiap 15 s.
- **B2 Oars (gel. 10, siang):** zombie raksasa 3 kali ukuran Brutus. Membanting tanah (area radius 14 m), melempar batu besar dari jauh; memanggil 3 zombie (biasa atau pelempar) tiap 14 s.
- **B3 Kebo Iwa (gel. 15, siang):** raksasa besar dengan palu batu, 2 kali Brutus. Hantaman palu menggetarkan tanah (area radius 12 m); memanggil 2 monster tiap 15 s.
- **B4 Minotaur (gel. 20, siang):** monster raksasa berkepala kerbau, 2,5 kali Brutus, bersenjata ketapel dari pohon. Menembak 3 batu beruntun dari jauh, menyeruduk cepat (44) lalu menanduk dari dekat (34); tanpa pasukan.
- **B5 Ultramo (gel. 25, siang):** robot perak-merah, 2 kali Brutus. 3 tembakan beruntun 11, tiap 7 s semburan 5 sinar area; memanggil 2 robot atau drone tiap 14 s.
- **B6 UFO Raksasa (gel. 30, malam):** 5 kali drone biasa, dengan cahaya terang di bawahnya (melukai pemain yang berdiri di bawahnya); laser area radius 7 m; memanggil 2 Drone Pemburu tiap 14 s.
- **B7 Dracula (gel. 35, malam):** kelelawar raksasa 5 kali kelelawar biasa. Menyambar dari udara dan menghisap darah (menyembuhkan dirinya), menjerit sonik berarea tiap 9 s; memanggil 3 kelelawar tiap 12 s.
- **B8 Gendruwo Penguasa Hutan (gel. 40, malam):** makhluk berambut tebal 3,4 kali Brutus; bantingan area radius 16 m; memanggil 2 hantu tiap 14 s.
- **B9 Penjaga Neraka (gel. 45, siang):** raksasa neraka bertanduk, gerak 2,4 m/s. Serangan: (1) bantingan area radius 9 m; (2) lautan api, tiap 9 detik membuat 3 zona api radius 12 m di sekitarmu selama 9 detik, 14 damage per detik; (3) bola api, 3 sekaligus tiap 3,6 detik, 20 damage dengan ledakan radius 5,5 m; (4) ledakan neraka tiap 13 detik, radius 14 m (damage sampai 34 jika dekat) dan meninggalkan api 7 detik, 18 damage per detik. Memanggil 3 musuh (Banaspati, Ratu Kuntilanak Hitam, Banaspati Biru) tiap 13 detik. Saat darah di bawah 30% semua serangan 30% lebih cepat.
- **B10 Raja Kiamat (gel. 50, malam):** malaikat berjubah putih bermuka datar, bersayap burung, dikelilingi api putih; terbang melayang dan menerangi malam di sekitarnya. 3 fase (100% sampai 65%, 65% sampai 30%, di bawah 30% mengamuk). Memanggil 3 musuh dari **semua babak (siang maupun malam)** tiap 12 detik. Serangan: lautan api putih (3 zona radius 11 m, tiap 9 detik), kilat biru-putih (1 sampai 3 sambaran, damage 18, ditandai lingkaran biru 0,85 detik sebelumnya), ledakan api putih jarak dekat (di bawah 9 m), dan terbang 6 detik lalu menghantam tanah (dentuman radius 13 m). Pohon, semak, dan bangunan dalam 26 m darinya terbakar api putih; hewan dalam 26 m berubah menjadi zombie api putih (maksimal 14); bulan merah menjadi putih.

**Aturan darah 10%:**
- Bos gelombang 5, 15, 25, 35, 45: saat darah tinggal 10%, gelombang berikutnya langsung masuk (hanya satu). Waktu gelombang berhenti sampai bos mati, lalu 2 menit kemudian gelombang berikutnya masuk.
- Bos gelombang 10, 20, 30, 40, 50: saat darah tinggal 10%, bos 5 gelombang sebelumnya ikut muncul dengan darah 20% (contoh: bos gelombang 10 hampir mati, muncul Cerberus berdarah 20%). Tidak ada gelombang baru; setelah semua bos mati, 2 menit kemudian gelombang berikutnya masuk.

### Cara melawan tiap golongan (ringkas)

- **Hantu (Kuntilanak, Pocong, Bayangan Putih, Banaspati, Great Banaspati):** senter (nyalakan, arahkan), LUMIO, MBAHAKA. Tembus tembok.
- **Hewan (Serigala, Harimau, Beruang, Elang, Buaya, Ular, Singa, Kelelawar):** AURIX, GAJARA (damage 7,5), GAJARA juga mengurangi damage mereka sebesar 40% (termasuk hewan zombie dan mutasi).
- **Penembak jauh (Robot, Alien, Laser Robot, Mecha Robot, Drone, Tuyul, bos mesin):** berlindung, mendekat saat jeda, sniper dan HA-YHA.
- **Terbang:** LUMIO, AURIX, SPIKO, shotgun.
- **Bos besar:** WEBRA (jaring 3 detik), AURIX (pusaran angin, 5% darah tersisa per detik), BUNGLO (meniru kamu), MYKRO tidak bisa merasuki bos.

## Daftar Musuh per Gelombang

Semua angka untuk kesulitan **Normal**, kecuali ada keterangan lain. Jumlah musuh Mudah = 0,75 kali dan Susah = 1,3 kali jumlah Normal. Darah Mudah = 0,7 kali dan Susah = 1,5 kali darah Normal. Damage Mudah x0,7, Susah x1,3.

## Aturan umum

- Tiap gelombang bertahan 2 menit. Gelombang berikutnya datang setelah 2 menit, atau lebih cepat saat bos sedang di bawah 10% darah (aturan bos ada di Daftar_Musuh.md).
- Gelombang 51 ke atas mengulang pola gelombang 1 sampai 50, bosnya +50% darah tiap putaran.
- **Kekuatan musuh biasa naik per babak (10 gelombang) dan sedikit demi sedikit di dalam babak.** Tiap babak punya pengali dasar, lalu naik 2% (darah dan damage) atau 1% (kecepatan serang) tiap gelombang di dalam babak. Pengali dasar babak 1 sampai 5: darah x1,0 / x1,15 / x1,35 / x1,6 / x1,9; damage x1,0 / x1,1 / x1,25 / x1,4 / x1,6; kecepatan serang (jeda serang dibagi) x1,0 / x1,0 / x1,06 / x1,12 / x1,2; kecepatan gerak x1,0 / x1,0 / x1,02 / x1,04 / x1,06. Contoh: gelombang 1 semua x1,0; gelombang 20 darah x1,36, damage x1,30; gelombang 50 darah x2,24, damage x1,89, kecepatan serang x1,31, kecepatan gerak x1,06. Setelah gelombang 50 (siklus berikutnya) darah +50% dan damage +30% per siklus. Hewan mutasi tidak dikali pengali ini.
- **Bos:** darah bos naik 10% untuk setiap rekan di atas 3 (bos 15 dan 20 +10%, bos 25 dan 30 +20%, bos 35 dan 40 +30%, bos 45 dan 50 +5% per rekan: +20% dan +20%). Damage bos juga naik mengikuti gelombang (60% dari kenaikan musuh biasa) dan kecepatan serangnya 50% dari kenaikan musuh biasa. Penyesuaian khusus: UFO damage x1,25 dan serang 1,35x lebih sering; Ultramo gerak 1,25x dan serang 1,1x lebih sering; Kebo Iwa serang 1,05x; Gendruwo serang 1,1x; Penjaga Neraka dan Raja Kiamat damage x0,9.
- Tidak ada sistem musuh acak yang lebih kuat. Musuh yang lebih kuat adalah jenis tersendiri dengan nama, warna, dan ukuran berbeda, dan muncul di gelombang akhir tiap babak.
- Waktu: tiap gelombang adalah 1 siklus siang-malam 24 jam yang berlangsung 2 menit. Gelombang 1 sampai 30 mulai pukul 06.00, gelombang 31 sampai 50 mulai pukul 18.00. Gelombang 0 (awal permainan) adalah satu siklus tanpa musuh. Gelombang bos mengikuti darah bos, dan setelah bos gel. 10, 20, 30, 40 ada gelombang penenang tanpa musuh. Cuaca dan waktu terkunci selama permainan. Musuh siang dan malam bisa muncul bersamaan.
- Kolom Jumlah adalah total musuh per gelombang. Jenis dipilih acak dari kolom Jenis musuh, jadi tiap jenis kira-kira sama banyak.

## Jumlah varian musuh (sama di tiap babak)

Tiap babak punya **12 varian** musuh. Jumlah varian di urutan gelombang yang sama juga sama di semua babak:

| Urutan gelombang dalam babak | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Jumlah varian | 2 | 3 | 3 | 4 | 5 | 5 | 6 | 7 | 8 | 10 |

Contoh: gelombang 1, 11, 21, 31, 41 masing-masing 2 varian; gelombang 2, 12, 22, 32, 42 masing-masing 3 varian; sampai gelombang 10, 20, 30, 40, 50 masing-masing 10 varian.

## Daftar gelombang 1 sampai 50

### Babak 1: Wabah Zombie (1-10)

Varian babak ini (12): Zombie, Kelinci Zombie, Zombie Cepat, Rusa Zombie, Zombie Tulang, Zombie Kuat, Zombie Pelempar, Burung Zombie, Zombie Pelindung, Zombie Rusa Tulang, Zombie Penjagal, Zombie Gajah.

| Gel. | Waktu | Jumlah varian | Jumlah musuh (Mudah / Normal / Susah) | Jenis musuh | Bos |
|---|---|---|---|---|---|
| 1 | Mulai 06.00 | 2 | 12 / 16 / 21 | Zombie, Kelinci Zombie | - |
| 2 | Mulai 06.00 | 3 | 15 / 20 / 26 | Zombie, Kelinci Zombie, Zombie Cepat | - |
| 3 | Mulai 06.00 | 3 | 18 / 24 / 31 | Zombie, Zombie Cepat, Rusa Zombie | - |
| 4 | Mulai 06.00 | 4 | 18 / 24 / 31 | Zombie, Zombie Cepat, Rusa Zombie, Zombie Tulang | - |
| 5 | Mulai 06.00 | 5 | 21 / 28 / 36 | Zombie, Zombie Cepat, Rusa Zombie, Zombie Tulang, Zombie Kuat | CERBERUS (darah 190, Siang) |
| 6 | Mulai 06.00 | 5 | 24 / 32 / 42 | Zombie, Zombie Cepat, Zombie Tulang, Zombie Pelempar, Burung Zombie | - |
| 7 | Mulai 06.00 | 6 | 27 / 36 / 47 | Zombie, Zombie Kuat, Zombie Pelempar, Zombie Tulang, Rusa Zombie, Burung Zombie | - |
| 8 | Mulai 06.00 | 7 | 30 / 40 / 52 | Zombie, Zombie Cepat, Zombie Kuat, Zombie Pelempar, Zombie Pelindung, Zombie Tulang, Kelinci Zombie | - |
| 9 | Mulai 06.00 | 8 | 33 / 44 / 57 | Zombie, Zombie Kuat, Zombie Pelempar, Zombie Pelindung, Zombie Tulang, Rusa Zombie, Kelinci Zombie, Zombie Rusa Tulang | - |
| 10 | Mulai 06.00 | 10 | 36 / 48 / 62 | Zombie, Zombie Cepat, Zombie Kuat, Zombie Pelempar, Zombie Pelindung, Zombie Tulang, Burung Zombie, Zombie Penjagal, Zombie Gajah, Kelinci Zombie | OARS (darah 340, Siang) |

### Babak 2: Hutan Mutasi (11-20)

Varian babak ini (12): Monster, Ular Mutasi, Monster Cepat, Elang Mutasi, Monster Gajah, Harimau Mutasi, Monster Penyergap, Singa Mutasi, Monster Racun, Serigala Mutasi, Kelelawar Mutasi, Beruang Mutasi.

| Gel. | Waktu | Jumlah varian | Jumlah musuh (Mudah / Normal / Susah) | Jenis musuh | Bos |
|---|---|---|---|---|---|
| 11 | Mulai 06.00 | 2 | 30 / 40 / 52 | Monster, Ular Mutasi | - |
| 12 | Mulai 06.00 | 3 | 30 / 40 / 52 | Monster, Monster Cepat, Elang Mutasi | - |
| 13 | Mulai 06.00 | 3 | 33 / 44 / 57 | Monster, Monster Gajah, Harimau Mutasi | - |
| 14 | Mulai 06.00 | 4 | 36 / 48 / 62 | Monster, Monster Cepat, Monster Penyergap, Harimau Mutasi | - |
| 15 | Mulai 06.00 | 5 | 36 / 48 / 62 | Monster, Monster Penyergap, Singa Mutasi, Harimau Mutasi, Ular Mutasi | KEBO IWA (darah 440, Siang) |
| 16 | Mulai 06.00 | 5 | 39 / 52 / 68 | Monster, Monster Cepat, Monster Gajah, Elang Mutasi, Singa Mutasi | - |
| 17 | Mulai 06.00, hujan (kelelawar mutasi) | 6 | 42 / 56 / 73 | Monster, Monster Cepat, Monster Gajah, Monster Racun, Serigala Mutasi, Kelelawar Mutasi | - |
| 18 | Mulai 06.00, gerhana (serigala mutasi) | 7 | 45 / 60 / 78 | Monster, Monster Cepat, Monster Gajah, Monster Penyergap, Monster Racun, Serigala Mutasi, Kelelawar Mutasi | - |
| 19 | Mulai 06.00 | 8 | 48 / 64 / 83 | Monster, Monster Cepat, Monster Penyergap, Monster Racun, Harimau Mutasi, Singa Mutasi, Beruang Mutasi, Ular Mutasi | - |
| 20 | Mulai 06.00 | 10 | 51 / 68 / 88 | Monster, Monster Cepat, Monster Gajah, Monster Penyergap, Monster Racun, Harimau Mutasi, Singa Mutasi, Beruang Mutasi, Ular Mutasi, Elang Mutasi | MINOTAUR (darah 540, Siang) |

### Babak 3: Invasi Mesin (21-30)

Varian babak ini (12): Robot, Robot Cepat, Drone, Alien Gemuk, Laser Robot, Drone Berat, Alien, Mecha Robot, Drone Pemburu, Robot Penghancur, Robot Anjing, Robot Tank.

| Gel. | Waktu | Jumlah varian | Jumlah musuh (Mudah / Normal / Susah) | Jenis musuh | Bos |
|---|---|---|---|---|---|
| 21 | Mulai 06.00 | 2 | 39 / 52 / 68 | Robot, Robot Cepat | - |
| 22 | Mulai 06.00 | 3 | 42 / 56 / 73 | Robot, Drone, Robot Cepat | - |
| 23 | Mulai 06.00 | 3 | 45 / 60 / 78 | Robot, Alien Gemuk, Drone | - |
| 24 | Mulai 06.00 | 4 | 48 / 64 / 83 | Robot, Drone, Alien Gemuk, Laser Robot | - |
| 25 | Mulai 06.00 | 5 | 51 / 68 / 88 | Robot, Drone, Alien Gemuk, Laser Robot, Robot Cepat | ULTRAMO (darah 670, Siang) |
| 26 | Mulai 06.00 | 5 | 51 / 68 / 88 | Robot, Drone, Drone Berat, Laser Robot, Alien | - |
| 27 | Mulai 06.00 | 6 | 54 / 72 / 94 | Robot, Alien Gemuk, Drone, Laser Robot, Alien, Mecha Robot | - |
| 28 | Mulai 06.00, mendung (drone) | 7 | 57 / 76 / 99 | Robot, Drone, Alien Gemuk, Laser Robot, Alien, Mecha Robot, Drone Pemburu | - |
| 29 | Mulai 06.00 | 8 | 60 / 80 / 104 | Robot, Robot Cepat, Alien Gemuk, Drone, Drone Berat, Laser Robot, Alien, Mecha Robot | - |
| 30 | Mulai 06.00, mendung, 3 fase | 10 | 60 / 80 / 104 | Robot, Robot Cepat, Alien Gemuk, Robot Penghancur, Drone, Drone Pemburu, Laser Robot, Robot Anjing, Alien, Robot Tank | UFO RAKSASA (darah 800, Malam) |

### Babak 4: Kebangkitan Gaib (31-40)

Varian babak ini (12): Kuntilanak, Bayangan Putih, Pocong, Tuyul, Banaspati, Kuyang, Gundul Pringis, Wewe Gombel, Pocong Merah, Kuntilanak Merah, Hantu Kabut, Banaspati Biru.

| Gel. | Waktu | Jumlah varian | Jumlah musuh (Mudah / Normal / Susah) | Jenis musuh | Bos |
|---|---|---|---|---|---|
| 31 | Mulai 18.00, hujan-kabut | 2 | 42 / 56 / 73 | Kuntilanak, Bayangan Putih | - |
| 32 | Mulai 18.00, hujan-kabut | 3 | 45 / 60 / 78 | Kuntilanak, Pocong, Bayangan Putih | - |
| 33 | Mulai 18.00, hujan-kabut | 3 | 48 / 64 / 83 | Pocong, Bayangan Putih, Tuyul | - |
| 34 | Mulai 18.00, hujan-kabut | 4 | 51 / 68 / 88 | Kuntilanak, Pocong, Tuyul, Banaspati | - |
| 35 | Mulai 18.00, hujan-kabut | 5 | 54 / 72 / 94 | Kuntilanak, Pocong, Bayangan Putih, Tuyul, Banaspati | DRACULA (darah 880, Malam) |
| 36 | Mulai 18.00, hujan-kabut | 5 | 54 / 72 / 94 | Banaspati, Bayangan Putih, Tuyul, Kuyang, Gundul Pringis | - |
| 37 | Mulai 18.00, hujan-kabut | 6 | 57 / 76 / 99 | Kuntilanak, Pocong, Bayangan Putih, Wewe Gombel, Pocong Merah, Gundul Pringis | - |
| 38 | Mulai 18.00, hujan-kabut | 7 | 60 / 80 / 104 | Kuntilanak, Pocong, Banaspati, Gundul Pringis, Kuntilanak Merah, Tuyul, Bayangan Putih | - |
| 39 | Mulai 18.00, hujan-kabut | 8 | 63 / 84 / 109 | Kuntilanak, Pocong, Bayangan Putih, Tuyul, Banaspati, Wewe Gombel, Pocong Merah, Kuntilanak Merah | - |
| 40 | Mulai 18.00, hujan-kabut | 10 | 63 / 84 / 109 | Kuntilanak, Pocong, Bayangan Putih, Tuyul, Banaspati, Wewe Gombel, Pocong Merah, Kuyang, Hantu Kabut, Banaspati Biru | GENDRUWO PENGUASA HUTAN (darah 1200, Malam) |

### Babak 5: Kiamat dan Penguasa Dunia (41-50)

Varian babak ini (12): Zombie, Monster, Robot, Kuntilanak, Mecha Robot, Banaspati, Pocong, Ratu Kuntilanak Hitam, Alien Gemuk, Zombie Pelempar, Monster Gajah, Zombie Penjagal.

| Gel. | Waktu | Jumlah varian | Jumlah musuh (Mudah / Normal / Susah) | Jenis musuh | Bos |
|---|---|---|---|---|---|
| 41 | Mulai 18.00, langit merah | 2 | 54 / 72 / 94 | Zombie, Monster | - |
| 42 | Mulai 18.00, langit merah | 3 | 57 / 76 / 99 | Zombie, Monster, Robot | - |
| 43 | Mulai 18.00, langit merah | 3 | 60 / 80 / 104 | Monster, Robot, Kuntilanak | - |
| 44 | Mulai 18.00, langit merah | 4 | 63 / 84 / 109 | Robot, Mecha Robot, Banaspati, Monster | - |
| 45 | Mulai 18.00, langit merah | 5 | 66 / 88 / 114 | Zombie, Monster, Robot, Kuntilanak, Pocong | PENJAGA NERAKA (darah 1200, Siang) |
| 46 | Mulai 18.00, langit merah | 5 | 63 / 84 / 109 | Ratu Kuntilanak Hitam, Monster, Alien Gemuk, Zombie Pelempar, Monster Gajah | - |
| 47 | Mulai 18.00, langit merah | 6 | 66 / 88 / 114 | Kuntilanak, Pocong, Banaspati, Zombie Pelempar, Alien Gemuk, Zombie Penjagal | - |
| 48 | Mulai 18.00, langit merah | 7 | 69 / 92 / 120 | Zombie, Monster, Robot, Mecha Robot, Kuntilanak, Pocong, Zombie Penjagal | - |
| 49 | Mulai 18.00, langit merah | 8 | 72 / 96 / 125 | Zombie, Zombie Pelempar, Monster, Monster Gajah, Robot, Alien Gemuk, Kuntilanak, Pocong | - |
| 50 | Mulai 18.00, langit merah | 10 | 75 / 100 / 130 | Zombie, Zombie Pelempar, Monster, Monster Gajah, Robot, Alien Gemuk, Mecha Robot, Kuntilanak, Pocong, Banaspati | RAJA KIAMAT (darah 2500, Malam) |

## Musuh kuat tiap babak

Musuh berikut punya nama, warna, dan ukuran sendiri, dan muncul di gelombang akhir tiap babak. Darah memakai darah dasar x2 (Normal), sebelum pengali gelombang.

| Musuh | Dasar | Darah | Damage | Kecepatan | Ukuran | Warna |
|---|---|---|---|---|---|---|
| Zombie Gajah | Zombie | 28,8 | x2 dari dasar | x0,7 | x1,5 | abu, bergading dan berbelalai |
| Zombie Rusa Tulang | Rusa Zombie | 24 | x1,6 dari dasar | x1 | x1,2 | putih tulang |
| Zombie Penjagal | Zombie | 23,4 | x1,7 dari dasar | x0,8 | x1,4 | abu baja |
| Monster Gajah | Monster | 19,8 | x1,7 dari dasar | x0,6 | x1,4 | abu, bergading dan berbelalai |
| Alien Gemuk | Alien | 22 | x1,2 dari dasar | x0,6 | x1,1 | hijau, tubuh lebar |
| Robot Penghancur | Robot | 23,4 | x1,6 dari dasar | x1 | x1,3 | abu gelap |
| Drone Pemburu | Drone | 14,5 | x1,7 dari dasar | x1,1 | x1,2 | merah |
| Robot Anjing | Robot Anjing | 14,4 | x1,4 dari dasar | x1,1 | x1,2 | biru baja (berkaki empat) |
| Robot Tank | Robot Tank | 18 | x1 dari dasar | x1 | x1 | abu jingga |
| Gundul Pringis | Pocong | 10,8 | x1 dari dasar | x1,4 | x1 | kulit gelap, botak |
| Kuntilanak Merah | Kuntilanak | 26,4 | x1,5 dari dasar | x0,9 | x1,1 | merah |
| Wewe Gombel | Kuntilanak | 20,4 | x1,2 dari dasar | x1,2 | x1,1 | biru pucat |
| Pocong Merah | Pocong | 20,4 | x1,3 dari dasar | x1,1 | x1,1 | merah bermahkota emas |
| Kuyang | Tuyul | 12 | x1,3 dari dasar | x1 | x1,2 | merah muda, usus menjuntai |
| Hantu Kabut | Bayangan Putih | 18 | x1,3 dari dasar | x1,1 | x1,1 | biru pucat |
| Banaspati Biru | Banaspati | 15,2 | x1,4 dari dasar | x1 | x1,2 | api biru |
| Ratu Kuntilanak Hitam | Kuntilanak | 31,2 | x1,8 dari dasar | x1,2 | x1,2 | hitam |

## Detail musuh

Darah, kecepatan, serangan, dan urutan musuh dari terlemah ke terkuat tiap babak ada di **Daftar_Musuh.md**. Hewan jinak, hewan liar, dan hewan mutasi ada di **Daftar_Hewan.md**.

## Daftar Hewan: Jinak dan Liar

Hewan dipisah dari daftar musuh. Hewan jinak dan hewan liar adalah bagian ekosistem peta (tidak termasuk musuh gelombang). Hewan mutasi adalah musuh gelombang Babak 2 dan ada di Daftar_Musuh.md (bagian Babak 2). Hewan yang berubah menjadi zombie (Rusa Zombie, Kelinci Zombie, Burung Zombie) dihitung musuh dan ada di Daftar_Musuh.md. Angka untuk kesulitan **Normal**. Waktu tiap gelombang ada di Daftar_Gelombang.md.

## Hewan jinak (tidak pernah menyerang)

Menembak hewan jinak mengurangi skor 20 dan memunculkan peringatan.

| Hewan | Jumlah di peta | Perilaku | Versi zombie | Bisa dirasuki MYKRO |
|---|---|---|---|---|
| Rusa | 18 | Berkeliaran di hutan, lari saat kamu mendekat (8 m) | Rusa Zombie (gel. 3) | Ya (bentuk rusa) |
| Kelinci | 26 | Melompat-lompat, lari saat kamu mendekat (4,5 m) | Kelinci Zombie (gel. 1) | Ya (bentuk kelinci) |
| Bebek | 20 di danau, 6 di sungai | Berenang di danau dan sungai (lebih jarang di sungai), berjalan di tepi kolam dan rumput untuk mencari makan lalu kembali ke air; malam hari tidur di semak dekat air | - | Tidak |
| Burung | 30 | Terbang berputar di siang hari | Burung Zombie (gel. 6) | Tidak |
| Gagak | 8 | Terbang berputar mengikuti kamu di malam hari | - | Tidak |

## Hewan liar (ekosistem)

Hewan liar hidup di peta sebagai bagian ekosistem dan tampil di radar dan peta penuh sebagai titik hijau (kuning saat sedang menyerang).

**Perilaku:**

- Berkeliaran pelan dan **tidak menyerang** selama tidak diganggu.
- **Menyerang jika diserang:** ditembak, ditikam, atau terkena ledakan. Serigala, singa, dan kelelawar membawa kawanannya (dalam 25 m) ikut menyerang.
- **25% hewan agresif:** begitu lahir sudah ditentukan, dan menyerang duluan jika kamu mendekat dalam sekitar 26 m (30 m untuk yang terbang, 7 m jika kamu bersembunyi di semak).
- **Tenang kembali:** hewan yang menyerang berhenti mengejar jika kamu lebih dari 44 m darinya, dan setelah 10 detik tanpa mengejar ia menjadi pasif lagi (tidak lagi agresif).
- **Bukan musuh gelombang:** tidak dihitung dalam gelombang, tidak ditarget rekan AI selama pasif, dan memberi koin serta skor bila dibunuh.

**Siang dan malam:**

| Waktu | Hewan (jumlah di peta) |
|---|---|
| Siang (hari terang) | Harimau 3, Singa 2, Beruang 3, Ular 4, Elang 3 |
| Malam (gelap), nokturnal | Serigala 5, Kelelawar 5 |

Saat peralihan waktu, hewan yang salah waktu menghilang jika berada lebih dari 45 m dari kamu, lalu hewan waktu baru muncul di tempat jauh dari kamu (lebih dari 45 m). Hewan yang mati diganti pelan-pelan (sekitar satu ekor tiap 20 sampai 35 detik). Saat game dimulai ulang, populasi dibuat baru.

| Hewan | Waktu | Jumlah | Darah Normal | Kecepatan | Serangan |
|---|---|---|---|---|---|
| Buaya | Selalu, di danau | 16 | 16 | 2,4 | Gigit 10 dari dekat (penunggu danau, menyerang yang mendekat) |
| Harimau | Siang | 3 | 10 | 6 | Terkam 16 |
| Singa | Siang | 2 | 12 | 6,4 | Terkam 18 |
| Beruang | Siang | 3 | 28 | 3,6 | Cakar 22, jeda 1,3 s |
| Ular | Siang | 4 | 6 | 4,4 | Gigit 5, terkam dari pohon 15 |
| Elang | Siang | 3 | 5 | 8 | Menukik 15, jeda 4 s |
| Serigala | Malam | 5 | 8 | 6,2 | Terkam 9 |
| Hyena | Malam | 4 | 8 | 6,2 | Terkam 9 |
| Manusia Serigala | Malam | 3 | 14 | 5,2 | Terkam 13 |
| Kelelawar | Malam | 5 | 5 | 7 | Menukik gigit 12, jeda 3 s |

Buaya tetap penunggu danau dan tidak mengikuti aturan pasif di atas. Di malam hari ekosistem berisi serigala, hyena, manusia serigala, dan kelelawar yang juga pasif dan 25% agresif.

## MYKRO (kelinci berjamur)

MYKRO bisa merasuki **musuh** (termasuk hewan mutasi dan zombie hewan), **buaya**, **rusa**, dan **kelinci**. Yang dipilih adalah yang paling kuat (darah terbesar) dalam jarak 30 m. Bebek, burung, dan gagak belum bisa dirasuki.

## Catatan perilaku hewan liar

Bagian ini hanya catatan perilaku. Hewan liar hidup di peta sebagai ekosistem (pasif, kecuali diserang atau 25% agresif). Versi mutasinya adalah musuh gelombang Babak 2. Buaya adalah penunggu danau, dan Manusia Serigala hanya penampakan malam. Angka damage dan darah memakai tabel di atas.

### Kelelawar (malam)
- **Darah:** 5. **Gerak:** 7 m/s, terbang rendah (4,5 m), mengitari sasaran radius 9 m.
- **Skill otomatis (menukik):** jika sasaran dalam 30 m, menukik 13 m/s dan menggigit jika sampai 1,7 m: damage dasar 12. Setelah gigit atau meleset, jeda 3 detik. Tidak bisa dijaring WEBRA (terbang).
- **Kekurangan:** darah sangat kecil, kena dalam satu tembakan hampir semua senjata.
- **Counter:** tembak saat menukik lurus, AURIX (cakar) dan LUMIO (laser terbang), shotgun.

### Ular (siang)
- **Darah:** 6. **Gerak:** 4,4 m/s. Tubuh panjang yang meliuk (18 ruas).
- **Serangan:** gigit jarak dekat damage dasar 5, jeda 1 s. **Terkam:** dari jarak 3 sampai 9 m melompat 0,5 detik berkecepatan 3x, damage dasar 15, jeda 3,2 s.
- **Skill otomatis (memanjat pohon):** tiap sekitar 9 sampai 15 detik, jika sasaran 9 sampai 26 m, ular memanjat pohon terdekat (dalam 11 m, tinggi pohon 3 m ke atas) sampai tinggi hingga 3,8 m. Dari atas, jika sasaran dalam 13 m, ular **melompat menerkam** selama 0,65 detik, damage dasar 17. Turun lagi jika sasaran menjauh (lebih dari 30 m) atau setelah 16 detik.
- **Kekurangan:** darah kecil, lambat saat memanjat, lompatan bisa dihindari dengan bergerak ke samping.
- **Counter:** tembak saat memanjat (diam), AURIX dan GAJARA (damage ke hewan), hindari berdiri dekat pohon.

### Serigala (malam)
- **Darah:** 8. **Gerak:** 6,2 m/s. Muncul **berpasangan** (setiap serigala memanggil satu serigala tambahan).
- **Serangan:** gigit damage dasar 9. **Terkam** (jarak 3 sampai 9 m, 0,5 detik, kecepatan 3x, jeda 3,2 s): damage dasar 15.
- **Kekurangan:** darah kecil. **Counter:** shotgun, AURIX, GAJARA, BRUTUS sebagai tameng.

### Elang (siang, terbang)
- **Darah:** 5. **Gerak:** 8 m/s, mengitari radius 14 m di ketinggian 13 m.
- **Skill otomatis (menukik):** jika sasaran dalam 45 m, menukik 17 m/s, cakar damage dasar 15 (jeda 4 detik, juga bila meleset).
- **Counter:** tembak saat menukik. AURIX dan LUMIO bisa menyerangnya.

### Hyena (malam)
- **Darah:** 8. **Gerak:** 6,2 m/s. Terkam 9 (damage dasar). Mirip serigala tetapi lebih kecil, berbulu cokelat keabuan, dan sedikit lebih lambat.
- **Counter:** sama seperti serigala; jangan biarkan berkelompok.

### Manusia Serigala (malam)
- **Darah:** 14. **Gerak:** 5,2 m/s. Gigit 13, terkam 19 (damage dasar).
- **Counter:** MBAHAKA dan GAJARA tidak khusus; gunakan senapan, tameng BRAVO/BRUTUS.

### Harimau (siang)
- **Darah:** 10. **Gerak:** 6 m/s. Gigit 16, terkam 22 (damage dasar).
- **Kekurangan:** kena AURIX dan GAJARA (damage hewan). **Counter:** shotgun, BRUTUS.

### Singa (siang)
- **Darah:** 12. **Gerak:** 6,4 m/s. Gigit 18, terkam 24 (damage dasar), jeda terkam 3,2 s. Peluang terkam mulai jarak 9 m.
- **Counter:** sama seperti harimau. Lebih berbahaya karena lebih cepat dan lebih kuat.

### Buaya (selalu, di danau)
- **Darah:** 16. **Gerak:** 2,4 m/s. Gigit damage dasar 10, jeda 1,8 s. Hanya menyerang kamu, hanya saat kamu di dekat danau.
- **Counter:** hindari tepian danau, tembak dari jauh.

### Beruang (siang)
- **Darah:** 28. **Gerak:** 3,6 m/s. Hantaman damage dasar 22, jeda 1,3 s, jarak 2,6 m, layar bergetar. Lebih sering menjatuhkan item (55%).
- **Counter:** senjata damage besar, BRUTUS, GAJARA.

## Panduan agen AI: kekuatan, combo, kelemahan, dan counter

Berdasarkan angka terbaru. Aturan pilihan: maksimal 3 agen per permainan; hewan (MUSTANG, AURIX, BUNGLO, GAJARA, WEBRA, SPIKO, MYKRO) hanya boleh satu. "Counter" di sini berarti dua hal: musuh atau situasi yang paling mengalahkan agen itu, dan cara menutup kelemahannya.

Catatan umum:
- Musuh memilih sasaran berdasarkan jarak dikurangi prioritas. Prioritas tertinggi: BRUTUS dan GAJARA (45), BRAVO (30), CABBAGE (24; 50 saat raksasa), AXEL (18), MEDIKA (12), MYKRO saat boost (40), TWIN (8), SPIKO (5), kamu (3), WEBRA (−10), BUNGLO dan MYKRO setelah boost (−30); kelinci MYKRO tidak diincar sama sekali.
- Kamu hanya bisa terluka satu kali per detik. Tameng yang menarik serangan melindungi kamu.
- Pengali damage musuh naik sampai x3 di gelombang 26, jadi agen berdarah kecil cepat gugur di gelombang tinggi.

### Daftar agen (urut abjad)

#### AURIX (elang emas, darah 80%)
- **Kekuatan:** terbang 8 m/s, pusaran angin 10 detik (radius 13 m, cooldown 120 s) memangkas 5% darah tersisa per detik. Besar melawan bos.
- **Combo:** AXEL + BRAVO + AURIX (bos), AURIX + HA-YHA + BRUTUS.
- **Kelemahan:** hanya menyerang hewan (2 dmg), rapuh, hanya kena musuh jarak jauh dan terbang.
- **Counter:** Drone, Elang, Banaspati, Kelelawar. Tutup dengan LUMIO dan tameng.

#### BUNGLO (bunglon, darah 60%)
- **Kekuatan:** berubah menjadi kamu 12 detik. Otomatis memilih senjata terbaik dari semua senjata yang kamu punya (damage x1,2, jeda tembak /1,2, memakai peluru milikmu dan pindah senjata jika habis), darah 120. Dengan senapan serbu atau senapan mesin, DPS-nya sekitar 55 sampai 88, jauh di atas agen mana pun (BRAVO 9). Cooldown 120 s berkurang oleh Helm (terendah 60 s). Paling jarang diincar (prioritas −30). Termasuk agen terkuat jika kamu punya banyak senjata, terutama bersama MUSTANG (10 slot).
- **Combo:** BUNGLO + AXEL + BRAVO. BUNGLO + BRUTUS (aman).
- **Kelemahan:** aktif 10% sampai 20% waktu (12 detik per 120 sampai 60 detik), lambat dan rapuh sebagai bunglon, bencana mengincarnya saat berubah, setelah kembali darahnya dibagi dua. Kekuatannya bergantung pada senjata yang kamu punya: dengan pisau dan busur saja hanya sekitar 8 sampai 15 DPS.
- **Counter:** bencana saat berubah, sniper musuh jarak jauh. Gunakan skill saat tidak ada bencana.

#### BRUTUS (raksasa, darah 350%)
- **Kekuatan:** tank terbaik, prioritas 45, memukul dekat 1 DPS. Membuat agen rapuh dan kamu tidak diserang.
- **Combo:** BRUTUS + AXEL + HA-YHA, BRUTUS + BRAVO + MEDIKA, BRUTUS + TWIN.
- **Kelemahan:** gerak 2,08 m/s (lambat), damage sangat kecil.
- **Counter:** penembak jauh dan terbang, hantu menembus dia, bola api Banaspati. Tutup dengan LUMIO, HA-YHA, atau MEDIKA.

#### SENTRA (robot anti bencana, darah 120%)
- **Kekuatan:** damage semua bencana ke tim tinggal 30% (peluang 25% tinggal 20%), perahu banjir, pagar tornado, shield petir, parasut, mantol api. Kebal efek bencana.
- **Combo:** SENTRA + MBAHAKA + BRAVO. SENTRA + HA-YHA (aman di bencana).
- **Kelemahan:** tidak ikut bertarung, tidak membantu melawan musuh biasa, tidak berpengaruh pada badai salju abadi.
- **Counter:** gelombang tanpa bencana; bos berat seperti Minotaur. Tutup dengan tameng dan damage tinggi.

#### GAJARA (gajah, hewan, darah 150%)
- **Kekuatan:** damage dari musuh hewan ke tim hanya 25%. Pukulan 7,5 ke hewan dan 2,4 ke lainnya tiap 3 detik. Skill Getaran Tanah (90 s): 10 damage ke musuh darat dan 5 ke musuh udara dalam 16 m, lalu 8 detik memukul 2x lebih cepat. Saat tornado, semua rekan merapat ke kamu dan kamu tidak bisa diterbangkan. Tank (prioritas 45).
- **Combo:** GAJARA + BRAVO + AXEL untuk gelombang siang yang penuh hewan. GAJARA + HA-YHA + BRUTUS (aman, HA-YHA menembak dari jauh). Memakai slot hewan, jadi tidak bisa bersama AURIX, WEBRA, MUSTANG, SPIKO, MYKRO, atau BUNGLO.
- **Kelemahan:** lambat, damage biasa kecil, tidak memukul musuh terbang tinggi, memakai slot hewan.
- **Counter:** musuh jarak jauh dan terbang tinggi, hantu, malam hari. Tutup dengan LUMIO, MBAHAKA, atau HA-YHA.

#### TWIN (kembaran, darah 100%)
- **Kekuatan:** mengerjakan misi sendiri, antar barang, busur dan belati. Tiap misi selesai: koin misi +50% dan peluang 40% senjata mahal.
- **Combo:** VITO + TWIN + AXEL (ekonomi), TWIN + BRUTUS (aman di dekat tameng).
- **Kelemahan:** DPS rendah (busur 1,8, belati 6,4), harus dalam 26 m untuk misi.
- **Counter:** semua musuh yang mengejar; Tuyul, serigala. Tutup dengan tameng dan jangan menjauh dari area misi.

#### HA-YHA (sniper, darah 80%)
- **Kekuatan:** 50 Cow damage 18 per tembakan dari jarak sampai 100 m, bersembunyi di semak, sangat baik melawan bos dan musuh jauh.
- **Combo:** BRUTUS + AXEL + HA-YHA, AXEL + HA-YHA + WEBRA, KAGE + HA-YHA.
- **Kelemahan:** reload 10 detik, lemah jarak dekat, jika tidak ada semak damage turun.
- **Counter:** musuh cepat dan terkam (Minotaur, Singa, Harimau), serta musuh terbang. Tutup dengan tameng dan WEBRA.

#### SENA (sniper presisi, darah 90%)
- **Kekuatan:** tembakan 13 tiap 2 detik sampai 90 m tanpa reload dan tanpa semak. Mengincar bos dan musuh terkuat.
- **Combo:** BRUTUS + AXEL + SENA, SENA + MEDIKA, SENA + KAGE.
- **Kelemahan:** tidak menembak musuh di bawah 12 m dan harus sibuk mundur; damage per detik rendah (6,5).
- **Counter:** gelombang gerombolan dan musuh cepat. Tutup dengan RUMI atau BRAVO.

#### RUMI (penembak energi, darah 100%)
- **Kekuatan:** tiga proyektil dengan percikan radius 2 m, menyerang musuh darat dan terbang, cocok untuk gerombolan.
- **Combo:** RUMI + BRUTUS + SENA, RUMI + AXEL, RUMI + LUMIO untuk hantu.
- **Kelemahan:** damage tunggal kecil (maks 9 per rentetan), akurasi 75%.
- **Counter:** bos berdarah besar dan musuh yang melompat dekat. Tutup dengan SENA atau BRAVO.

#### JAGRA (ranger tempur, darah 110%)
- **Kekuatan:** serangan terus menerus tiap 0,9 detik pada jarak menengah, menjaga jarak aman, memilih musuh terdekat denganmu.
- **Combo:** JAGRA + BRUTUS + MEDIKA, JAGRA + SENA, JAGRA + AXEL.
- **Kelemahan:** damage 4,5 kecil, jangkauan hanya 38 m, mundur terus jika musuh cepat mendekat.
- **Counter:** musuh jarak jauh (Mecha Robot, UFO) dan terbang tinggi. Tutup dengan SENA atau HA-YHA.

#### VITO (berjas hitam, darah 100%)
- **Kekuatan:** koin dari musuh dan misi serta harga jual +50% selama hidup, dan bisa jual beli di mana saja tanpa ke toko. Mempercepat membeli Vest, Helm, dan senjata.
- **Combo:** VITO + TWIN + AXEL. VITO + MUSTANG (peluang tembak lebih banyak, slot besar).
- **Senjata:** Colt M1911 (damage 4, tembak tiap 4 s) dan belati saat musuh terlalu dekat (damage 8, cooldown 60 s).
- **Kelemahan:** pistol hanya sekitar 0,9 DPS, tidak melindungi.
- **Counter:** musuh yang menyerang dari mana saja; Tuyul mencuri koin dan menghapus keuntungan. Jaga dengan tameng dan bunuh Tuyul lebih awal.

#### MBAHAKA (orang tua batik, darah 100%)
- **Kekuatan:** air suci ke hantu (damage 2, Banaspati x3, Great Banaspati x3), 25% bencana dibatalkan, damage bencana −35%.
- **Combo:** LUMIO + MBAHAKA + AXEL (malam melawan hantu), SENTRA + MBAHAKA + BRAVO.
- **Kelemahan:** tidak melawan musuh selain hantu.
- **Counter:** gelombang siang dan musuh non-hantu (zombie, harimau). Tutup dengan BRAVO dan AXEL.

#### LUMIO (robot lampu, darah 50%)
- **Kekuatan:** lampu malam, hantu dalam 18 m kehilangan 4% darah tersisa per detik, laser 1 DPS siang dan 2 DPS malam ke musuh terbang.
- **Combo:** LUMIO + MBAHAKA + AXEL. LUMIO + BRAVO (BRAVO lemah vs terbang, LUMIO menutup).
- **Kelemahan:** siang hari lampu mati, tidak menyerang darat, hanya terluka serangan udara.
- **Counter:** siang hari dan musuh darat. Tutup dengan BRAVO atau AXEL.

#### KAGE (pedang, darah 80%)
- **Kekuatan:** gerak 7,4 m/s (tercepat), pedang 6,9 DPS, tim menghilang 5 detik (cooldown 120 s) yang membuat musuh kehilangan sasaran, dan seluruh tim +20% gerak selama itu.
- **Combo:** AXEL + BRAVO + KAGE. KAGE + HA-YHA: tim menghilang saat HA-YHA menembak.
- **Kelemahan:** tidak menyerang penembak jauh dan musuh terbang, rapuh.
- **Counter:** semua musuh jarak jauh dan terbang, serta bos mesin (Mecha Drone, UFO). Tutup dengan HA-YHA, LUMIO, atau AURIX.

#### MEDIKA (perawat, darah 60%)
- **Kekuatan:** menyembuhkan 0,5% per detik terus; saat kamu diam, rekan 3% dan kamu 1,5% per detik.
- **Combo:** BRUTUS + BRAVO + MEDIKA, AXEL + BRAVO + MEDIKA.
- **Kelemahan:** rapuh, hanya jarak dekat (pisau 4 DPS), efek besar hanya saat kamu diam.
- **Counter:** serangan area dan jarak jauh (Drone, UFO, bola api), bantingan Gendruwo. Lindungi dengan BRUTUS dan jangan biarkan menjadi sasaran.

#### MYKRO (kelinci berjamur)
- **Kekuatan:** merasuki musuh atau hewan liar terkuat (buaya, rusa, kelinci; bukan bos, bukan terbang, bukan hantu), 11 detik darah 500% dan damage 250% dari musuh asal (jadi sasaran utama musuh), lalu menjadi sekutu permanen berdarah dan berdamage 100% musuh asal (lemah, sasaran paling akhir). Kelinci sangat rapuh tapi tidak diincar musuh. Cooldown 100 detik.
- **Combo:** MYKRO + AXEL + BRAVO (musuh sekutu memperkuat tim). MYKRO + BRUTUS.
- **Kelemahan:** kelinci tidak bisa menyerang, skill gagal jika tidak ada musuh dalam 30 m.
- **Counter:** gelombang bos dan musuh terbang. Pakai skill saat ada Beruang, Mecha Robot, atau Singa. Raksasa dan Gendruwo hanya muncul sebagai bos, jadi tidak bisa dirasuki. Jika cooldown selesai dan tidak ada musuh yang lebih kuat dari yang sedang dirasuki, dia masuk mode boost lagi.

#### SPIKO (landak, darah 120%)
- **Kekuatan:** duri 20 m yang mengenai semua jenis musuh, Duri Badai 30 (dekat) sampai 12 (tepi) per musuh di radius 20 m (6 s, cooldown 120 s). Bagus melawan kerumunan musuh kecil.
- **Combo:** SPIKO + AXEL + BRAVO (Duri Badai menambah damage saat musuh bergerombol).
- **Kelemahan:** damage biasa 0,8 per detik, skill sekali per 2 menit.
- **Counter:** musuh berdarah besar (Beruang 28, bos), musuh yang tidak perlu didekati. Tutup dengan damage besar dari BRAVO atau HA-YHA.

#### BRAVO (tentara, darah 150%)
- **Kekuatan:** shotgun sampai 9,4 DPS di jarak 11 m, pentungan 5,5 DPS, darah besar, diincar kedua setelah BRUTUS dan GAJARA. Peluru tidak habis.
- **Combo:** AXEL + BRAVO + KAGE (damage tim tertinggi), AXEL + BRAVO + MUSTANG, BRUTUS + BRAVO + MEDIKA (paling tahan lama), AXEL + BRAVO + AURIX (cocok untuk bos).
- **Kelemahan:** lemah di jarak jauh (efektif penuh sampai 11 m, turun sampai 20% di 23 m), reload 2,4 s, tidak bisa melawan musuh terbang tinggi.
- **Counter:** Drone, Elang, UFO, Mecha Drone (terbang), penembak jauh (Mecha Robot, Laser Robot, Alien). Tutup dengan HA-YHA atau LUMIO dan pilih lokasi dengan banyak penghalang.

#### MUSTANG (kuda, tidak bisa mati)
- **Kekuatan:** +20% gerak dan jeda serang −10% untuk semua rekan, slot senjata 10, peluru x4, tidak diserang. Saat kamu kalah, MUSTANG kabur ke tempat paling aman dan kamu muncul di dekatnya jika memilih LANJUTKAN.
- **Combo:** AXEL + BRAVO + MUSTANG, MUSTANG + HA-YHA + KAGE.
- **Kelemahan:** tidak bertarung dan memakai satu slot hewan.
- **Counter:** tidak ada yang melawannya langsung. Kelemahan: kalau tidak banyak rekan petarung, bonusnya kecil.

#### AUTO (robot humanoid, darah 150%)
- **Kekuatan:** armor otomatis 15 detik saat nyawamu di bawah 20%: serangan musuh melukai Auto (Rompi tetap berlaku), kamu pulih 1 HP per detik dan damage +50%.
- **Combo:** PEBBLE (dua pertahanan berurutan), MEDIKA, medkit.
- **Kelemahan:** kecepatan 75% dan tidak bisa lari selama armor, serangan sendiri hanya 1,7 per detik, cooldown 100 detik.
- **Counter:** bos berdamage besar dan serangan beruntun yang menghabiskan tameng.

#### PEBBLE (awan abu-abu di atas kepala, tidak bisa mati)
- **Kekuatan:** 15 detik tim kebal di dalam awan. Pantulan serangan 100% di detik 1, turun sampai 0% di detik 10, lalu hanya melindungi. Jendela aman untuk memakai Medkit.
- **Combo:** Medkit, AUTO, MEDIKA (setelah awan hilang).
- **Kelemahan:** tim tidak bisa menyerang atau bergerak di dalam, bencana tetap 66,6%, pantulan makin kecil seiring waktu.
- **Counter:** bencana (petir, topan, banjir) dan kerumunan yang menunggu di luar.

#### AXEL (pegulat, darah 125%)
- **Kekuatan:** damage seluruh tim +15% (ke hantu −15%), damage diterima tim −10%, kapak 6 DPS.
- **Combo:** dengan hampir semua agen. Terbaik dengan BRAVO + KAGE, BRAVO + MUSTANG, dan HA-YHA + WEBRA.
- **Kelemahan:** serangan lambat, tidak bisa menyerang musuh terbang. Bila gugur, bonus hilang 30 detik.
- **Counter:** bos berserk dan terkam besar (Minotaur, Gendruwo) menghabiskan darahnya. Lindungi dengan BRUTUS sebagai tameng atau jaring WEBRA.

#### WEBRA (laba-laba, darah 70%)
- **Kekuatan:** jaring otomatis 3 detik per 4 detik, jaring massal 8 detik (bos 3 detik) radius 20 m, cooldown 120 s. Pengendali kerumunan terbaik.
- **Combo:** AXEL + HA-YHA + WEBRA, WEBRA + BRAVO + KAGE (musuh diam, tim menghabisi).
- **Kelemahan:** tidak berdamage, tidak menjerat musuh terbang dan hantu.
- **Counter:** gelombang terbang dan hantu (Drone, Elang, Kelelawar, Banaspati). Tutup dengan LUMIO atau MBAHAKA.

#### BOUNCE (bola hitam putih, darah 50%)
- **Kekuatan:** damage naik sampai 10,8 per detik (14,5 dengan kritis) setelah 20 kill, menghindar 35%, gerak cepat.
- **Combo:** AXEL (+15% damage tim, hantu −15%), BRAVO yang menjaga garis depan.
- **Kelemahan:** jarak serang hanya menengah, rapuh, tidak menghindari area dan bencana, tumpukan turun 10 saat gugur.
- **Counter:** penembak jauh dan musuh terbang, bos dengan serangan area.

### Ringkasan cepat

| Peran | Pilihan terbaik |
|---|---|
| Tank utama | BRUTUS, GAJARA, BRAVO |
| Penambah damage tim | AXEL, MUSTANG |
| Damage tertinggi | KAGE, BRAVO, HA-YHA |
| Anti bos | AURIX, WEBRA, HA-YHA |
| Anti hantu | MBAHAKA, LUMIO |
| Anti terbang | LUMIO, AURIX |
| Anti bencana | SENTRA, MBAHAKA |
| Ekonomi | VITO, TWIN |
| Penyembuh | MEDIKA |

## Daftar Senjata Sniper Arena

Semua angka diambil langsung dari kode game (versi terbaru).

### Cara membaca

- **Damage:** nilai dasar per peluru (sudah termasuk pengali senjata api x1,5). Tembakan kepala dikalikan **pengali kepala**. Damage akhir ke musuh bergantung pada darah musuh dan tingkat kesulitan.
- **Damage per detik (DPS):** damage x peluru per tembak, dibagi jeda tembak pada mode tercepat, tanpa memperhitungkan reload dan meleset.
- **Jarak efektif:** damage penuh sampai jarak ini. Setelah itu damage turun sampai **jarak maksimal**, paling rendah tinggal 35% dari damage dasar.
- **Jeda tembak:** selang antar tembakan. Pada mode Semi dipakai jeda semi bila ada. Pada mode Burst, jeda antar rentetan dihitung terpisah.
- **Reload:** waktu isi ulang magasin. Helm level 1 sampai 3 mengurangi reload dan jeda skill rekan (x0,9 / x0,75 / x0,5).
- **Penyebaran:** besar sebaran tembakan (makin kecil makin akurat). Glasses menguranginya, dan bidikan zoom jauh lebih rapat.
- **Hentakan:** besar sentakan senjata; makin tinggi, tembakan beruntun makin melebar.
- **Harga jual** di toko adalah 50% harga beli (naik 50% bila MAFIA hidup).
- **Senjata awal:** Pisau dan Busur. Maksimal 5 senjata dibawa (10 bila RANGGO ikut).

### Sniper Rifle

Peluru: **Peluru Sniper** (paket 10 peluru seharga 16 koin, isi maksimal 40).

| Senjata | Kaliber | Damage | Peluru per tembak | Pengali kepala | Jeda tembak | DPS | Mode | Magasin | Reload | Jarak efektif | Jarak maks | Penyebaran | Hentakan | Harga |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AWP | .338 Lapua Magnum | 13,5 | 1 | x2,4 | 1,5 s | 9 | Pump/bolt | 5 | 2,8 s | 136 m | 208 m | 0,008 | 0,1 | 190 |
| Kar98k | 7.92x57mm Mauser | 9 | 1 | x2,4 | 1,75 s | 5,1 | Pump/bolt | 5 | 3 s | 96 m | 152 m | 0,011 | 0,085 | 70 |
| M24 | 7.62x51mm NATO | 9,75 | 1 | x2,4 | 1,3 s | 7,5 | Pump/bolt | 5 | 2,6 s | 120 m | 176 m | 0,007 | 0,075 | 120 |
| 50 Cow | .50 BMG | 18 | 1 | x2,4 | 0,85 s | 21,2 | Semi | 10 | 3 s | 160 m | 240 m | 0,014 | 0,15 | 280 |

### Pistol

Peluru: **Peluru Pistol** (paket 34 peluru seharga 6 koin, isi maksimal 250).

| Senjata | Kaliber | Damage | Peluru per tembak | Pengali kepala | Jeda tembak | DPS | Mode | Magasin | Reload | Jarak efektif | Jarak maks | Penyebaran | Hentakan | Harga |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Glock 17 | 9x19mm | 1,95 | 1 | x2 | 0,16 s | 12,2 | Semi | 17 | 1,4 s | 22 m | 48 m | 0,014 | 0,03 | 20 |
| Desert Eagle | .50 AE | 6,3 | 1 | x2 | 0,5 s | 12,6 | Semi | 7 | 1,9 s | 32 m | 68 m | 0,01 | 0,1 | 60 |
| USP Tactical | .45 ACP | 3 | 1 | x2 | 0,2 s | 15 | Semi | 12 | 1,5 s | 30 m | 60 m | 0,006 | 0,05 | 30 |

### Shotgun

Peluru: **Peluru Shotgun** (paket 16 peluru seharga 10 koin, isi maksimal 60).

| Senjata | Kaliber | Damage | Peluru per tembak | Pengali kepala | Jeda tembak | DPS | Mode | Magasin | Reload | Jarak efektif | Jarak maks | Penyebaran | Hentakan | Harga |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| SPAS-12 | 12 gauge | 1,5 | 8 | x1,5 | 0,95 s (semi 0,45 s) | 26,7 | Pump/bolt, Semi | 8 | 2,6 s | 11 m | 32 m | 0,15 | 0,1 | 80 |
| Remington 870 | 12 gauge | 1,65 | 9 | x1,5 | 1 s | 14,8 | Pump/bolt | 6 | 2,4 s | 10 m | 30 m | 0,14 | 0,1 | 50 |
| AA-12 | 12 gauge | 0,975 | 8 | x1,5 | 0,2 s | 39 | Otomatis | 20 | 3 s | 10 m | 27 m | 0,17 | 0,07 | 150 |

### Assault Rifle

Peluru: **Peluru Rifle** (paket 60 peluru seharga 12 koin, isi maksimal 240).

| Senjata | Kaliber | Damage | Peluru per tembak | Pengali kepala | Jeda tembak | DPS | Mode | Magasin | Reload | Jarak efektif | Jarak maks | Penyebaran | Hentakan | Harga |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AK-47 | 7.62x39mm | 4,5 | 1 | x2 | 0,1 s (semi 0,17 s) | 45 | Otomatis, Semi | 30 | 2,5 s | 52 m | 96 m | 0,024 | 0,03 | 80 |
| M4A1 | 5.56x45mm NATO | 3 | 1 | x2 | 0,08 s (semi 0,12 s) | 37,5 | Otomatis, Semi | 30 | 2 s | 72 m | 120 m | 0,013 | 0,02 | 120 |
| FAMAS | 5.56x45mm NATO | 3 | 1 | x2 | 0,07 s (semi 0,13 s) (burst 3 peluru tiap 0,055 s, jeda rentetan 0,28 s) | 23,1 | Burst, Semi | 25 | 2,2 s | 60 m | 104 m | 0,015 | 0,02 | 100 |

### Machine Gun

Peluru: **Peluru MG** (paket 100 peluru seharga 22 koin, isi maksimal 400).

| Senjata | Kaliber | Damage | Peluru per tembak | Pengali kepala | Jeda tembak | DPS | Mode | Magasin | Reload | Jarak efektif | Jarak maks | Penyebaran | Hentakan | Harga |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| MP5 SMG | 9x19mm | 1,65 | 1 | x2 | 0,075 s (semi 0,1 s) (burst 3 peluru tiap 0,06 s, jeda rentetan 0,22 s) | 22 | Otomatis, Semi, Burst | 30 | 1,9 s | 32 m | 72 m | 0,028 | 0,015 | 60 |
| LMG M249 | 5.56x45mm NATO | 2,85 | 1 | x2 | 0,075 s | 38 | Otomatis | 100 | 3 s | 80 m | 128 m | 0,035 | 0,025 | 150 |
| HMG M2 Browning | .50 BMG | 6,75 | 1 | x2 | 0,11 s | 61,4 | Otomatis | 100 | 3 s | 104 m | 160 m | 0,045 | 0,045 | 260 |

### Senjata jarak dekat

Tanpa peluru. Menyerang musuh di depan dalam sudut sempit (sekitar 66 derajat) dan satu lantai. Damage ikut bonus tim (RUSHO +15%) dan armor ROBOTO (x1,5).

| Senjata | Damage | Jeda | Jangkauan | DPS | Harga |
|---|---|---|---|---|---|
| Pisau | 2,4 | 0,45 s | 2,6 m | 5,3 | bawaan |
| Pedang | 4,5 | 0,7 s | 3,2 m | 6,4 | 30 |
| Pentungan Bisbol | 3,6 | 0,65 s | 3 m | 5,5 | 18 |
| Kapak Besar | 9 | 1,3 s | 3 m | 6,9 | 45 |
| Tongkat Panjang | 2,2 | 0,55 s | 4,4 m | 4 | 15 |

### Busur

Panah tidak terbatas, tidak perlu beli peluru. Senjata bawaan.

| Senjata | Damage | Pengali kepala | Waktu pasang panah | DPS | Jarak efektif | Jarak maks | Penyebaran |
|---|---|---|---|---|---|---|---|
| Busur | 2,6 | x2,2 | 1,5 s | 1,7 | 36 m | 68 m | 0,008 |

### Granat dan perlengkapan

| Barang | Efek | Harga | Harga jual |
|---|---|---|---|
| Granat ledak | Dilempar sekitar 15 m, meledak setelah 1,6 s, radius 7,5 m. Ke pemain dan rekan sampai 33 (turun menurut jarak), ke musuh sampai 13,3 (turun menurut jarak). Membakar tanah dan meledakkan tong. Jeda lempar 0,8 s | 20 | 10 |
| Granat asap | Meledak setelah 1,3 s, asap radius 8 m selama 14 s. Musuh di dalam asap bingung | 12 | 6 |
| Medkit | Memulihkan darah, maksimal bawa 9 | 25 | 12 |

### Peluru (beli di toko)

| Jenis | Isi paket | Harga paket | Kapasitas maks |
|---|---|---|---|
| Peluru Pistol | 34 | 6 | 250 |
| Peluru Shotgun | 16 | 10 | 60 |
| Peluru Rifle | 60 | 12 | 240 |
| Peluru Sniper | 10 | 16 | 40 |
| Peluru MG | 100 | 22 | 400 |

Tiap gelombang baru mengisi penuh magasin dan menambah 35% isi paket ke cadangan peluru.

### Senjata khusus rekan AI

| Pemilik | Senjata | Damage | Kecepatan serang | Jarak / catatan |
|---|---|---|---|---|
| MAFIA | Colt M1911 (pistol khusus) | 4 (kepala x2) | tiap 4 s | optimal 7 sampai 16 m, jangkauan 34 m, akurasi dasar 78% |
| MAFIA | Belati | 8 | cooldown 60 s | hanya saat musuh terlalu dekat (di bawah sekitar 3 m) |
| NINJA | Shuriken lempar | 6 | cooldown 30 s | 18 m, hanya musuh yang menembak |
| NUUN | Suntikan lempar | 3,2 | cooldown 25 s | 16 m |
| RUSHO | Kapak lempar | 6 | cooldown 40 s | 14 m |
| BUTO | Batu lempar | 4 | cooldown 15 s | 18 m |
| BUNGLO | Senjata milikmu (cadangan peluru berkurang 1 per tembak) | damage senjata x1,2 | kecepatan senjata x1,2 | berubah 12 s, cooldown 120 s |

Daftar lengkap serangan tiap rekan ada di `Daftar_Agen_AI.md`.
