# Kampungku — draf reka bentuk

Permainan simulasi kampung untuk telefon. Pemain ialah **Tok Ketua** yang berkuasa penuh menyusun kampung: di mana rumah dibina, rupa dan warnanya, apa yang ditanam, haiwan yang dibela, dan bagaimana setiap perayaan Malaysia disambut bersama penduduk (NPC).

Prototaip: `index.html` (satu fail, tiada build). Buka dalam pelayar telefon.

## Gelung permainan

1. **Bina** rumah dan kemudahan → penduduk baharu pindah masuk.
2. **Tanam dan bela** → tuai hasil dan jual untuk dapatkan duit.
3. **Penuhi permintaan** NPC → ganjaran duit dan kegembiraan.
4. **Sambut perayaan** ikut kalendar → bonus jika kemudahan berkaitan ada.
5. Kegembiraan tinggi → lebih ramai penduduk → lebih banyak cukai harian.

Satu hari dalam permainan ialah 45 saat pada kelajuan 1× (boleh 2×, 4× atau jeda).

## Apa yang ada dalam draf ini

| Sistem | Isi |
|---|---|
| Rumah | Rumah Kampung, Rumah Teres, Banglo, Rumah Panjang · 8 warna dinding × 6 warna bumbung · naik taraf · roboh |
| Ubah | Butang **Ubah**: mod Alih (ketuk binaan, ketuk tempat baharu; ketuk binaan lain untuk tukar tempat, percuma, penghuni ikut pindah) dan mod Roboh (pulangan 40%) |
| Utiliti | Pencawang Elektrik dan Tangki Air, setiap satu menampung 8 bangunan; bangunan tanpa bekalan gelap waktu malam dan menurunkan kegembiraan |
| Kemudahan | Kedai Runcit, Warung Kopi, Balai Raya, Masjid, Tokong, Kuil, Gereja, Sekolah, Klinik |
| Tanaman | Padi, Jagung, Cili, Pisang, Durian (tempoh tumbesaran dan harga jual berbeza, tanam semula automatik) |
| Ternakan | Ayam, Itik, Kambing, Lembu, Kolam Ikan (ketuk untuk jual hasil dan beri makan; lapar jika diabaikan) |
| Hiasan | Jalan (bersambung automatik), Pokok Kelapa, Pokok Rendang, Bunga Kertas, Lampu Jalan, Wakaf, Tiang Bendera |
| NPC | 30 watak berbilang kaum dengan pekerjaan, boleh diajak berbual. **Hanya bergerak di atas jalan** (pencarian laluan BFS) dari pintu rumah ke kemudahan dan balik waktu malam. Rumah tanpa jalan di sebelahnya: penghuni terperangkap, kegembiraan turun dan mereka meminta jalan |
| Nama NPC | Nama kecil di atas kepala penduduk (label biru dengan nama negara untuk pelancong). Label hanya muncul bila zum masuk dan disembunyikan bila bertindih supaya tidak serabut. Boleh dimatikan di papan Penduduk → Nama di atas kepala |
| Kenderaan | Basikal, Motosikal, Kereta, Traktor, Bot. NPC meminta kenderaan ikut pekerjaan; pemain perlu bina kemudahan yang diperlukan. Kenderaan diparkir di tepi rumah, bot tertambat di jeti |
| Permintaan | NPC minta kedai, jalan, lampu, tanaman dan lain-lain; menjelang perayaan mereka minta rumah ibadat atau balai |
| Siang dan malam | Langit senja, tingkap dan lampu menyala waktu malam |
| Kalendar | Paparan bulan, senarai perayaan akan datang, butang langkau masa |

## Kenderaan dan kemudahan

| Kenderaan | Siapa mahu | Perlu dibina | Laju |
|---|---|---|---|
| Basikal | Pelajar | Bengkel | 1.6× berjalan |
| Motosikal | Pelbagai | Stesen Minyak | 2.4× |
| Kereta | Guru, doktor, kerani, tauke | Stesen Minyak + Bengkel | 2.7× |
| Traktor | Petani dan penternak (jika ada ≥3 petak tanaman) | Stesen Minyak + Bengkel | 1.3× |
| Bot | Nelayan | Jeti (di tepi sungai) + Stesen Minyak | belayar di sungai |

Bila permintaan ditunaikan, NPC membeli kenderaan dan pemain dapat RM 250. Jika kemudahan sudah ada, NPC kadang-kadang membeli sendiri. Bengkel (RM 15 + RM 4 setiap kenderaan), Stesen Minyak (RM 20 + RM 7 setiap kenderaan bermotor) dan Jeti (RM 5 + RM 5 setiap bot) menjana pendapatan harian.

## Pendapatan harian

| Sumber | Kiraan (kadar sederhana) |
|---|---|
| Cukai penduduk | RM 4 seorang × faktor kegembiraan |
| Sewa rumah | Kampung RM 30, Teres RM 50, Banglo RM 90, Rumah Panjang RM 120 sehari, ikut kadar penghunian |
| Bil elektrik | RM 4 seorang (kedai/warung RM 10) bagi bangunan yang ada bekalan |
| Bil air | RM 3 seorang (kedai/warung RM 5) bagi bangunan yang ada bekalan |
| Kedai dan warung | RM 40 + RM 2 seorang penduduk / RM 25 + RM 1.50 seorang |

Kadar sewa dan tarif bil boleh ditetapkan **Rendah** (×0.7, kegembiraan +5), **Sederhana** atau **Tinggi** (×1.5, kegembiraan −8) dalam menu Penduduk. Setiap pagi jumlah kutipan setiap bangunan terapung di atasnya.

## Penerbangan penduduk

- **Lapangan Terbang Kecil** (Kemudahan, RM 2,500, untung RM 10 sehari) boleh dibina di mana-mana tanah milik kampung, termasuk pulau.
- Bila ada sekurang-kurangnya dua lapangan terbang (kecil atau besar) yang berada pada rangkaian jalan berbeza, penduduk kadang-kadang berjalan ke lapangan terbang, terbang ke tanah lain, kemudian berjalan di sana.
- Penduduk yang rumahnya di tanah lain akan terbang atau naik feri pulang pada waktu petang jika tiada jalan atau jambatan ke rumah.
- Penduduk akan meminta Lapangan Terbang Kecil jika ada rumah yang terputus daripada kampung utama tanpa lapangan terbang atau jeti di kedua-dua belah.

## Simpanan kemajuan

- Kemajuan disimpan ke peranti setiap 3 saat, dan ke akaun Claude pemain (`data/users/<id>/save`) setiap 15 saat serta bila game ditutup atau disembunyikan.
- Simpanan awan yang melebihi had dokumen (256 KB) dipecah kepada beberapa dokumen `save_0`, `save_1`, ...; dokumen `save` (ditulis terakhir) menyimpan `ts` dan bilangan bahagian. Bahagian yang `ts`-nya tidak sepadan diabaikan.
- Game tidak menulis ke awan sehingga bacaan pasti (bukan cache) berjaya. Bacaan yang gagal dicuba semula. Ini menghalang permainan baharu menimpa kemajuan di akaun.
- Simpanan awan tanpa `intro` (permainan belum bermula) tidak dimuatkan dan tidak pernah ditulis.
- Bila peranti tiada simpanan, atau simpanan awan lebih baharu, kemajuan dimuat dari akaun.
- Kegagalan menulis tidak lagi mematikan simpanan awan: game cuba semula setiap 5 saat dan memaparkan notis selepas 3 kegagalan.
- Papan Penduduk menunjukkan status simpanan dan butang **Simpan sekarang**.
- Hanya pemilik artifact (dan Editor yang dijemput) boleh menulis ke pangkalan data. Akaun lain yang membuka link awam mendapat tahap "view", yang tidak boleh menulis walaupun ke `data/users/<id>/` sendiri. Bila tulisan ditolak (`invalid_argument`), game berhenti mencuba, menyimpan dalam pelayar sahaja, dan menerangkan sebabnya.
- Game menunggu sehingga 20 saat untuk sambungan Claude sebelum menganggap ia tiada.
- Bila tidak tersambung, status menyatakan sebabnya: dibuka di luar Claude, tidak log masuk dalam paparan itu, atau paparan tidak membenarkan simpanan. Status juga menunjukkan 5 aksara terakhir kod akaun supaya pemain boleh pastikan semua peranti guna akaun yang sama.

## Kampung berjalan semasa game ditutup

- Game tidak boleh berjalan di pelayan, jadi bila dibuka semula game mengira masa yang berlalu sejak simpanan terakhir dan menjalankan hari-hari itu dengan pantas (1 hari = 45 saat masa sebenar, kelajuan 1×).
- Pendapatan, sewa, pelancong, penduduk pindah, perkahwinan, kelahiran dan kematian berlaku seperti biasa. Masalah harian dan acara mini tidak berlaku semasa ditutup.
- Kampung berhenti pada hari acara permainan seterusnya (contohnya 15 Januari, Hari Kuda) kerana acara mesti diselesaikan dahulu. Jika sudah ada acara tertunda, kampung tidak bergerak.
- Lembaran "Selamat kembali!" menunjukkan tempoh, hari berlalu, pendapatan bersih, penduduk pindah masuk/keluar, perkahwinan, kelahiran dan kematian.

## Hiasan rumah

- Dalam lembaran rumah, bahagian "Hiasan rumah": 10 hiasan untuk setiap rumah: Pasu Bunga (RM 60), Bunga Kertas (RM 100), Kucing Peliharaan (RM 150), Kolam Ikan (RM 220), Pagar Kayu (RM 120), Jalur Gemilang (RM 70), Lampu Lip-lap (RM 90), Tanglung Merah (RM 90), Hiasan Ketupat (RM 40), Piring Satelit (RM 130).
- Beli sekali; ketuk lagi untuk tanggal atau pasang semula tanpa bayar.
- Hiasan dilukis pada rumah di peta (Rumah Kampung, Teres, Banglo), sebahagian beranimasi (kucing, ikan, bendera, tanglung). Lampu lip-lap dan tanglung bercahaya pada waktu malam.
- Setiap hiasan yang dipasang: sewa rumah +5%. Jumlah hiasan di kampung menambah kegembiraan (+0.5 setiap satu, hingga +8).
- Hiasan kekal bila rumah dialih atau dinaik taraf; hilang bila rumah dirobohkan.

## Rumah dan keluarga

- Ketuk rumah: tajuk "Rumah <pemilik>", senarai penghuni dengan umur, kerja dan hubungan (Pemilik, Pasangan, Anak, Ibu bapa, Penyewa). Ketuk penghuni untuk terus ke NPC. Nama pemilik juga terapung di atas rumah.
- **Kelahiran:** setiap 2 hari dalam game, jika ada pasangan suami isteri yang layak (ibu 19-44 tahun, sekurang-kurangnya 14 hari sejak anak terakhir, rumah tidak melebihi kapasiti + 4). Jika tiada pasangan, kampung cuba mengadakan perkahwinan dahulu.
- **Kematian dijadual rawak setiap bulan**, bukan setiap hari. Pada awal bulan, game memilih 0 hingga 2 hari kematian secara rawak (tambah satu jika penduduk lebih 35 orang). Purata kira-kira 10 kematian setahun.
  - Punca: usia tua (70 tahun ke atas), dilanggar kenderaan (jika ada jalan atau kenderaan), wabak penyakit, serangan jantung, strok (45 tahun ke atas) dan lemas (jika ada sungai). Punca disebut dalam pengumuman.
  - Hospital (peluang 50%) atau Klinik (25%) boleh menyelamatkan pesakit jantung, strok atau wabak; berita "diselamatkan" diumumkan.
  - Kebanyakannya warga emas (pemberat mengikut umur). Bawah 16 tahun tidak meninggal. Tok Ketua tidak meninggal.
- Perkahwinan: penduduk bujang (20-55 tahun, agama sama, beza umur hingga 12 tahun) boleh berkahwin (peluang 15% sehari); pasangan tinggal serumah (bertukar dengan penyewa jika rumah penuh). Hanya suami isteri boleh mendapat anak.
- Kanak-kanak bawah 13 tahun tidak dikira dalam kapasiti rumah untuk penduduk baharu pindah masuk, jadi orang dewasa baharu terus datang menggantikan yang meninggal.
- Membesar (setiap 1 Januari): bayi (0-2) tinggal di rumah; kanak-kanak (3-6) dan pelajar (7-20) dilukis lebih kecil sehingga 12 tahun; umur 21 mula bekerja. Kanak-kanak tidak membuat permintaan atau membeli kenderaan.
- Pengumuman "Berita kampung" muncul di atas peta untuk perkahwinan, kelahiran, kematian dan anak mula bekerja (leret ke kiri atau kanan untuk tutup dan terus ke berita seterusnya, atau ketuk; leretan pendek kembali ke tempat asal; kad menunjukkan berapa berita lagi menunggu; menunggu jika lembaran sedang dibuka). Senarai berita terkini juga dalam papan Penduduk.

## Kucing peliharaan watak

- Papan watak → tab Kucing: beri nama, pilih warna (oren, hitam, putih, kelabu, belang), Pelihara RM 300. Seekor pada satu masa.
- Kucing mengikut watak di peta dan di dalam rumah watak. Ketuk kucing untuk buka tab Kucing.
- Masa dikira dalam hari sebenar (satu hari game hanya 45 saat), termasuk semasa game ditutup:
  - Beri minum (percuma): jika tidak diberi minum lebih 2 hari, kucing mati. Amaran selepas 1 hari.
  - Beri makan (RM 5): jika tidak diberi makan lebih seminggu, kucing mati. Amaran selepas 5 hari.
  - Main (percuma): jika tidak bermain lebih 2 hari, kucing sedih (mata layu, titis air mata, ekor jatuh) sehingga bermain semula.
  - Butang Main membuka 3 permainan (kampung berhenti sementara; selepas tamat, bar Gembira penuh semula; rekod terbaik disimpan):
    - Tangkap Tikus (30 saat): tikus mainan muncul dari 6 lubang; ketuk tikus supaya kucing menerkam. Tikus emas = 3. Tikus makin cepat muncul dan menyorok.
    - Main Benang (25 saat): seret bola benang; kucing hanya mengejar benang yang bergerak (duduk jika benang diam lebih 0.8 saat). Bila kucing dapat, ia menepis benang ke tempat lain. Kucing makin laju.
    - Tongkat Bulu (30 saat): bulu berayun kiri-kanan; tekan Terkam bila bulu dalam kotak kuning. Tiga tangkapan berturut-turut = mata berganda. Ayunan makin laju dan kotak makin kecil.
- Kematian diumumkan dalam Berita kampung; tab Kucing menunjukkan sebabnya dan pemain boleh memelihara kucing baharu.

## Kedudukan watak disimpan

- Setiap kali game disimpan (termasuk bila aplikasi ditutup atau ditukar), kedudukan watak dan sama ada ia sedang dikawal disimpan (S.me.pos, S.me.ctl). Jika sedang terbang atau belayar, yang disimpan ialah lapangan terbang atau jeti destinasi; jika di dalam rumah, pintu rumah itu.
- Bila game dibuka semula, watak muncul di tempat itu (atau petak kosong terdekat jika tempat itu sudah dibina), kamera terus menunjukkan watak, dan mod Kawal disambung jika pemain keluar semasa mengawal.

## Watak naik kapal terbang dan feri

- Semasa mengawal watak (Kawal), berjalan ke sebelah Lapangan Terbang atau Lapangan Terbang Kecil: butang biru "Naik kapal terbang" muncul.
- Ketuk untuk memilih destinasi: semua lapangan terbang lain, dengan nama tanah atau pulau dan jaraknya. Percuma.
- Kapal terbang berlepas dengan nama watak di atasnya, kamera mengikut, kemudian watak mendarat di sebelah lapangan terbang destinasi dan boleh terus dikawal. Anak panah disembunyikan semasa terbang.
- Jika tiada lapangan terbang lain, papan itu menerangkan untuk membinanya dahulu. Tekan Auto atau acara permainan bermula semasa terbang: watak terus mendarat.
- Feri: berjalan ke sebelah Jeti, butang "Naik feri" muncul. Pilih jeti lain yang boleh dituju melalui air (percuma). Untuk watak, jeti hanya perlu bersebelahan air (tidak perlu jalan); jeti yang tidak bersebelahan air atau tiada laluan air disenaraikan kelabu dengan sebabnya. Penduduk masih memerlukan jalan ke jeti. Watak menaiki bot mengikut laluan air; jika sungai kampung dan laut pulau tidak bersambung, bot keluar ikut tepi peta dan masuk semula di laut sebelah sana, kemudian watak turun di jeti destinasi.

## Permintaan penduduk: terus ke NPC

Ketuk baris permintaan dalam tab Permintaan: kamera bergerak dan mengikut penduduk yang meminta, dan lembaran penduduk itu dibuka (nama bertanda merah di peta). Jika penduduk berada di dalam rumah, dia keluar ke hadapan rumah sebentar.

## Umur, kematian dan tanah perkuburan

- Setiap penduduk ada umur dan agama (Islam, Buddha/Tao, Kristian, Hindu), ditunjuk dalam lembaran penduduk. Umur bertambah setiap 1 Januari.
- Kematian berlaku secara rawak beberapa kali sebulan dengan punca tertentu (lihat Rumah dan keluarga).
- Jenazah dikebumikan di tanah perkuburan agama masing-masing: Tanah Perkuburan Islam, Cina, Kristian dan Hindu (RM 600 setiap satu, muat 6 kubur). Rupa kubur berbeza ikut agama. Ketuk tanah perkuburan untuk melihat nama dan umur arwah.
- Jika tiada tanah perkuburan yang sesuai, jenazah dibawa ke luar kampung, dan penduduk seagama akan meminta tanah perkuburan.
- Kematian mengurangkan kegembiraan sedikit untuk beberapa hari. Rumah yang kosong akan diisi penduduk baharu.

## Cukai Tanah Tahunan (20 Disember)

- Kampung beku. Pegawai Cukai Claude datang memungut **RM 10,000 bagi setiap tanah yang dibeli** (kampung asal tidak dikenakan cukai).
- Cukai dibayar tanah demi tanah, bermula dengan tanah yang paling mahal. Tanah yang tidak mampu dibayar cukainya diambil (beli semula RM 100,000 setiap satu, binaan dipulangkan).
- Tiada tanah tambahan: tiada cukai.

## Notis masalah harian

Notis merah masalah harian boleh dileret ke kiri atau kanan untuk disembunyikan. Selepas itu notis bertukar menjadi butang kecil di penjuru kanan atas, contohnya "! Kebakaran · 0:29", yang terus menunjukkan masa berbaki. Ketuk butang itu untuk buka notis semula. Masalah baharu akan menunjukkan notis penuh semula.

### Teka Belalang (setiap 15 Disember, sekali setahun)

- Saudagar misteri menunjukkan belalang dalam satu tangan, menutup kedua-dua tangan, kemudian menukar tangan dengan pantas.
- Bilangan tukar tangan sebenar sentiasa ganjil (7, 9 atau 11), jadi belalang **sentiasa berakhir di tangan bertentangan** dengan tangan permulaan. Di celah-celahnya ada 3–6 gerakan pura-pura (tangan bergerak ke tengah lalu kembali), dan tangan yang lalu di atas dipilih secara rawak setiap gerakan. Bilangan gerakan tidak ditunjuk.
- Pemain tekan **Tangan kiri** atau **Tangan kanan**.
- Betul: RM 2,000 dan kegembiraan +3.
- Salah: saudagar mengambil satu tanah atau pulau milik pemain secara rawak, berserta binaan di atasnya. Penghuni rumah di tanah itu berpindah ke rumah kosong lain, atau keluar dari kampung jika tiada rumah kosong. Jika pemain belum memiliki tanah tambahan, tiada apa-apa diambil.
- Tanah yang diambil berlabel "DIAMBIL SAUDAGAR" dan hanya boleh dibeli semula dengan RM 100,000. Binaan asal dipulangkan bila dibeli semula.

### Hari Merdeka (31 Ogos)

- Permainan tembak bertemakan zaman darurat: pasukan keselamatan mengawal hutan di pinggir kampung daripada pengganas komunis.
- Pengganas (topi bintang merah) muncul dari balik semak, batu dan balak. Ketuk untuk menembak. Yang kena akan angkat bendera putih dan menyerah (gaya kartun, tiada darah).
- Bulatan di sekeliling pengganas menunjukkan bila dia akan menembak (nyawa -12). Orang kampung kadang-kadang lalu: menembak mereka mengurangkan nyawa 15.
- 6 butir peluru; butang **Isi peluru** mengambil kira-kira 1 saat.
- Matlamat: 20 pengganas menyerah dalam 60 saat. Menang: RM 1,957 dan kegembiraan +5, dengan bunga api.

### Kucing Frisbee (setiap 15 Jun, sekali setahun)

- Pertandingan kucing tangkap frisbee. Pelontar di kiri melontar 10 frisbee ke arah rawak di padang; lontaran makin laju dan bergoyang ditiup angin.
- Pemain gerakkan kucing dengan **Kiri**/**Kanan** dan **Lompat**. Tangkap di udara: 3 mata; tangkap di tanah: 1 mata.
- Lawan: Oyen, Tompok dan Belang dengan markah tetap (lebih tinggi setiap kali pemain menjadi johan, sehingga 3 tahap).
- Hadiah: RM 500 / RM 250 / RM 100 untuk tempat pertama hingga ketiga; kegembiraan +3 untuk johan.

### Tangkap Itik (setiap 15 Februari, sekali setahun)

- Kampung beku. Itik Pak Mat terlepas dari reban ke padang; ketuk itik untuk menangkapnya dengan tangguk. Itik yang terkejut lari; itik yang sampai ke sungai (kanan) terlepas.
- Itik emas: laju, bernilai 3. Angsa (putih, leher panjang): jangan ketuk, -3 saat.
- 22 itik dalam 45 saat. Sasaran 12 itik (+1 setiap kali menang, hingga 16).
- Hadiah: RM 30 setiap itik, tambah RM 500 dan kegembiraan +3 jika sasaran tercapai.
- Kad "Berita kampung" disembunyikan semasa acara dan muncul semula selepas itu.

### Masak-Masak (setiap 15 April)

- Kampung beku. Gerai kampung dibuka; penduduk datang sebagai pelanggan dan setiap seorang menunjukkan makanan yang dia mahu berserta bahannya.
- Ketuk bahan (13 bahan: nasi, sambal, telur, ikan bilis, mee, sayur, roti, kari, satay, kuah kacang, teh, susu, ais) untuk masukkan ke pinggan, kemudian ketuk pelanggan untuk menghidang. Butang Buang mengosongkan pinggan. Susunan bahan tidak penting, tetapi mesti tepat.
- Menu: Teh Tarik, Roti Canai, Nasi Lemak; dari 25 saat Mee Goreng, Satay, Teh Ais; dari 55 saat Roti Telur, Nasi Lemak Biasa; dari 85 saat Nasi Goreng Kampung.
- Mata bermula 30 (paling banyak 50). Hidangan betul +5 (+2 jika cepat). Salah beri −10. Pelanggan tunggu terlalu lama −10. Mata habis, gerai ditutup.
- Intensiti meningkat: kerusi pelanggan 2 → 3 (20 s) → 4 (60 s); pelanggan datang setiap 6 s hingga 2.2 s; kesabaran 24 s hingga 10 s.
- Paling lama 2 minit. Hadiah ikut masa bertahan: 1 minit RM 10,000, 1 minit 30 saat RM 15,000, 2 minit RM 30,000 (dan kegembiraan +3).

### Tembak Burung (setiap 15 Mei, sekali setahun)

- Kampung beku. Kawanan burung menyerang sawah padi; ketuk burung untuk menembaknya dengan senapang angin.
- Senapang 6 peluru; bila habis diisi semula secara automatik (0.9 saat), atau ketuk butang Isi.
- Intensiti meningkat sepanjang 50 saat: burung lebih banyak (3 hingga 10 serentak), lebih laju, lebih kecil, terbang beralun dan mengelak. Tembakan yang tersasar menakutkan burung berdekatan.
- Hadiah RM 100 setiap burung yang jatuh. Kegembiraan +1 jika 15 burung, +3 jika 30 burung.

### Badminton (setiap 15 Julai, sekali setahun)

- Kampung beku. Pemain menentang seorang penduduk dalam gelanggang badminton (pandangan sisi).
- Kawalan: Kiri, Kanan dan Pukul (atau anak panah dan ruang). Arah pukulan ikut butang yang ditekan semasa memukul: Kanan = pukulan dekat jaring, Kiri = pukulan tinggi ke belakang, tiada = pukulan lurus. Bulu tangkis yang tinggi dipukul sebagai smash.
- Pemain servis bila menang mata; servis automatik selepas 4 saat jika tidak ditekan.
- Mata: bulu tangkis jatuh di gelanggang lawan, atau lawan pukul ke jaring atau keluar gelanggang.
- Siapa sampai 21 mata dahulu menang. Hadiah RM 20,000 dan kegembiraan +3. Setiap kali menang, lawan tahun depan lebih hebat.

### Tinju (setiap 15 September, sekali setahun)

- Kampung beku. Pemain menentang seorang penduduk lelaki dewasa dalam gelanggang tinju (pandangan mata pemain).
- Butang: Elak, Tumbuk (laju, 3 mata kerosakan, 12 tenaga) dan Kuat (berat, 9 kerosakan, 32 tenaga). Tenaga tumbukan pulih sendiri.
- Sarung tangan lawan menyala merah sebelum dia menumbuk. Elak pada masa yang tepat: lawan pening seketika dan tumbukan pemain dua kali ganda (kaunter). Tumbukan Kuat ketika lawan bersedia menumbuk menghentikannya.
- Lawan menahan sebahagian tumbukan, dan bila dipukul bertubi-tubi dia menahan kemudian membalas dengan cepat, jadi menekan Tumbuk berulang-ulang tidak berkesan.
- 90 saat. Menang dengan KO atau tenaga lebih banyak bila masa tamat. Hadiah menang RM 20,000 dan kegembiraan +3; seri RM 7,000. Setiap kali menang, lawan tahun depan lebih hebat.

### Cuci Kenderaan (setiap 15 Oktober, sekali setahun)

- Kampung beku. Penduduk beratur di pusat cuci dengan basikal, motosikal, kereta; dari 25 saat van dan traktor; dari 55 saat bas dan lori.
- Pilih Sabun dan gosok kotoran dengan jari sehingga jadi buih, kemudian Bilas dan gosok buih. Kenderaan yang bersih sepenuhnya keluar sendiri. Siap menghantar lebih awal (mesti sekurang-kurangnya 90% bersih).
- Mata bermula 30 (paling banyak 50). Bersih +5 (+2 jika cepat). Lambat (kesabaran habis) atau dihantar tidak bersih −10. Pelanggan dalam giliran yang bosan menunggu juga −10. Mata habis, pusat cuci ditutup.
- Intensiti meningkat: kenderaan lebih besar dan lebih kotor, pelanggan datang lebih kerap dan kurang sabar.
- Paling lama 2 minit. Hadiah ikut masa bertahan: 1 minit RM 10,000, 1 minit 30 saat RM 15,000, 2 minit RM 30,000 (dan kegembiraan +3).

### Pertandingan Memancing (setiap 11 November, sekali setahun)

- Kampung beku. Satu butang: Lempar, kemudian Tarik bila pelampung tenggelam dan tanda ! muncul (dalam kira-kira 0.85 saat). Tarik terlalu awal: umpan dilempar semula.
- Selepas tertarik, tahan Gulung untuk menarik ikan; bar Tegang naik semasa menggulung dan turun bila dilepaskan. Tegang penuh: tali putus. Jarak ikan habis: ikan terlepas. Ikan besar lebih kuat dan kerap meronta.
- Kadang-kadang katak hinggap di pelampung ("Kuak!"); jika ditarik ketika itu, dapat katak.
- 60 saat. Ikan 5 kg ke atas (25% peluang, 5 hingga 12 kg): RM 10,000. Ikan bawah 5 kg: RM 100. Katak: tolak RM 5,000 (duit tidak jatuh bawah RM 0). Kegembiraan +3 jika dapat ikan besar.

### Malam Otak-Otak (setiap 15 Mac, sekali setahun)

- Kampung beku. Peta kampung sebenar dilukis dalam gelap; hanya kawasan sekitar pemain, lampu rumah dan lampu jalan kelihatan.
- Penduduk tidak keluar rumah pada malam 15 Mac (dan awal pagi hari itu).
- Pemain bermula di satu hujung kampung dan mesti lari ke pintu KELUAR (cahaya hijau) di hujung paling jauh. Anak panah di tepi skrin menunjuk arah pintu keluar bila ia di luar skrin.
- Kawalan: 4 butang arah (atau anak panah papan kekunci), atau seret jari di skrin.
- Halangan: tong, kayu tumbang, sampah dan kereta rosak, sebahagiannya tepat di laluan terpendek. Bangunan, air dan tanah yang belum dibeli juga menghalang; jambatan boleh dilalui.
- Zombi "otak-otak" (mata merah, merintih "Otaaak...") mengejar bila dekat, lebih perlahan daripada pemain. Zombi baru bangkit dari tanah dari semasa ke semasa.
- 3 nyawa, 90 saat. Digigit: nyawa -1 dan kebal seketika.
- Menang: RM 20,000 dan kegembiraan +4. Setiap kali menang, tahun depan lebih banyak zombi dan halangan.

## Hadiah acara permainan

Hadiah utama setiap acara ialah **RM 20,000**:
- Hari Kuda: johan RM 20,000, naib johan RM 10,000, ketiga RM 4,000.
- Sabung Ayam: menang RM 20,000, seri RM 7,000.
- Teka Belalang: teka betul RM 20,000.
- Hari Merdeka: misi berjaya RM 20,000.
- Kucing Frisbee: tempat pertama RM 20,000, kedua RM 10,000, ketiga RM 4,000.
- Tangkap Itik: capai sasaran RM 20,000 (tambah RM 30 setiap itik; jika gagal, RM 30 setiap itik sahaja).
- Tembak Burung: RM 100 setiap burung yang jatuh.
- Badminton: menang (21 mata dahulu) RM 20,000.
- Tinju: menang RM 20,000, seri RM 7,000.
- Memancing: ikan 5 kg ke atas RM 10,000, bawah 5 kg RM 100, katak tolak RM 5,000.
- Cuci Kenderaan: bertahan 1 minit RM 10,000, 1 minit 30 saat RM 15,000, 2 minit RM 30,000.
- Masak-Masak: bertahan 1 minit RM 10,000, 1 minit 30 saat RM 15,000, 2 minit RM 30,000.

## Tanah dan pulau

Peta kini 36 × 40 petak. Kampung asal (20 × 24) berada di tengah, dikelilingi tanah yang boleh dibeli (menu **Bina → Tanah**, atau ketuk papan "Dijual" di peta). Tanah yang belum dibeli kelihatan gelap, bersempadan garis putus-putus, dan tidak boleh dibina.

| Tanah | Harga |
|---|---|
| Tanah Pantai Barat | RM 100,000 |
| Tanah Utara | RM 100,000 |
| Tanah Selatan | RM 100,000 |
| Tanah Timur | RM 100,000 |
| Bukit Timur Laut | RM 100,000 |
| Dusun Tenggara | RM 100,000 |
| Pulau Pandan | RM 100,000 |
| Pulau Mutiara | RM 100,000 |

- Tanah yang baru dibeli datang dengan beberapa pokok percuma; pulau datang dengan pokok kelapa.
- **Jambatan** (Bina → Hiasan, RM 150) ialah jalan yang dibina di atas air. Penduduk dan kenderaan boleh menyeberang, dan bot masih boleh lalu di bawahnya. Jambatan tidak wajib.
- **Bina ikut kreativiti pemain.** Setiap tanah atau pulau boleh dibangunkan sebagai bandar sendiri tanpa jambatan: rumah, jalan, kedai, balai, hospital, jeti atau lapangan terbang. Penduduk di situ hidup, bekerja dan membayar sewa macam biasa.
- Tanah boleh dihubungkan dengan tiga cara: jalan atau jambatan, **Jeti** (feri) atau **Lapangan Terbang** (kapal terbang). Bina jeti atau lapangan terbang di kedua-dua tempat.
- **Feri:** penduduk berjalan ke jeti, naik feri, dan turun di jeti tanah lain. Kalau sungai dan laut tak bersambung, feri belayar keluar di tepi peta dan masuk semula di sebelah sana.
- **Bomba dan polis** dihantar dari balai yang paling dekat dan boleh sampai melalui jalan. Balai di pulau menjaga pulau; balai di kampung menjaga kampung. Setiap balai menghantar satu kenderaan.
- Simpanan lama dipindahkan secara automatik ke tengah peta baru.
- Anjing liar datang dari sempadan kawasan milik kampung; raksasa dan banjir hanya berlaku di kawasan milik kampung.

## Acara permainan (kampung berhenti)

Pada hari acara, seluruh kampung berhenti: masa, penduduk, kenderaan, pelancong, masalah harian dan watak pemain semuanya beku. Satu permainan kecil muncul dan mesti diselesaikan sebelum permainan kampung boleh diteruskan. Kalau game ditutup ketika acara, acara akan muncul semula bila dibuka. Acara ditanda dalam Kalendar (bahagian "Acara permainan"), dengan butang Langkau.

### Hari Kuda (setiap 15 Januari, sekali setahun)

- Lumba kuda 600 m menentang tiga kuda: Kilat (laju di awal, kemudian letih), Bayu (sekata) dan Mawar (memecut di hujung).
- Butang **Laju** dan **Perlahan** (atau anak panah papan kekunci) menukar kelajuan sasaran antara 6 dan 20 m/s. Tekan lama untuk ubah berterusan.
- **Tenaga:** pulih bila perlahan, kekal hampir sama sekitar 15 m/s, dan habis dengan cepat dalam zon merah (lebih 17 m/s). Bila tenaga habis, kuda letih dan dihadkan pada 8 m/s sehingga tenaga pulih ke 40.
- Strategi terbaik: kekal sekitar 15–16 m/s, kemudian pecut pada 40–100 m terakhir.
- Hadiah: johan RM 1,000 dan kegembiraan +5, naib johan RM 500 dan kegembiraan +2, ketiga RM 200.

### Sabung Ayam (setiap 28 Januari, sekali setahun)

- Perlawanan ayam jantan secara kartun: Si Merah (ayam pemain) menentang ayam lawan (Jalak Hitam, Bulu Besi, Taji Emas atau Raja Kampung). Tiada darah. Ayam yang semangatnya habis lari dari gelanggang.
- Kawalan: **Kiri**, **Kanan**, **Lompat**, **Patuk** (papan kekunci: anak panah, ruang).
- Patuk bila dekat (5 semangat, 9 kalau lawan pening atau penat). Lawan kadang-kadang menahan dengan sayap.
- Bila lawan tunduk dan muncul tanda **!**, ia akan menerjah. Lompat untuk mengelak; lawan yang terlepas akan penat. Mendarat di atas lawan memberi tendangan 14 semangat dan lawan pening.
- Masa 45 saat. Menang RM 600 dan kegembiraan +3, seri RM 200. Lawan jadi lebih cekap setiap kali pemain menang (sehingga 3 tahap).

## Bar bawah dan papan Bina

Bar bawah ada 6 butang: Bina, Kalendar, Penduduk, **Permintaan**, **Pekerja** dan Ubah. Permintaan dan Pekerja menunjukkan lencana nombor (permintaan aktif, permohonan kerja baharu). Tab Permintaan menyenaraikan semua permintaan penduduk (ketuk untuk terus ke penduduk itu). Tab Pekerja menyenaraikan pekerja watak dan permohonan kerja (Terima/Tolak/Berhenti). Papan Bina mengandungi semua tab binaan: Rumah, Tani, Ternak, Hiasan, Kemudahan, Pelancongan, Utiliti dan Tanah. Leret tab ke tepi untuk lihat semua. Ketuk petak tanaman kosong di peta untuk terus buka tab Tani.

## Pad silang 4 arah

Malam Otak-Otak dan kawalan watak di peta guna pad silang kuning-oren dengan anak panah putih. Tekan dan tahan satu anak panah, atau seret jari dari satu anak panah ke anak panah lain tanpa mengangkat jari. Tekan di sudut antara dua anak panah untuk bergerak serong. Tengah pad tidak menggerakkan watak.

## Muzik latar

Lagu tema (19 saat, `assets/muzik-latar.mp3`) dimainkan berulang tanpa henti. Lagu ini dibenamkan dalam `index.html` supaya game kekal satu fail. Pelayar tidak membenarkan bunyi sebelum pengguna menyentuh skrin, jadi muzik bermula pada sentuhan pertama. Muzik berhenti bila aplikasi atau tab ditutup ke latar, dan boleh disenyapkan di **Penduduk → Muzik latar**.

## Watak pemain

Pemain ada watak sendiri yang mewakili dirinya di kampung. Tetingkap cipta watak muncul secara automatik, atau ketuk butang wajah di atas sebelah kanan.

**Profil:** nama, jantina, warna kulit, rambut (pendek, panjang, atau bertudung untuk perempuan) dan warna tudung, warna baju dan warna seluar. Semuanya percuma dan boleh diubah bila-bila masa.

**Pakaian** (beli sekali, pakai bila-bila masa):

| Jenis | Barang (harga, kelebihan) |
|---|---|
| Baju | Baju-T (percuma), Baju Melayu RM 150, Kemeja Batik RM 220, Baju Kurung RM 200 (perempuan), Jersi Belang RM 180, Jaket Kulit RM 260 |
| Seluar | Jean (percuma), Slack RM 80, Kain Pelikat RM 90, Seluar Pendek RM 60 |
| Kaca mata | Bulat RM 90, Hitam RM 120 (kegembiraan +2), Emas RM 300 (kegembiraan +4) |
| Kasut | Selipar (percuma), But Getah RM 70 (XP tani +50%), Kasut Sukan RM 140 (laju +30%), Kasut Kulit RM 200 (laju +15%, kegembiraan +1) |
| Topi | Topi Jerami RM 50 (XP tani +25%), Songkok RM 60, Topi Kapten RM 80, Topi Keselamatan RM 120 (XP kecemasan +50%) |

**Kerja automatik** (setiap kerja perlu dibuka dengan tahap tertentu, dan boleh dihidup atau dimatikan):

| Tahap | Kerja |
|---|---|
| 1 | Tuai tanaman (dan tanam semula) |
| 2 | Jaga ternakan (jual hasil, beri makan) |
| 3 | Halau anjing dan tikus |
| 4 | Padam api dan pam banjir |
| 5 | Rawat orang sakit |
| 6 | Baiki pencawang |
| 7 | Lawan raksasa |

**XP:** tuai +6, jaga ternakan +4, setiap ketukan pada ancaman +2. XP dikira sama ada pemain ketuk sendiri atau watak yang buat. Tahap: 40, 120, 250, 450, 700, 1000 XP dan seterusnya.

Watak berjalan di atas jalan, kemudian turun ke petak tanaman, kandang atau tempat kejadian untuk bekerja. Bila tiada kerja, watak bersiar-siar. Namanya ditunjukkan dalam label emas di atas kepala.

## Kawal watak, berbual dan pekerja

- **Butang Kawal** (bawah kanan peta) muncul selepas watak dicipta. Bila ditekan, pad silang 4 arah (kuning) muncul (atau papan kekunci anak panah/WASD). Watak boleh berjalan di rumput, jalan dan jambatan, tetapi tidak melalui bangunan, air atau tanah yang belum dibeli. Kamera mengikut watak dan kerja automatik berhenti. Tekan **Auto** untuk kembali bekerja sendiri.
- **Masuk rumah:** semasa mod Kawal, bila watak dekat dengan rumah, butang **Masuk rumah <pemilik>** muncul. Di dalam, ada bilik dengan perabot ikut jenis rumah: Rumah Kampung (tikar, TV, dapur, tilam), Teres (sofa, meja makan, katil), Banglo (piano, tangga, dua katil) dan Rumah Panjang (ruai, pintu bilik, gong, tempayan). Hiasan kucing dan pasu turut kelihatan di dalam.
  - Penghuni yang sedang berada di rumah kelihatan: menonton TV, memasak, makan, bermain piano, atau tidur waktu malam (9 malam hingga 6 pagi).
  - **Rumah watak sendiri:** buka mana-mana rumah dan tekan **Jadikan rumah <nama watak>**. Penghuni lama berpindah ke rumah lain. Rumah ini bermula **kosong tanpa perabot**, dan penduduk lain tidak akan pindah masuk.
  - Di dalam rumah sendiri, butang **Perabot** membuka kedai perabot: katil, almari, peti ais, dapur, sofa, TV, meja kopi, meja makan, mesin basuh, rak buku, meja belajar, piano, lampu, pasu, karpet dan tikar. Pilih perabot, kemudian sentuh lantai dan seret: bingkai hijau bermaksud boleh letak, merah bermaksud tidak. Lepaskan jari untuk letak (duit ditolak bila diletakkan).
  - Ketuk perabot untuk **Alih** atau **Simpan ke stor**. Perabot dalam stor boleh diletak semula secara percuma.
- Putar: semasa meletak perabot, tekan "⟳ Putar" pada jalur di atas untuk memusing 90 darjah (ukuran lebar dan panjang bertukar). Perabot yang sudah diletak: ketuk, kemudian "⟳ Putar"; jika tiada ruang di situ, game cuba menganjak sedikit, atau meminta pemain Alih dan putar semasa meletak. Arah disimpan (S.me.furn[].r).
  - Gerakkan watak dengan pad yang sama. Dekat dengan penghuni, butang Bual muncul. Keluar melalui pintu KELUAR di bawah, atau butang Keluar.
- **Butang Bual dengan <nama>** muncul bila watak dekat dengan penduduk. Lembaran penduduk juga ada butang Bual.
- Lembaran bual: gambar penduduk yang boleh **diseret pada rambut, kepala, tangan atau kaki** (tertarik seperti getah, kemudian kembali). Penduduk bereaksi ("Aduh! Rambut saya!", pening, hampir jatuh) dan hubungan berkurang. Tarik tangan bila sudah berkawan dianggap ajakan berjalan. Kanak-kanak tidak boleh ditarik.
- Butang Sapa, Berbual, Puji, Bergurau (70% lawak menjadi) dan Beri hadiah RM 50 menaikkan hubungan (paling banyak 3 kali sehari bagi setiap penduduk, kecuali hadiah). Tahap: Marah, Kurang senang, Biasa, Kenalan, Kawan, Kawan baik. Penduduk yang marah enggan berbual.
- **Pekerja:** penduduk dewasa (18-60 tahun) kadang-kadang memohon kerja dengan watak pemain (Berita kampung + tab Pekerja, Terima atau Tolak; luput selepas 5 hari). Pemain juga boleh menawar kerja dalam lembaran bual (ditolak jika hubungan rendah).
  - Pekerja ladang (RM 25 sehari, perlu kerja Tuai): menuai tanaman masak.
  - Penjaga ternakan (RM 30, perlu tahap 2): menjual hasil dan memberi makan haiwan.
  - Pengawal kampung (RM 35, perlu tahap 3): menghalau anjing dan tikus ketika masalah harian.
  - Juruelektrik (RM 40, perlu tahap 3, perlu ada Pencawang): membaiki pencawang yang rosak bila bekalan elektrik terputus, siang atau malam, dalam kira-kira 2 jam game. Bekalan elektrik juga kurang kerap terputus (kira-kira separuh) selagi ada juruelektrik.
  - Pekerja bekerja setiap jam antara 7 pagi dan 6 petang. Gaji dibayar setiap hari; jika duit tak cukup, semua pekerja berhenti. Tiada had bilangan pekerja (paling banyak 3 permohonan menunggu pada satu masa). Kerja pekerja tidak memberi XP kepada watak.

## Logik permintaan penduduk

- Penduduk hanya meminta sesuatu yang memang kurang ikut saiz kampung. Contohnya: sekolah 1 bagi setiap 25 penduduk, klinik 1 bagi setiap 30, kedai 1 + 1 bagi setiap 12, warung 1 + 1 bagi setiap 10, dan rumah hanya bila rumah hampir penuh. Balai Bomba, Balai Polis, Hospital dan Lapangan Terbang cukup satu.
- Permintaan yang tak lagi perlu (contohnya bangunan dah cukup, atau peminta dah berpindah) dibuang sendiri.
- Permintaan yang tak ditunaikan dalam 12 hari luput. Selepas permintaan selesai atau luput, perkara yang sama tidak diminta lagi selama 6 hingga 8 hari.

## Masalah harian

Setiap hari, pada waktu rawak antara pagi dan petang, satu masalah berlaku. Kad merah muncul di atas peta dengan kiraan masa (30–45 saat sebenar), bilangan ancaman dan butang **Cari**. **Tiada bonus duit**: ganjaran untuk pemain akan direka semula kemudian.

Jika kemudahan kecemasan sudah dibina dan ada jalan, bantuan datang **secara automatik** dan kiraan masa dihentikan:

- **Balai Bomba** (RM 3,500): kereta bomba memandu di atas jalan ke tempat terdekat, anggota bomba turun dengan hos, kemudian memadam api atau mengepam air banjir.
- **Balai Polis** (RM 3,200): kereta polis datang, dan anggota polis turun untuk menangkap anjing liar dan tikus serta menghalau raksasa.
- **Hospital** (RM 5,000): penduduk yang sakit terus berjalan di atas jalan ke hospital dan dirawat di sana.

Jika kemudahan itu tiada, atau tempat kejadian terlalu jauh dari jalan (lebih 14 petak), pemain perlu ketuk ancaman sendiri sebelum masa tamat. Penduduk juga akan meminta kemudahan tersebut.

| Masalah | Bantuan automatik | Cara atasi sendiri | Jika gagal |
|---|---|---|---|
| Anjing liar | Polis | Ketuk setiap anjing | Anjing mencuri hasil ternakan dan merosakkan tanaman |
| Serangan tikus | Polis | Ketuk setiap tikus | Tanaman berundur 2 hari setiap kali dimakan |
| Raksasa paya | Polis | Ketuk berkali-kali | RM 150 kos baiki setiap rumah yang dirosakkan |
| Banjir kilat | Bomba | Ketuk petak berlumpur dua kali | Tanaman dan hasil ternakan di petak banjir musnah |
| Wabak demam | Hospital | Ketuk penduduk sakit (RM 15, percuma jika ada Klinik) | RM 60 kos hospital seorang |
| Kebakaran | Bomba | Ketuk api 10 kali (6 jika ada Tangki Air) | Kos baiki 50% harga bangunan |
| Elektrik terputus | Tiada | Ketuk pencawang 6 kali | Hilang kutipan bil elektrik hari itu |

Berjaya: kegembiraan +3. Gagal: kegembiraan −6 yang pulih 1 mata sehari.

## Pelancongan (sumber bonus duit)

Pelancong ialah NPC sementara yang datang dari luar negara (Jepun, Korea, Australia, Jerman dan lain-lain), memakai topi jerami, kamera dan beg galas.

**Pintu masuk:** setiap pagi sekumpulan pelancong tiba sama ada dengan **kapal terbang**, yang mendarat di Lapangan Terbang, atau dengan **bot pelancong**, yang belayar ikut sungai ke Jeti. Kedua-duanya mesti ada jalan di sebelahnya.

**Bilangan pelancong** bergantung pada:
- daya tarikan (jumlah tarikan pelancong yang dibina);
- kegembiraan penduduk;
- perayaan (+50%);

dan dihadkan oleh bilangan bilik yang kosong.

**Penginapan:**
- **Hotel** RM 4,000: 6 bilik, RM 45 semalam bagi setiap tetamu.
- **Chalet Tepi Sungai** RM 2,600: mesti di tepi sungai; 3 bilik, RM 75 semalam.
- Bayaran menginap dikutip bersama pendapatan harian. Pelancong menginap 2–3 malam, kemudian pulang ikut pintu masuk asal (kapal terbang berlepas).

**Tarikan pelancong** (pelancong berjalan ikut jalan dan membayar tiket sekali sehari bagi setiap tarikan; +30% semasa perayaan):

| Tarikan | Harga | Tiket | Daya tarikan |
|---|---|---|---|
| Muzium Warisan | RM 3,000 | RM 15 | 3 |
| Taman Rekreasi | RM 1,500 | RM 5 | 2 |
| Pasar Seni | RM 2,200 | RM 12 | 2 |
| Menara Tinjau | RM 3,600 | RM 20 | 3 |

Pelancong juga berbelanja RM 8–17 di kedai dan warung. Ketuk pelancong untuk berbual. Papan Penduduk menunjukkan bilangan pelancong dan bilik, daya tarikan, pintu masuk, jumlah pelawat serta kutipan tiket.

Penduduk akan meminta Hotel (bila ada pintu masuk), Muzium, Taman dan Pasar Seni (bila ada hotel), Jeti atau Lapangan Terbang (bila hotel tiada pintu masuk), dan hotel tambahan bila bilik penuh.

## Lapangan Terbang

Lapangan Terbang (RM 9,000) ialah pintu masuk pelancong. Ia juga untung RM 60 sehari tambah RM 3 bagi setiap penduduk.

## Perayaan dan kesannya

| Perayaan | Hiasan di rumah | Kesan permainan |
|---|---|---|
| Tahun Baru (1 Jan) | Bunga api waktu malam | +RM 200 |
| Thaipusam* | Kolam dan pelita | +12 gembira jika ada Kuil |
| Tahun Baru Cina | Tanglung merah, bunga api | Kedai ×2, angpau jika ada Tokong |
| Ramadan* (sebulan) | Pelita, bazar di warung | Warung ×2 |
| Hari Raya Aidilfitri* | Pelita dan ketupat | Kutipan rumah terbuka, +15 jika ada Masjid |
| Hari Pekerja (1 Mei) | Panji-panji | +8 gembira |
| Hari Raya Haji* | Pelita dan ketupat | Hasil lembu dan kambing ×2 |
| Wesak* | Tanglung kuning | +12 jika ada Tokong |
| Pesta Kaamatan (30–31 Mei) | Panji-panji | Harga tanaman ×1.5 |
| Hari Gawai (1–2 Jun) | Panji-panji | Harga tanaman ×1.5, +12 jika ada Rumah Panjang |
| Awal Muharram*, Maulidur Rasul* | Panji-panji | +8 jika ada Masjid |
| Hari Kebangsaan (31 Ogos), Hari Malaysia (16 Sep) | Jalur Gemilang di setiap rumah | +15 / +12 jika ada Balai Raya |
| Deepavali* | Kolam berwarna, pelita, bunga api | +15 jika ada Kuil |
| Krismas (25 Dis) | Lampu berkelip | +12 jika ada Gereja |

\* Tarikh ikut kalendar bulan, jadi dalam draf ini ia **anggaran** (2027 sebagai asas; tarikh Islam berundur ~11 hari setahun). Versi sebenar patut guna jadual rasmi cuti umum.

## Cadangan fasa seterusnya

1. **Grafik dan bunyi**: sprite isometrik, muzik latar gamelan/kompang, bunyi ayam dan azan yang sesuai.
2. **Kalendar sebenar**: guna tarikh rasmi JAKIM dan cuti umum negeri; pilih negeri untuk cuti negeri (contoh Hari Hol, Hari Keputeraan Sultan).
3. **NPC lebih hidup**: jadual harian (ke sekolah, ke kebun, ke masjid hari Jumaat), hubungan keluarga, perkahwinan dan kenduri.
4. **Acara perayaan interaktif**: ziarah rumah terbuka, kutip duit raya/angpau, pertandingan pelita, perarakan Merdeka.
5. **Ekonomi lebih dalam**: musim hujan dan kemarau, banjir, pasar tani mingguan, eksport ke pekan.
6. **Pembinaan bebas**: binaan 2×2, pusing arah, pagar, hiasan dalaman rumah.
7. **Aplikasi telefon**: bungkus sebagai aplikasi Android/iOS (Capacitor), simpanan awan, pemberitahuan "tanaman sudah masak".
