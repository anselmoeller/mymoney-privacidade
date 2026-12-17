# Kebijakan privasi — Paz Financeira 3.0.0

Revisi: 16 Desember 2026

## Di mana data saya disimpan?

Catatan tersimpan di perangkat. Sinkronisasi lokal bersifat opsional. Kurs mata uang, layanan suara sistem, iklan dan fitur daring lainnya dapat memakai internet. Ketersediaan bergantung pada platform dan izin.

## Apa yang terjadi jika saya berdonasi?

Donasi melalui Pix bersifat sukarela. Periksa penerima di aplikasi bank. Lembaga keuangan memproses pembayaran sesuai kebijakannya. Donasi tidak menghapus iklan atau membuka fitur.

## Sinkronisasi lokal

Sinkronisasi sukarela menghubungkan Android (10 atau lebih baru) dan Windows yang diotorisasi pada jaringan privat yang sama. Windows menjadi host. Pemasangan memproses kredensial, ID tautan dan basis data, IP dan port lokal, sidik jari sertifikat, hash, status pertukaran dan konflik; TLS 1.3 memverifikasi sertifikat pasangan. Catatan keuangan, catatan pribadi, tugas dan rekaman kompatibel dapat ditransfer sesuai kemampuan, izin, berkas tersedia dan batas ukuran. Otomatisasi bergantung pada keadaan dan ketersediaan aplikasi. Tidak memakai server sinkronisasi pengembang. Pencabutan tautan menghentikan pertukaran berikutnya, bukan menghapus salinan yang diterima. PIN dan lisensi tidak disinkronkan. Simpan cadangan terpisah.

## Perencanaan keluarga dan impor

Alat memproses data secara lokal untuk rencana belanja, perkiraan, evaluasi anggaran, langganan, pencatatan cepat, anggaran keluarga dan pelunasan utang. Impor membaca berkas OFX, QFX, CSV dan XLSX kompatibel yang dipilih pengguna, yang dapat berisi tanggal, nominal, deskripsi dan ID transaksi; tinjau sebelum menyimpan, tanpa kredensial bank. Anggaran keluarga dapat menyimpan nama atau nama panggilan, pemasukan, kontribusi, pengeluaran dan target serta membagikan ringkasan terenkripsi hanya-baca dengan kunci terpisah. Ini bukan akun keluarga daring. Tinjau isi dan bagikan kunci secara terpisah; penerima dapat menyimpan salinan yang tidak dapat dicabut dari jarak jauh. Perkiraan tidak menjamin hasil.

## Windows: data dan lisensi

Di Windows, basis data terstruktur memakai AES-256-GCM dengan kunci dilindungi penyimpanan aman Windows (Electron safeStorage/DPAPI); PIN akses opsional 8–16 digit. Audio tidak otomatis mendapat perlindungan yang sama. Windows Hello tidak ditawarkan sebagai fitur tersedia. Perekaman, transkripsi lokal kompatibel dan OCR bergantung pada izin dan sumber daya; WAV sementara dapat tertinggal setelah kegagalan. Dikte Win+H dapat memakai layanan daring sesuai pengaturan. Di Windows, cadangan menggunakan PIN tersendiri sepanjang 8 hingga 16 digit dan enkripsi AES-256-GCM dengan scrypt. Pencadangan otomatis memerlukan aplikasi aktif dan tidak terkunci. Pengingat dapat muncul di layar terkunci. Microsoft dapat memproses data akun, perangkat dan instalasi untuk distribusi dan pembaruan. Windows tidak menggunakan AdMob atau telemetri jarak jauh dari pengembang. Permintaan kurs opsional memakai kode mata uang, bukan saldo. Data disimpan hingga dihapus; hapus ekspor terpisah. Pengembang tidak dapat menghapus atau memulihkan basis data lokal dari jarak jauh.

## Diagnostik dan pemberitahuan opsional

Di Android resmi, Analytics, Crashlytics, Performance Monitoring dan pengumuman FCM bersifat opsional, terpisah dan dinonaktifkan secara bawaan. Diagnostik lokal tidak mengirim catatannya. Layanan yang diizinkan dapat memproses peristiwa penggunaan, ID teknis, data perangkat dan koneksi, gangguan, metrik dan topik bahasa sesuai tujuan. Nominal, PIN, catatan, gambar dan audio tidak sengaja disertakan. Pencabutan tidak menghapus data yang sudah diterima; komponen teknis SDK dapat tetap beroperasi. Iklan AdMob dan verifikasi pembelian dijelaskan di bawah.

## 1. Aplikasi dan tujuan

Kebijakan ini berlaku untuk Ketenangan Finansial (sebelumnya MyMoney, MeuDinheiro, dan MiDinero), dikembangkan oleh Anselmo Eller, dengan ID paket Android com.anspro.mymoney.app, versi 3.0.0. Aplikasi membantu mengatur pengeluaran, pemasukan, catatan, rekaman suara, tugas, jurnal, dan target tabungan. Aplikasi bukan bank, perusahaan pialang, atau penyedia transaksi perbankan.

Data pribadi utama disimpan pada perangkat. Anda tidak perlu membuat akun daring pada pengembang untuk membuat atau menyimpan data tersebut.

## 2. Informasi yang Anda masukkan

Bergantung pada fitur yang digunakan, aplikasi menyimpan jumlah dan tanggal keuangan, status pembayaran, sumber pemasukan, tugas dan pengingat, isi catatan dan jurnal, target tabungan, rekaman audio, teks hasil pemindaian foto, serta bahasa, negara, mata uang, tema, dan pengaturan akses.

PIN akses bersifat opsional dan terdiri dari 8 sampai 16 angka. PIN yang terdaftar juga diperlukan untuk operasi cadangan terlindungi dan pengelolaan berkas audio. Jangan menyimpan kata sandi perbankan atau nomor kartu lengkap dalam catatan.

## 3. Penyimpanan lokal dan keamanan

Data profil terstruktur, termasuk catatan keuangan, pemasukan, catatan teks, dan tugas, dienkripsi saat disimpan dengan AES-256-GCM. Kunci enkripsi disimpan melalui penyimpanan aman sistem operasi. Sebagian preferensi antarmuka dapat menggunakan perlindungan berbeda.

Berkas audio yang direkam disimpan di area privat aplikasi, tetapi tidak otomatis mendapat enkripsi yang sama seperti basis data terstruktur. PIN, kode pemulihan, dan autentikasi biometrik menggunakan mekanisme keamanan perangkat. Aplikasi tidak mengumpulkan atau menyimpan data sidik jari.

Tidak ada sistem yang sepenuhnya menghilangkan risiko, khususnya pada perangkat yang dimodifikasi atau tidak terlindungi.

Panel Diagnostik dan Penggunaan Lokal di Pengaturan menyimpan perkiraan jumlah pembukaan aplikasi, kunjungan ke fitur, operasi lokal, dan daftar terbatas kode kesalahan teknis di perangkat. Penghitung disimpan dalam preferensi lokal; kode kesalahan disimpan di penyimpanan aman sistem. PIN, jumlah uang, isi catatan, identitas profil, pesan kesalahan, dan stack trace tidak dicatat. Data tersebut tidak dikirim kepada pengembang atau layanan analitik, dapat dihapus secara terpisah, dan bukan ukuran pemasangan dari Google Play.

## 4. Suara, transkripsi, kamera, dan OCR

Dengan izin mikrofon, Anda dapat merekam catatan suara pada perangkat. Transkripsi berkas audio yang sudah direkam, jika tersedia, mewajibkan pengenalan suara pada perangkat dan tidak mengizinkan pemrosesan audio melalui jaringan. Model bahasa lokal yang kompatibel harus terpasang; beberapa format audio tetap mungkin tidak didukung. Dikte langsung adalah fitur terpisah yang dapat memakai layanan sistem atau pihak ketiga melalui internet sesuai konfigurasi perangkat.

Pengenalan teks dari foto (OCR) dilakukan pada perangkat. Foto asli tidak otomatis dilampirkan ke catatan. Aplikasi berupaya menghapus berkas sementara, tetapi sistem operasi atau aplikasi lain mungkin menyimpan salinan sendiri. Hanya teks yang Anda pilih untuk disimpan yang menjadi catatan.

Anda dapat menghapus beberapa catatan teks atau audio sekaligus. Penghapusan lokal tidak menghapus salinan yang telah dibagikan atau diekspor.

## 5. Cadangan dan ekspor

Semua fitur gratis, termasuk pencadangan manual dan otomatis, pemulihan tanpa batas dan sinkronisasi lokal. Di Android, Pro hanya menghapus iklan. Di Windows, semua fitur gratis, tanpa iklan atau pembelian tambahan. Cadangan portabel v4 memakai AES-256-GCM dan scrypt; kunci acak dilindungi PIN dan kode pemulihan saat pembuatan. Cadangan otomatis baru memakai kredensial tersebut dan folder lokal pilihan; berkas lama memerlukan kredensial aslinya. Perubahan PIN tidak mengubah berkas lama. Pencadangan dicoba saat aplikasi terbuka atau kembali aktif, tidak dijamin saat ditutup. .mymoney tidak mencakup audio; .myaudio dan .myaudiopack adalah ekspor terpisah yang dilindungi kredensial terkait. Pulihkan data sebelum mengimpor audio. PDF, TXT dan audio yang dibagikan langsung tidak otomatis dilindungi PIN. Anda mengatur penyimpanan dan penghapusan. Cadangan sistem Android tetap dinonaktifkan. Cadangan tidak memindahkan lisensi Pro. Pengembang tidak menyediakan cadangan awan.

## 6. Iklan dan pilihan privasi

Pada versi gratis, Google AdMob dapat menampilkan iklan. Bergantung pada perangkat, pilihan persetujuan, dan kebijakan Google, penyedia iklan dapat memproses alamat IP, identitas perangkat dan iklan, interaksi iklan, serta data diagnostik teknis untuk penayangan, pengukuran, keamanan, dan pencegahan penipuan.

Aplikasi menggunakan Google User Messaging Platform (UMP) untuk meminta dan memperbarui pilihan privasi di wilayah yang mewajibkannya. Permintaan iklan dilakukan hanya jika diizinkan oleh UMP. Pengaturan preferensi iklan tersedia bila diwajibkan. Iklan banner diminta sebagai iklan tidak dipersonalisasi, tetapi data teknis tetap dapat diproses. Penolakan izin iklan yang diperlukan tidak menghalangi penggunaan fungsi pribadi aplikasi.

Pengguna Pro yang telah diverifikasi tidak melihat iklan banner. SDK Google Android mengatur perlakuan iklan dan usia sesuai konfigurasi. Aplikasi tidak mengirim catatan keuangan, teks pribadi, atau rekaman audio ke jaringan iklan.

### Firebase Analytics, Crashlytics, dan Performance Monitoring — opsional

Dalam aplikasi Android resmi, Ketenangan Finansial menyediakan tiga layanan Google Firebase yang terpisah: Analytics (statistik penggunaan), Crashlytics (diagnostik gangguan), dan Performance Monitoring (pengukuran kinerja). Pengguna dapat menyetujui atau menolak masing-masing secara terpisah melalui Pengaturan → Data dan privasi Anda → Izin dan persetujuan. Pengumpulan oleh ketiga layanan tersebut dinonaktifkan secara bawaan dan hanya seharusnya diaktifkan setelah persetujuan yang sesuai. Pada penggunaan pertama atau setelah pembaruan, pemberitahuan dapat mengajak pengguna meninjau pilihan; membuka halaman tersebut atau memilih “Nanti” bukan persetujuan. Pilihan ini terpisah dari preferensi iklan AdMob.

Jika Analytics diizinkan, Google dapat menerima peristiwa penggunaan, seperti pembukaan pertama, sesi, dan layar yang dikunjungi, versi aplikasi, model dan sistem perangkat, pengenal instans aplikasi, serta bergantung pada SDK dan pengaturannya, pengenal iklan dan perkiraan lokasi berdasarkan alamat IP. Data tersebut dipakai untuk memahami penggunaan dan meningkatkan aplikasi. Jumlah uang, deskripsi rekening, isi catatan, dan data yang dimasukkan pengguna tidak dimasukkan secara sengaja ke data analitik.

Jika Crashlytics diizinkan, Google dapat menerima laporan aplikasi berhenti, kesalahan nonfatal, jejak tumpukan teknis, pengenal instalasi, serta informasi aplikasi, sistem operasi, dan perangkat untuk menyelidiki masalah kestabilan. Diagnostik khusus dibatasi pada kode teknis yang telah ditentukan. PIN, saldo, teks catatan, rekaman audio, atau isi dokumen tidak ditambahkan secara sengaja ke laporan.

Jika Performance Monitoring diizinkan, Google dapat menerima durasi pembukaan aplikasi, tampilan layar, dan operasi yang dipantau, metrik kinerja dan jaringan (misalnya waktu permintaan dan alamat layanan tanpa parameter URL atau isi permintaan), serta detail teknis perangkat, versi aplikasi, pengenal instalasi, dan perkiraan lokasi. Pengukuran khusus menggunakan nama teknis tetap tanpa isi keuangan atau pribadi.

Penolakan atau pencabutan persetujuan tidak menghalangi fitur keuangan, catatan, tugas, cadangan lokal, atau akses Pro. Pencabutan menghentikan pengumpulan berikutnya oleh layanan terkait, tetapi tidak otomatis menghapus data yang sudah diterima Google. Komponen infrastruktur Firebase, termasuk Firebase Installations, dapat menggunakan pengenal instalasi teknis untuk beroperasi; mematikan peristiwa tidak selalu menghentikan semua pemrosesan teknis SDK. Google dapat memproses data menurut ketentuan penyimpanan dan transfer internasionalnya. Lihat kebijakan privasi Google dan dokumentasi privasi Firebase; untuk data di bawah kendali pengembang, gunakan kontak pada halaman ini.

[Firebase: Privacy and Security](https://firebase.google.com/support/privacy) · [Google Privacy Policy](https://policies.google.com/privacy).

## 7. Pembelian Pro dan pencegahan penipuan

Pembayaran produk Pro permanen diproses oleh Google Play. Aplikasi tidak menerima nomor kartu pembayaran lengkap. Untuk memverifikasi atau memulihkan lisensi, aplikasi mengirim melalui HTTPS ID produk, token pembelian Google Play, ID permintaan acak, dan token Play Integrity sementara ke server verifikasi lisensi di Google Cloud.

Server memeriksa kepemilikan, status pembelian, dan pengakuan transaksi melalui Google Play Developer API. Server tidak menerima PIN, catatan keuangan, isi catatan, atau audio. Google Play, Play Integrity, dan Google Cloud dapat memproses data keamanan teknis, IP, dan log akses secara terpisah berdasarkan kebijakan operasional, retensi, dan transfer internasional mereka.

Lisensi dapat diperiksa kembali setelah pergantian perangkat, pengembalian dana, atau pemulihan. Play Integrity dapat membatasi pembelian pada perangkat yang tidak tersertifikasi atau tidak memenuhi persyaratan keamanan.

## 8. Notifikasi dan izin

Dengan persetujuan Anda, aplikasi menjadwalkan pengingat lokal yang dapat menampilkan judul dan tanggal tagihan, catatan, atau tugas pada notifikasi perangkat. Pengaturan perangkat dapat membuat sebagian data terlihat di layar terkunci. Anda dapat menonaktifkannya dari aplikasi atau Android. Ketepatan waktu dipengaruhi oleh izin dan penghematan baterai.

Izin kamera, mikrofon, notifikasi, biometrik, dan pemilihan berkas diminta saat fitur terkait digunakan. Jika mengaktifkan cadangan otomatis, Anda memberi akses berkelanjutan hanya ke folder lokal yang dipilih. Akses dapat dicabut melalui Android atau dengan mematikan fitur.

Layar Izin dan persetujuan memberi penjelasan serta tindakan masing-masing untuk kamera, mikrofon, notifikasi, alarm tepat waktu, biometrik, pemilihan foto dan berkas, preferensi iklan, dan ketiga layanan Firebase. Tidak ada tombol “Izinkan semua”. Jika Android mengendalikan izin tersebut, aplikasi menampilkan permintaan sistem atau membuka pengaturan perangkat; pemilihan berkas atau folder hanya diminta saat diperlukan. Fitur tertentu mungkin tidak berfungsi tanpa izinnya, tetapi fitur keuangan utama tetap tersedia.

## 9. Kurs dan layanan eksternal

Kartu beranda opsional mengambil kurs referensi dari Frankfurter API. Hanya kode mata uang yang diperlukan yang dikirim, bukan saldo, nilai transaksi, atau catatan pribadi. Penyedia dapat memperoleh data koneksi teknis seperti alamat IP.

Tautan yang dibuka secara sukarela (YouTube, kebijakan, toko, dukungan) serta pembaruan di Google Play tunduk pada kebijakan penyedia masing-masing. Layanan eksternal utama mencakup Google (Play, Billing, Play Integrity, AdMob/UMP, Google Cloud) dan Frankfurter sesuai fitur yang dipakai. Lihat pula Kebijakan Privasi Google.

[Google Privacy Policy](https://policies.google.com/privacy?hl=id)

## 10. Penyimpanan dan penghapusan

Data lokal disimpan sampai dihapus, data aplikasi dibersihkan atau aplikasi dihapus. Hapus kategori dan profil di Pengaturan; ekspor dan salinan yang diterima perangkat lain harus dihapus terpisah. Pengembang tidak mengelola akun daring atau server sinkronisasi pusat dan tidak dapat membaca, memulihkan atau menghapus basis data lokal dari jarak jauh. Retensi data teknis eksternal bergantung pada penyedia dan kewajiban hukum. Hubungi kontak privasi untuk menjalankan hak yang berlaku, seperti akses, koreksi dan penghapusan, termasuk LGPD jika berlaku. Jangan kirim PIN atau catatan keuangan ke dukungan. Situs resmi dihosting di GitHub Pages, yang dapat memproses data akses teknis seperti alamat IP. Video dan tautan eksternal, termasuk YouTube dan toko aplikasi, tunduk pada kebijakan penyedia masing-masing.

## 11. Anak-anak dan remaja

Aplikasi ini tidak secara khusus ditujukan kepada anak-anak. Penggunaannya mengikuti klasifikasi usia Google Play dan pendampingan orang tua bila diperlukan. Aplikasi tidak menyediakan layanan keuangan yang diatur.

## 12. Hak, perubahan, dan kontak

Anda dapat melihat, memperbaiki, dan menghapus catatan lokal melalui aplikasi. Sesuai hukum yang berlaku, termasuk LGPD Brasil dan ketentuan perlindungan data di wilayah Anda, Anda dapat meminta informasi atau menjalankan hak atas data pribadi yang mungkin diproses pengembang. Untuk pilihan iklan, gunakan pengaturan aplikasi atau penyedia. Dukungan tidak dapat memulihkan data lokal terenkripsi tanpa akses ke perangkat.

Kebijakan ini dapat diperbarui jika fitur, penyedia, atau kewajiban hukum berubah. Tanggal yang tertera menunjukkan revisi terakhir.

## 13. Pengendali data dan kontak

Pengembang dan kontak privasi: Anselmo Eller — moneyproapp@gmail.com.

[moneyproapp@gmail.com](mailto:moneyproapp@gmail.com)

## Pengumuman resmi opsional — Firebase Cloud Messaging

Pada versi Android yang mendukung, Ketenangan Finansial dapat mengirim pengumuman umum tentang pembaruan, pemeliharaan, dan fitur baru melalui Firebase Cloud Messaging (FCM) dari Google. Fitur ini dinonaktifkan secara bawaan dan hanya diaktifkan setelah Anda memilih untuk menerimanya di Pusat Notifikasi serta memberikan izin Android yang diperlukan.

Dengan persetujuan Anda, Firebase dapat memproses token pendaftaran teknis dan pengenal instalasi, topik yang sesuai dengan bahasa pilihan di aplikasi, alamat IP, serta data teknis perangkat dan pengiriman. Data tersebut digunakan untuk menyalurkan pesan. Saldo, pengeluaran, PIN, isi catatan, rekaman, dan berkas cadangan tidak disertakan dalam pesan FCM. Pengembang tidak menyimpan basis data token pengguna sendiri.

Bahasa pesan mengikuti bahasa yang dipilih di aplikasi, yang dapat berbeda dari bahasa Android. Saat bahasa berubah, aplikasi mencoba berhenti berlangganan topik lama sebelum bergabung dengan topik baru. Saat offline, perubahan dan pembatalan mungkin tertunda hingga koneksi kembali. Pengiriman tidak dijamin; notifikasi dapat muncul pada layar kunci sesuai pengaturan perangkat.

Anda dapat menonaktifkan pengumuman kapan saja melalui Pusat Notifikasi. Pilihan ini terpisah dari pengingat lokal, izin Analytics, Crashlytics, Performance Monitoring, dan pengaturan iklan. Google memproses informasi teknis menurut kebijakan privasinya. Tidak diperlukan pembelian Pro.

[Firebase Privacy and Security](https://firebase.google.com/support/privacy) · [Google Privacy Policy](https://policies.google.com/privacy)

[Kebijakan privasi](https://anselmoeller.github.io/mymoney-privacidade/id/) · [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement)

## Unduh Paz Financeira dari toko resmi

- [Android — Google Play](https://play.google.com/store/apps/details?id=com.anspro.mymoney.app)
- [Windows — Microsoft Store](https://apps.microsoft.com/detail/9N6FN4RZTFW4)

## 3.0.0 · Kebijakan privasi

Versi referensi 3.0.0. Periksa versi yang tersedia di setiap toko.

Di Android, dikte catatan langsung menggunakan layanan suara sistem, yang dapat memproses suara melalui internet bergantung pada penyedia dan pengaturan. Pada versi 3.0.0, Pencatatan Cepat mengutamakan pengenalan lokal; jika tidak tersedia, pengguna dapat memilih layanan sistem secara tegas setelah pemberitahuan tentang kemungkinan pemrosesan online. Transkripsi berkas rekaman yang kompatibel tetap lokal. Di Windows, pengenalan bawaan memakai mesin lokal yang kompatibel. Ketersediaan bergantung pada mikrofon, izin, bahasa, dan model yang terpasang. Transfer rekaman melalui jaringan lokal terpisah dan opsional, hanya jika diaktifkan. Cadangan yang kompatibel dapat menyimpan preferensi dan kemajuan eksplorasi, tetapi tidak memindahkan PIN, lisensi, atau kredensial sinkronisasi.
