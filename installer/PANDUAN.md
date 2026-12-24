# Billing Rapsstation (prototipe v0.7.8)

Aplikasi billing gabungan warnet (PC) dan rental PS. Terdiri dari dua aplikasi Windows:

| Aplikasi | Dipasang di | Fungsi |
| --- | --- | --- |
| **RapsBillingServer** | PC operator | Aplikasi desktop dengan dashboard operator: status PC/PS, sesi, member, harga & paket, booking, chat, kontrol PC, laporan, log, kontrol TV PS lewat ADB |
| **RapsBillingClient** | Setiap PC client warnet (lewat CCBoot mode Super User) | Layar kunci penuh dengan daftar harga, login member, timer, chat ke operator, kunci sementara |

Pembayaran tidak ada di aplikasi ini. Tagihan dan top up tetap dibayar lewat QRIS ESB. Operator hanya menandai sesi **Lunas** atau **Belum bayar**.

## Isi paket

| File / folder | Keterangan |
| --- | --- |
| `RapsBillingServer-Setup-0.7.8-lokal.exe` | Installer server (Versi lokal) untuk PC operator |
| `RapsBillingClient-Setup-0.7.8.exe` | Installer client, meminta IP PC operator seperti installer Cyberindo |
| `RapsBilling-v0.6.1-lokal-portable.zip` | Versi tanpa installer (folder RapsBillingServer dan RapsBillingClient) |

Versi cloud belum dikirim dulu sampai versi lokal sudah pas.

## Yang baru di v0.7.8

- **Komputer & PS**: panel detail di kiri sekarang tersembunyi. Klik kiri sebuah unit untuk memunculkannya, tutup dengan tombol X atau Esc. Klik dua kali tetap membuka detail lengkap, klik kanan tetap membuka menu.
- **Komputer & PS**: pilihan "Semua unit" diganti dua tombol, **Warnet** dan **Rental**. Klik tombol yang sedang aktif sekali lagi untuk menampilkan semua unit.
- **Chat**: ada kolom cari di atas daftar PC. Bisa dicari dengan nama device, atau nama/username member yang sedang main. Nama yang sedang main juga tampil di daftar.

## Yang baru di v0.7.7

- TV PS sekarang dimatikan dengan **Gambar nonaktif** (menu TV Xiaomi Setelan > Daya > Gambar nonaktif), bukan SLEEP. Layar gelap tetapi TV tetap tersambung jaringan, jadi tombol On dan sesi baru bisa menyalakannya lagi dari billing. Diuji di TV Xiaomi 43" Rapsstation HI: SLEEP (dari RapsBilling maupun DragonPlay) membuat TV memutus jaringan sehingga hanya bisa dinyalakan pakai remote.
- Pilihan di Kelola > Pengaturan > Umum: "Cara mematikan TV PS" = Gambar nonaktif (bawaan) atau Tidur (SLEEP).
- Catatan: TV yang dimatikan pakai remote atau dicabut listriknya tetap tidak bisa dinyalakan dari billing. Jangan matikan TV PS pakai remote.

## Yang baru di v0.7.6

- Perbaikan: akun admin yang login di PC client sekarang benar-benar bisa membuka Task Manager, Run dan CMD. Client mengecek kunci Windows tiap 10 detik: selama mode admin, kunci yang terpasang lagi langsung dibuka. Di mode biasa, kunci yang hilang (mis. dibuka lewat `buka-kunci-windows.bat`) dipasang lagi.
- File baru `kunci-windows.bat` di folder client (ikut installer): klik dua kali untuk memasang lagi kunci Windows setelah dibuka dengan `buka-kunci-windows.bat`. Client yang ter-update lewat LAN tidak mendapat file .bat baru; salin manual dari folder rilis bila perlu.
- Catatan: `buka-kunci-windows.bat` hanya bertahan bila client ditutup dulu (Ctrl+Alt+Shift+Q) atau sedang mode admin; kalau client jalan biasa, kuncinya dipasang lagi dalam 10 detik.

## Yang baru di v0.7.5

- **Mode admin di PC client** sekarang juga membuka kunci Windows level komputer (HKLM) yang bukan dari RapsBilling, misalnya sisa Cyberindo (Task Manager, CMD, Run, regedit), bila client punya hak admin. Baris "Kunci Windows" di detail unit menampilkan kunci luar seperti itu. Bila client tidak punya hak admin, hapus sekali lewat regedit di superuser.

## Yang baru di v0.7.4

- **Deposit Rp disembunyikan** di halaman Member (kartu ringkasan, detail member, pilih member saat mulai sesi, koreksi saldo). Hanya tampil bila member masih punya sisa deposit lama.
- Detail member hanya menampilkan saldo jam **jenis akunnya** (misal hanya PC VIP untuk akun VIP).

## Yang baru di v0.7.3

- **Update client tidak hilang lagi setelah PC restart.** Sebelumnya penjaga client yang jalan tiap menit ikut terhitung sebagai "percobaan jalan", sehingga sekitar 4 menit setelah update, versi baru tercap "gagal dijalankan 3 kali" dan tidak dipakai lagi setelah restart. Sekarang client yang berjalan normal menandai dirinya sehat setiap 30 detik dan menghapus cap gagal itu.
- **Status kunci Windows per PC** di detail unit (klik PC): Terpasang / Tidak terpasang (dengan nama kunci yang hilang) / Mati (securityLock false) / Dibuka (mode admin), plus nama akun Windows dan apakah akun itu Administrator.

## Yang baru di v0.6.9 (TV PS: sambungan seperti DragonPlay)

- **ADB bawaan sekarang menjaga sambungan ke TV tetap terbuka**, sama seperti adb.exe yang dipakai DragonPlay. Sebelumnya RapsBilling membuka sambungan baru untuk tiap perintah. Dugaan: TV Xiaomi yang sedang sleep masih melayani sambungan lama tetapi menolak sambungan baru, sehingga Off bisa tetapi On gagal. Sekarang perintah On (224) dikirim lewat sambungan yang masih terbuka. Pengecekan setiap 20 detik mengirim perintah ringan supaya sambungan tetap hidup.
- **Pilihan memakai adb.exe** (cara yang sama persis dengan DragonPlay) di Kelola > Pengaturan > Umum > "Kontrol TV PS: lokasi adb.exe":
  - Klik **Cari adb.exe di PC ini**. RapsBilling mencari adb.exe yang sedang jalan, folder aplikasi DragonPlay, dan Platform-Tools Google.
  - Klik **Pakai** pada adb.exe dari folder DragonPlay, lalu **Simpan profil**.
  - Untuk kembali, klik **Pakai ADB bawaan** lalu Simpan profil.
  - adb.exe tidak ikut di installer karena lisensi Google tidak mengizinkan disebarkan ulang.
- Cara uji di cabang: jalankan sesi PS, Stop (TV mati), lalu mulai lagi (TV harus menyala). Uji dulu dengan ADB bawaan. Bila tetap gagal, pilih adb.exe DragonPlay lalu uji lagi. Catat hasil keduanya.

## Yang baru di v0.6.8

- Layar login PC client **tidak lagi menampilkan daftar harga** (pilihan "Tampilkan daftar harga" di Pengaturan juga dihapus).
- **Perbaikan "paket 500"**: server billing (exe) selalu gagal mengirim file update ke PC client (HTTP 500), jadi update client lewat LAN tidak pernah jalan sejak v0.5.3. Sudah diperbaiki di server. Cukup perbarui **server** ke 0.6.8; client lama (mis. 0.6.5) lalu bisa diperbarui dari dashboard tanpa instal ulang.
- **Update client sekarang** tidak lagi diam. Bila tidak ada yang bisa dipasang, muncul pesan:
  - "Server belum punya paket update client": isi token GitHub di Kelola > Pengaturan > Update, lalu Cek update sekarang.
  - "Client sudah versi X (paket di server X)": server perlu diperbarui dulu.
  - Bila berhasil: "Update client 0.6.5 → 0.6.8", lalu client jalan ulang sendiri.
- Ingat: PC client mengambil update dari **PC server billing**, bukan langsung dari GitHub. Jadi server harus diperbarui lebih dulu.

## Yang baru di v0.6.7 (TV PS seperti DragonPlay)

- **Matikan TV = SLEEP (kode 223)**, sama seperti DragonPlay, termasuk tombol Off manual dan matikan otomatis. Sebelumnya tombol Off memakai POWER (26) yang di TV Xiaomi membuat jaringan TV ikut mati, sehingga TV tidak bisa dinyalakan lagi dari aplikasi.
- **Nyalakan TV = WAKEUP (kode 224) saja.** Tombol POWER otomatis setelah WAKEUP dihapus, karena POWER itu bolak-balik dan bisa mematikan lagi TV yang sedang menyala.
- **Dicoba terus seperti DragonPlay**: setiap 20 detik server mengecek TV. Selama sesi berjalan (tidak dijeda) dan TV masih tidur, WAKEUP dikirim lagi sampai TV menyala. TV yang tidak terjangkau di-ping dulu lalu dicoba lagi. Tercatat di Log sebagai `tv.wakeRetry`.
- Penting: matikan TV lewat aplikasi (SLEEP), jangan cabut listriknya. TV yang dicabut listriknya tidak bisa dinyalakan lewat jaringan oleh aplikasi mana pun.

## Yang baru di v0.6.6

- **Harga & Paket**: tombol pilihan "Warnet (PC) / Rental PS" di kartu kategori dihapus. Jenis kategori sekarang hanya tampil sebagai label, karena jenis ditentukan saat kategori dibuat (Tambah kategori > Jenis).
- **Mode demo dihapus** (menu Pengaturan > Backup dan pita oranye). Kalau server masih dalam mode demo saat diperbarui ke versi ini, data asli dikembalikan otomatis saat aplikasi server menyala.
- **Transaksi > filter jam**: pilih jam mulai sesi, misalnya 18:00 s/d 22:00. Rentang boleh melewati tengah malam (misal 22:00 s/d 06:00). Ringkasan di atas tabel dan Ekspor CSV ikut filter ini.

## Yang baru di v0.6.5 (build uji coba Harapan Indah)

- **Penanda mode demo**: selama Mode demo aktif, di bawah menu muncul pita oranye "MODE DEMO aktif". Pastikan pita ini **tidak ada** sebelum cabang buka. Kalau ada: Kelola > Pengaturan > Backup > Keluar mode demo.
- Ringkas langkah uji coba (detail di checklist uji cabang):
  1. Di PC operator: pasang `RapsBillingServer-Setup-0.7.5-lokal.exe`. Pastikan port 8080 belum dipakai aplikasi lain (`netstat -ano | findstr :8080`).
  2. Pengaturan > Update: isi token GitHub agar server dan client dapat update otomatis berikutnya.
  3. Pasang `RapsBillingClient-Setup-0.7.5.exe` hanya di image CCBoot untuk PC uji (tanpa client Cyberindo di image itu), isi IP PC operator.
  4. Nyalakan PC uji: PC otomatis terdaftar di Komputer & PS. Cek versi client di layar kunci = 0.6.5.
  5. TV PS tidak dimasukkan ke RapsBilling selama uji coba.

## Yang baru di v0.6.4

- **Mode demo (presentasi & pelatihan)**: Pengaturan > Backup > "Mode demo". Aplikasi diisi data contoh satu cabang (30 PC reguler, 22 PC VIP, 4 PS4, 4 PS5, 22 member, transaksi, chat, dan riwayat 14 hari). Nama cabang diberi tanda "(DATA CONTOH)". Data asli otomatis dicadangkan dulu (file `pre-demo-...json` di folder backup) dan dikembalikan utuh saat menekan **Keluar mode demo**. Mode demo tidak bisa dimulai bila ada sesi berjalan. PC dan TV contoh tidak mengirim perintah ke jaringan.
- **Perbaikan hitungan menit main**: sesi yang sudah selesai tidak lagi terus bertambah menitnya. Ini membetulkan angka jam main bulan ini, unit terlaris, utilisasi, serta menit di laporan shift/rentang.
- **Halaman Update**: client yang versinya lebih baru dari paket di server tidak lagi ditandai "belum terbaru".
- Dialog Kontrol massal: tombol tidak lagi terpotong di layar kecil.

## Yang baru di v0.6.3

- Menu klik kanan PC/PS sekarang bisa digulir (scroll) atas-bawah bila panjang, dan tidak tertutup saat digulir.
- Opsi "Lihat layar" dihapus. Untuk melihat layar PC pakai Remote VNC atau Remote cepat (juga di panel detail unit).

## Yang baru di v0.6.2

- **Kontrol mouse & keyboard remote lebih andal**: penggerak input sekarang langsung di dalam aplikasi client (tidak lagi lewat program terpisah RapsInput.exe, yang tetap ada sebagai cadangan).
- **Baris info di viewer remote**: menampilkan versi client PC, status kontrol (aktif / gagal + alasannya), jumlah perintah yang dijalankan, dan cek apakah kursor PC benar-benar ikut bergerak.
- **Update client sekarang**: klik kanan PC > "Update client sekarang", atau tombol di viewer bila client masih versi lama. Client langsung pindah ke versi terbaru walau sedang ada sesi (sesi tetap jalan, layar sebentar terkunci lalu terbuka lagi).

## Yang baru di v0.6.1

- **Remote cepat (video 30 fps + kontrol)** (klik kanan PC, dulu "Lihat layar langsung"): layar PC client dikirim sebagai video langsung (WebRTC, H.264 bila tersedia) dari PC client ke dashboard lewat LAN, sampai 30 fps dan resolusi penuh. Bila video langsung gagal (mis. client lama), otomatis kembali ke mode gambar.
- Pilihan kualitas: Hemat (ringan), Normal (seimbang), Tajam (teks paling jelas).
- Indikator di bar viewer: fps dan status penggerak mouse/keyboard di PC ("input ✓ N" = N perintah sudah dijalankan di PC). Bila penggerak tidak jalan, pesannya tampil di bar.

## Yang baru di v0.6.0

- Remote VNC: pengecekan sebelum membuka viewer sekarang ikut membaca jawaban keamanan VNC, jadi blokir "Too many security failures" (setelah beberapa kali password salah) dan penolakan lain langsung ketahuan dengan alasannya, lalu diperbaiki otomatis (VNC di PC dijalankan ulang).
- Client mematikan blokir otomatis TigerVNC (BlacklistThreshold), karena VNC sudah hanya menerima IP server billing.
- Bila sesi VNC tetap putus, pesan di viewer menampilkan detail teknis dari VNC/noVNC, dan tercatat di Log (vnc.short).
- Server untuk macOS (khusus testing): data disimpan di ~/RapsBillingServer.

## Yang baru di v0.5.9

- MAC PC: server mencoba 3 cara (arp -a <IP>, arp -a, PowerShell Get-NetNeighbor) saat PC tersambung dan diulang tiap menit selama PC online sampai tercatat. Bila gagal, alasannya tampil di baris MAC panel detail dan di Log (pc.macFail).
- Remote VNC: alasan gagal yang sebenarnya ditampilkan. Bila VNC di PC menolak/terputus, dashboard otomatis menyuruh client menulis ulang password + IP server dan menjalankan ulang VNC, lalu mencoba lagi sekali. Ada juga menu klik kanan **Perbaiki VNC di PC ini**.
- Client menjalankan ulang VNC setiap pertama kali tersambung ke server, supaya pasti memakai password terbaru.

## Yang baru di v0.5.8

- Perbaikan: MAC PC tidak tercatat bila client di PC masih versi lama (image CCBoot). Sekarang server membaca MAC langsung dari tabel ARP Windows saat PC tersambung, jadi tidak bergantung versi client.
- MAC PC tampil di panel detail unit, dan bisa diisi manual di klik kanan > Ubah unit (kosong = otomatis).

## Yang baru di v0.5.7

- Baru: **Nyalakan PC (Wake-on-LAN)** di klik kanan PC yang mati/offline, dan **Nyalakan semua** di Kontrol massal.
- Alamat MAC PC dicatat otomatis setiap client billing tersambung (dan dari tabel ARP Windows bila belum ada). Jadi setiap PC perlu menyala dan tersambung sekali dulu.
- Syarat di PC client: **Wake-on-LAN aktif di BIOS** (biasanya "Wake on LAN", "Power On By PCI-E" atau "Resume by PCI-E Device") dan di driver kartu jaringan Windows ("Wake on Magic Packet" = Enabled). Untuk PC diskless CCBoot, setelah menyala PC boot dari jaringan seperti biasa. *[Perlu konfirmasi: diuji di PC cabang]*

## Yang baru di v0.5.6

- Perbaikan: di menu **Chat**, kolom ketik pesan tidak lagi terpotong/hilang saat di-scroll. Tinggi kotak chat menyesuaikan layar.
- Baru: tombol **Hapus chat** di kepala chat room. Semua pesan dan gambar dengan PC itu dihapus permanen (dengan konfirmasi), juga di jendela chat PC client. Tercatat di Log (chat.clear).

## Yang baru di v0.5.5

- Perbaikan: **Ganti password dari panel client** gagal bila nama member berbeda dengan username (contoh nama "Budi Santoso", username "budi"). Sekarang memakai akun member yang sedang login. Perbaikan di server juga membuat client lama ikut bisa.

## Yang baru di v0.5.4

- Password member warnet boleh 1 karakter juga dari form **Tambah member** di dashboard.
- Installer terbaru juga ada di GitHub: repo **sultanrp/rapsbilling-update**, folder **installer/**. Yang sudah memakai v0.5.3 tidak perlu install ulang; update ini masuk otomatis.

## Yang baru di v0.5.3: update otomatis

**Ini install manual terakhir.** Install v0.5.3 di PC server dan di image CCBoot (client). Setelah itu perbaikan berikutnya masuk sendiri tanpa zip.

### Cara kerjanya
1. Setiap ada perbaikan, paket update dikirim ke repo GitHub privat **sultanrp/rapsbilling-update**. Paket diberi tanda tangan digital; paket palsu atau rusak selalu ditolak.
2. **PC server** mengecek repo tiap 30 menit. Bila ada versi baru, paket diunduh, lalu muncul pemberitahuan dan hitung mundur 1 menit sebelum server restart (bisa **Tunda 1 jam** atau **Pasang sekarang** di Pengaturan > Update). Restart sekitar 5-10 detik; sesi yang berjalan tetap aman.
3. **PC client** mengambil update dari PC server lewat LAN saat menyala dan tiap 30 menit, lalu restart sendiri hanya saat PC tidak dipakai (layar kunci, tanpa sesi, tanpa mode admin). Di CCBoot, PC yang reboot kembali ke versi di image lalu mengambil update lagi dalam beberapa detik setelah tersambung. Image tidak wajib diperbarui; sesekali boleh diperbarui dengan installer terbaru.
4. Kalau versi baru gagal jalan 3 kali, aplikasi otomatis kembali ke versi bawaan installer.

### Yang perlu disiapkan sekali (di PC server)
1. Buat token GitHub baca-saja: GitHub > **Settings > Developer settings > Personal access tokens > Fine-grained tokens > Generate new token**.
   - Repository access: **Only select repositories** > rapsbilling-update.
   - Permissions > Repository permissions > **Contents: Read-only**.
   - Expiration: pilih selama mungkin (kalau token kedaluwarsa, update berhenti sampai token baru diisi).
2. Di dashboard: **Pengaturan > Update**, tempel token di **Token GitHub (baca-saja)**, klik **Simpan**, lalu klik **Cek update**.
3. Pastikan PC server terhubung ke internet.

Catatan: update hanya mengganti isi aplikasi (app.asar). Perubahan pada watchdog client, RapsInput.exe, TigerVNC, atau installer tetap butuh install ulang; bila itu terjadi akan diberi tahu.

## Yang baru di v0.5.2

**Install ulang server dan client v0.5.2** (data lama tetap aman).

- **Panel client baru, mirip Cyberindo.** Panel kecil di kanan atas: Total waktu, Waktu dipakai, Sisa waktu, lalu 4 tombol besar: Chat, Ganti password, Logout, Kunci PC.
- **Ganti password** langsung dari panel (khusus member yang sedang login).
- **Tombol – dan × menyembunyikan panel ke tray** (ikon RapsBilling di pojok kanan bawah taskbar). Klik ikon itu untuk menampilkan lagi. Panel muncul sendiri saat waktu hampir habis.
- **Fitur QR unit dihapus.**
- **Mulai sesi PS** tidak lagi menampilkan pilihan "Sudah dibayar lewat QRIS ESB" (sama seperti PC, sesi dianggap lunas). Kalau ternyata belum bayar, pakai "Tandai belum bayar" di menu klik kanan.
- **TV Off sekarang sama dengan tombol power di remote.** Sebelumnya Off mengirim perintah SLEEP yang di TV Xiaomi membuat TV tidak bisa dinyalakan lagi, bahkan pakai remote. Kalau TV sudah mati, Off tidak menekan apa-apa. Pilihan lama tetap ada sebagai "Sleep paksa (kode 223)".
- **TV On lebih kuat:** kalau ADB TV tidak menjawab (jaringan TV mati saat standby), aplikasi mengirim **Wake-on-LAN** lalu menunggu TV tersambung lagi (bisa sampai 45 detik). MAC TV dicatat otomatis saat ADB terhubung, atau isi manual di kolom **MAC (Wake-on-LAN)** di Perangkat > TV PlayStation. Di TV aktifkan *Wake on LAN / Wake on Wi-Fi* atau *Quick start / Network standby* bila ada. Kalau TV tidak bangun dengan WAKEUP, aplikasi menekan tombol power.
- **TV mati otomatis bila tidak ada billing.** Dicek tiap 30 detik: TV PS yang menyala padahal unitnya tidak punya sesi (termasuk sesi dijeda dianggap ada sesi) langsung dimatikan. Setelah operator menekan **On** manual, TV dibiarkan menyala 5 menit dulu untuk dites. Bisa dimatikan lewat centang **Matikan TV otomatis bila tidak ada billing** di Perangkat > TV PlayStation.
- **Login mode admin di PC client:** di layar login member ketik ID **admin** dan password **gratisjur**. PC terbuka mode admin (tanpa waktu, tanpa tagihan, Windows tidak dikunci). ID dan password ini bisa diganti di Pengaturan > Umum > **Login mode admin di PC client**. Segera ganti bila password ini sudah tersebar ke pelanggan.
- **Password member warnet boleh 1 karakter** (huruf atau angka), saat buat member, reset, maupun ganti password dari PC.
- **Login di PC client baru muncul setelah benar-benar terhubung ke server.** Saat PC baru menyala, client menampilkan layar "Menghubungkan ke server billing…" (PC tetap terkunci). Begitu tersambung dan PC terdaftar, form login muncul otomatis. Kalau PC belum terdaftar, layar menampilkan IP PC dan meminta hubungi operator. Ctrl+Alt+Shift+Q untuk teknisi tetap bisa dipakai.
- **Chat: tombol Unduh** di bawah setiap gambar. Di dashboard, gambar diunduh seperti biasa. Di PC client, gambar disimpan ke folder **Downloads** user Windows dan lokasinya ditampilkan.

## Yang baru di v0.5.1

- **Remote VNC diperbaiki.** Server VNC sekarang dijalankan client billing di sesi Windows yang sedang login (bukan layanan Windows yang di Windows 10/11 sering macet di "Menghubungkan"). Client menyalakan ulang VNC otomatis bila tertutup. Sebelum membuka viewer, dashboard mengecek VNC dulu; bila gagal muncul penyebabnya (port tertutup, diblok firewall, password belum terisi) dan tombol ke *Lihat layar langsung*. **Install ulang client v0.5.1** di PC client (server billing harus menyala saat install).
- **Lihat layar** sekarang diperbarui terus selama jendelanya terbuka (centang *Perbarui otomatis*).
- **Lihat layar langsung (tanpa VNC)** lebih lancar: frame dibaca langsung dari layar (sebelumnya Windows memperlambat jendela tersembunyi jadi sekitar 1 fps). Kualitas dinaikkan: Hemat 1280 px, Normal 1600 px, Tajam 1920 px.
- **Restart/Shutdown PC yang sedang dipakai** bisa, dengan konfirmasi. Sesi tidak dihentikan otomatis dan tidak memicu alarm "client terputus".
- **Menu Booking dihilangkan** dari tampilan.
- **Chat bisa kirim gambar** dua arah: tombol gambar atau Ctrl+V (tempel) di kotak pesan, di dashboard maupun di PC client. Gambar dikecilkan otomatis, klik gambar untuk memperbesar. Pelanggan dibatasi 1 gambar per 5 detik.
- **Top up member**: pilihan Deposit Rp dihilangkan (hanya top up jam). Top up **Manual**: harga terhitung otomatis dari kombinasi paket top up termurah, sisa menit dihitung dari harga paket terkecil per menit, dibulatkan Rp 100. Harga tetap bisa diubah.
- **Jendela timer di PC client** bisa diperkecil (tombol – atau ×) menjadi bar kecil berisi sisa waktu. Klik dua kali bar atau tombol kotak untuk membuka lagi. Saat waktu hampir habis, jendela terbuka sendiri.
- **Tambah unit PS** langsung dari Kelola > Perangkat > TV PlayStation (tombol *Tambah unit PS*).
- **Mulai sesi PC**: tidak ada lagi pilihan "Sudah dibayar lewat QRIS ESB" (dianggap lunas), "Mulai dengan persiapan", dan **Open play** (Open play hanya untuk PS). PS tidak berubah.
- **Mulai mode admin dari dashboard** (untuk direksi): klik kanan PC > *Mulai mode admin*, isi nama pemakai. PC langsung terbuka tanpa batas waktu dan tanpa tagihan, Windows tidak dikunci. Akhiri dengan klik kanan > *Akhiri mode admin* (atau Logout di PC). Admin selalu boleh; operator hanya bila dicentang di Pengaturan > Aturan team. Tercatat di Log.

## Yang baru di v0.5.0

- **Peran staff** (Kelola > Pengaturan > Staff):
  - **Admin**: dashboard RapsBilling Server dengan semua menu tanpa kecuali. Juga bisa membuka PC client (lihat di bawah). Akun bawaan: `admin` / `admin123` (wajib ganti password saat login pertama).
  - **Operator**: menu harian, dibatasi Aturan team.
  - **Admin PC** (baru): akun untuk teknisi / admin billing warnet. Tidak bisa membuka dashboard, hanya untuk login di PC client.
- **Mode admin di PC client.** Di layar kunci PC client, ketik username + password akun Admin PC (atau akun Admin) di kotak login member:
  - PC terbuka **tanpa batas waktu dan tanpa tagihan** (tidak membuat sesi).
  - Kunci Windows dibuka: Task Manager, CMD, Run, Sign out, Lock, regedit, dan aplikasi yang diblokir bisa dipakai.
  - Jendela kecil di kanan atas menampilkan *Mode admin* dan tombol **Logout**. Logout = PC terkunci lagi dan kunci Windows aktif lagi.
  - Di dashboard, petak PC berwarna oranye *Mode admin* dengan nama admin. Operator bisa klik kanan > **Akhiri mode admin**.
  - Mode admin otomatis berakhir bila PC restart / client terputus, atau bila operator memulai sesi di PC itu. Saat PC sedang dipakai sesi, mode admin tidak bisa dibuka.
  - Password salah dibatasi seperti login member, dan semua masuk/keluar mode admin tercatat di Log.
  - Akun Admin PC juga bisa menutup client (Ctrl+Alt+Shift+Q) dan meng-uninstall client.
- **Perbaikan error "restricted" saat uninstall**: setelah client ditutup resmi (Ctrl+Alt+Shift+Q) atau masuk mode admin, Windows Explorer langsung diberi tahu kunci sudah dibuka, jadi `uninstall.exe` bisa dibuka dengan klik dua kali tanpa sign out.
- Mulai versi ini yang dikirim hanya **Versi 1 (Lokal)**. Versi Cloud menyusul.

## Yang baru di v0.4.9

- **Celah uninstall client ditutup.** Uninstall client sekarang wajib password admin (akun admin RapsBilling Server atau password admin client di Perangkat > Aturan PC client). Password dicek ke server billing, jadi server harus menyala. Selain itu:
  - Client tidak muncul di Apps / Programs and Features, jadi pelanggan tidak bisa uninstall dari Settings.
  - Selama client berjalan, `uninstall.exe` langsung ditutup paksa dan diblok lewat kebijakan Windows.
  - Uninstall diam-diam (`/S`) ditolak.
  - Password salah dibatasi 5 kali per 5 menit per PC, dan operator langsung dapat peringatan di dashboard.
  - Cara teknisi uninstall: tutup client (Ctrl+Alt+Shift+Q + password admin), jalankan `C:\RapsBilling\Client\uninstall.exe` (atau folder install yang dipilih), isi password admin.
- **Alarm client terputus saat sesi berjalan.** Kalau client di PC yang sedang dipakai mati / ditutup paksa / di-uninstall / kabel LAN dicabut dan tidak tersambung lagi dalam 15 detik, dashboard menampilkan peringatan merah dan tercatat di Log. Waktu sesi tetap berjalan di server, jadi pelanggan tetap ditagih.
- **Notifikasi hilang sendiri maksimal 3 detik**, di dashboard operator dan di layar PC client.
- **Hapus member yang masih punya saldo** (termasuk member nonaktif): sekarang bisa, setelah konfirmasi yang menampilkan sisa deposit/jam. Member masuk Trash 30 hari, saldo ikut kembali bila dipulihkan. Jumlah saldo yang ikut terhapus tercatat di Log.
- **Remote VNC (alur seperti VNC Viewer).** Klik kanan PC > *Remote VNC (kontrol PC)* membuka layar PC client di dashboard, lengkap dengan mouse dan keyboard, tombol Ctrl+Alt+Del, kombinasi tombol, kualitas Hemat/Normal/Tajam, layar penuh, dan mode *Lihat saja*.
  - Server VNC yang dipakai: **TigerVNC 1.16.2** (gratis, GPL, sumber resmi tigervnc.org / SourceForge). File ada di folder `vnc` di folder client dan dipasang otomatis oleh installer client sebagai layanan Windows *WinVNC4* (jalan sejak Windows menyala, juga di layar kunci billing). Port 5900 dibuka di firewall.
  - Password VNC dibuat otomatis oleh server billing dan diambil installer client dari server, jadi tidak perlu diketik. **Server billing harus menyala saat client diinstall**; kalau belum, password diisi otomatis saat client pertama kali tersambung (perlu hak Administrator).
  - VNC di PC client hanya menerima sambungan dari IP PC operator (server billing). PC lain dan HP pelanggan ditolak.
  - Tampilan lama tetap ada di menu *Lihat layar langsung (tanpa VNC)* sebagai cadangan.
  - Untuk CCBoot: install client di mode Super User seperti biasa, lalu simpan image. Layanan VNC ikut tersimpan di image.

## Yang baru di v0.4.8

- **Denah PC/PS** (Komputer & PS > tombol *Denah*): tampilan unit sesuai posisi meja di cabang. Admin klik *Atur denah*, lalu geser PC/PS ke kotak (geser ke unit lain = tukar posisi, geser ke area atas = keluarkan dari denah). *Isi otomatis* menaruh semua unit yang belum ada di denah. *Label* untuk penanda seperti Kasir, Pintu, Toilet, Ruang VIP. Klik, klik dua kali, dan klik kanan di denah sama seperti di tampilan petak. Pilihan tampilan (Petak/Denah) diingat di PC operator.
- **Member ganti password sendiri** di layar kunci PC client: tab *Ganti password* (username, password lama, password baru 2 kali, minimal 4 karakter). Salah password lama dibatasi seperti login. Tercatat di Log. Lupa password tetap direset operator di menu Member.
- **Tampilan lebih simpel, fitur tetap**:
  - Menu atas: pekerjaan harian di depan (Ringkasan, Komputer & PS, Booking, Member, Chat, Transaksi, Laporan). Harga & Paket, Perangkat, Log, dan Pengaturan dikelompokkan di menu **Kelola** (kanan).
  - Komputer & PS: toolbar hanya Mulai, Tambah, Jeda, Stop (F2/F3/F4/F8 tetap), lalu **Aksi lain** yang berisi semua aksi unit (sama dengan klik kanan: pindah, pesan, layar, remote, restart, shutdown, TV, perbaikan, ubah, hapus).
  - Filter jenis (Komputer/PS) digabung ke pilihan kategori, lengkap dengan jumlah unit.

## Yang baru di v0.4.7

- **PC dikenali dari IP-nya**, bukan nama komputer. Nama komputer dan kode unit hanya label.
  - PC yang sudah ada di daftar unit tapi belum punya IP: IP-nya diisi otomatis saat client pertama kali tersambung (dicocokkan dari kode unit = nama komputer).
  - PC baru yang IP-nya belum terdaftar: langsung ditambahkan otomatis (kode = nama komputer bila belum dipakai, kalau sudah dipakai `PC-<angka terakhir IP>`).
  - Nama komputer berubah atau image CCBoot dipakai bersama: selama IP sama, tetap unit yang sama.
  - IP bisa dilihat/diubah di *Ubah unit* (klik kanan unit > Ubah unit, atau Pengaturan > Unit) dan di *Perangkat > PC client*. Satu IP hanya untuk satu unit.
  - Ubah kode, IP, hapus, atau pulihkan unit: layar PC client langsung ikut berubah tanpa restart.
  - Syarat: IP tiap PC client tetap (diatur di CCBoot per MAC). Client yang berjalan di PC server sendiri (127.0.0.1) tetap dikenali dari kode unit.
- **Menu klik kanan** di petak PC dan kartu PS (Komputer & PS): mulai cepat sesuai tarif, tambah waktu, jeda/lanjut, pindah, biaya lain, tandai lunas/belum bayar, stop, batal sesi, pesan, lihat layar, remote, restart, shutdown, TV on/off/home/tes, perbaikan, detail, ubah unit, dan **hapus unit** (admin; unit yang sedang dipakai harus di-stop dulu; masuk Trash 30 hari, PC yang dihapus tidak ditambahkan otomatis lagi selama masih di Trash). Tutup dengan Esc atau klik di luar menu.
- **Remote layar jauh lebih lancar**: gambar dikirim biner dan hanya 1-2 gambar di perjalanan (tidak menumpuk di antrean yang sebelumnya bikin layar tertinggal berdetik-detik). Normal 15 fps, Tajam 20 fps, Hemat 8 fps.
- **Kontrol mouse & keyboard langsung aktif** saat jendela remote dibuka (centang bisa dilepas untuk lihat saja). Jika Windows menolak input (misalnya aplikasi di depan berjalan sebagai Administrator, antivirus memblokir RapsInput.exe, atau .NET Framework 4 tidak ada), pesan penyebabnya tampil di jendela remote.

## Yang baru di v0.4.6

- **PC client otomatis ditambahkan ke server**: saat aplikasi client dijalankan di PC baru, server langsung membuat unitnya (kode = nama komputer dari CCBoot, atau Kode unit yang diisi saat install) dan layar client langsung siap dipakai. Masuk ke kategori PC pertama, atau kategori yang dipilih di *Perangkat > Aturan PC client > Kategori untuk PC otomatis*. Pindahkan ke kategori lain (misal VIP) di *Harga & Paket > Atur unit*. Fitur ini bisa dimatikan di tempat yang sama. Unit yang sengaja dihapus (masih di Trash) tidak ditambahkan lagi; pulihkan dari Trash jika perlu. Tercatat di Log sebagai *PC client ditambahkan otomatis*.
- **Kode unit lebih toleran**: huruf besar/kecil, spasi, dan garis bawah dianggap sama. Contoh `PC 01`, `pc_01`, dan `PC-01` adalah unit yang sama, sehingga client dengan kode `PC 01` langsung cocok dengan unit `PC-01`.
- **PC belum terdaftar terlihat di server**: PC client yang tersambung tapi kodenya belum ada di daftar unit muncul di *Perangkat > PC client* (dan peringatan di Komputer & PS), dengan tombol **Daftarkan** satu klik.
- Setelah unit didaftarkan, diubah kodenya, atau dihapus, layar PC client langsung ikut berubah tanpa restart client.

## Yang baru di v0.4.5 (menu General DragonPlay)

- **Pengaturan > Umum**:
  - **Profil cabang**: nama, alamat, no. WhatsApp cabang, dan logo (PNG/JPG maks 300 KB). Logo dan alamat tampil di struk dan halaman QR unit.
  - **Aplikasi server**: password untuk *Matikan server* dari ikon tray. Tanpa password ini, server dimatikan dengan password akun admin. Percobaan salah 5 kali dalam 5 menit dikunci sementara. Windows shutdown tetap berjalan normal.
  - **Struk**: 2 baris pesan di bawah struk (maks 20 karakter per baris), lebar kertas 58/80 mm, pilih printer struk, cetak otomatis, dan tombol *Cetak contoh*. Struk berisi rincian sewa dan status Lunas/Belum bayar; pembayaran tetap lewat QRIS ESB. Tombol *Cetak struk* ada di dialog sesi selesai dan detail transaksi.
  - **Pesan booking (WhatsApp)**: template pesan (maks 250 karakter) dengan kode {nama} {kode} {unit} {kategori} {tanggal} {jam} {durasi} {status} {cabang} {alamat} {wa}. Tombol **WA** di menu Booking membuka WhatsApp ke nomor pelanggan dengan pesan terisi, operator tinggal kirim.
- **Pengaturan > Aturan team & transaksi** (admin selalu boleh):
  - Operator boleh/tidak menjeda sesi.
  - Operator boleh/tidak membatalkan booking atau menandai tidak datang (antrian tetap bisa dihapus).
  - Operator boleh/tidak **input manual** sewa yang lupa di-start (menu Transaksi > Input manual): pilih unit, durasi/paket, jam mulai, tambahan waktu, alasan wajib. Operator hanya untuk hari operasional ini; sesi yang bentrok dengan sesi lain di unit yang sama ditolak. Tercatat di Log.
  - Sembunyikan omzet dan grafik performa di Ringkasan untuk operator.
  - Batas rentang filter laporan untuk operator (sekian hari ke belakang).
- **Riwayat aplikasi** di menu Log: aplikasi server dibuka (nama PC, versi), dimatikan, dan percobaan password salah.

Tidak dibuat (sesuai keputusan): lisensi & perpanjangan, Simpan Waktu ke Member Card, poin member, stock opname, restock produk, WhatsApp otomatis lewat Fonnte *[Perlu konfirmasi jika ingin dipakai: butuh akun Fonnte]*, ADB Controller tablet, kontrol IR/Relay. Refund transaksi menunggu jawaban: dicatat di RapsBilling atau cukup di ESB *[Perlu konfirmasi]*.

## Yang baru di v0.4.4 (fitur dari panel DragonPlay)

- **Ringkasan > Performa**: pendapatan hari ini dibanding kemarin, bulan ini dibanding bulan lalu (periode yang sama), jam main, utilisasi unit, 3 unit terlaris bulan ini, dan grafik 7 hari.
- **Nomor invoice**: setiap sesi dan top up dapat nomor `INV-YYMMDD-0001` (urut per hari). Data lama ikut diberi nomor saat pertama dibuka.
- **Laporan > Arus kas**: daftar uang masuk per transaksi (sewa, tambah waktu, biaya lain, top up, voucher) dan potongan promo sebagai keluar, dengan saldo berjalan, status bayar, dan staff. Bisa disalin, CSV, Excel, PDF, dan cetak. Uang tetap dibayar lewat ESB; laporan ini untuk dicocokkan dengan ESB.
- **Booking**:
  - Tampilan Tabel, Timeline per unit (bar booking dan sesi berjalan), dan Antrian walk-in.
  - Status bayar booking: belum bayar, DP (isi nominal), atau lunas. Hanya catatan; uangnya lewat ESB.
  - Booking yang bentrok di unit yang sama ditolak. Admin bisa mengatur kelipatan jam booking (Pengaturan > Aturan transaksi).
  - Antrian: pelanggan masuk antrian per kategori, tombol Panggil memilih unit kosong lalu membuka dialog mulai.
- **Promo** (Harga & Paket > Promo, admin): diskon persen atau nominal, bisa dibatasi kategori, hari, jam, tanggal berlaku, dan minimal lama main. Dipilih operator saat mulai sesi durasi/paket.
- **Trash** (Pengaturan > Trash, admin): member, unit, dan kategori yang dihapus disimpan 30 hari dan bisa dipulihkan atau dihapus permanen.
- **Mulai dengan persiapan**: di dialog mulai (durasi atau open play) centang *Mulai dengan persiapan* dan isi menitnya. Unit langsung terpakai dengan status **Persiapan**, waktu main dan tagihan baru jalan setelah persiapan selesai. Isian awal menit bisa diatur admin di Aturan transaksi.
- **QR per unit** (Perangkat > QR unit, admin): cetak stiker QR untuk setiap PC/PS. Pelanggan scan untuk melihat status dan sisa waktu, daftar harga, dan tombol panggil operator / minta tambah waktu / stik bermasalah / pesan makanan. Panggilan muncul sebagai peringatan di dashboard (maksimal 1 per menit per unit) dan tercatat di Log.
  - HP pelanggan harus bisa membuka alamat server: tersambung ke Wi-Fi cabang yang satu jaringan dengan PC operator, atau isi alamat online di pengaturan QR. *[Perlu konfirmasi: Wi-Fi pelanggan satu jaringan dengan PC operator atau tidak]*
  - Halaman QR mati secara bawaan. Centang *Aktifkan halaman QR* sebelum stiker dipasang. Tombol *Buat ulang* membuat QR lama tidak berlaku.
- **TV PS: terakhir terhubung** di Perangkat > TV PlayStation.
- Perbaikan: pengaturan yang ditolak (contoh isian salah) tidak lagi mengubah sebagian pengaturan lain.

Tidak dibuat (sesuai keputusan): penjualan F&B, produk, stok, stock opname, poin member, metode bayar (semua lewat ESB Core). Belum dibuat karena menunggu screenshot/konfirmasi: Stick Health, Summary Report, General, Tenant Information, Pengeluaran/Refund, video persiapan di TV, Rentals Simulator.

## Yang baru di v0.4.3

- **Dua versi aplikasi**:
  - **Versi 1 (lokal)**: seperti sebelumnya, satu server per cabang, tanpa internet.
  - **Versi 2 (siap cloud)**: sama persis dengan Versi 1, ditambah kartu **Server pusat (cloud)** di Pengaturan > API & Website. Cabang mengirim status unit (realtime), sesi dan top up, serta daftar member (tanpa password) ke server pusat. Billing cabang tetap jalan walau internet putus; data dikirim lagi saat tersambung.
  - Server pusat (`RapsBillingCloud-server-0.4.3.zip`) dipasang tim IT di hosting. Isinya: halaman status semua cabang untuk website customer (PC/PS kosong dan countdown), dan API untuk tim IT. Cara pasang ada di `README.md` di dalam zip.
- **Jenis akun member**: setiap member terikat ke satu kategori (contoh PC Reguler atau PC VIP), wajib dipilih saat membuat member.
  - Akun Reguler tidak bisa login di PC VIP dan sebaliknya; client menampilkan pesan untuk pindah ke PC yang sesuai.
  - Top up jam hanya untuk kategori akun itu. Ganti jenis akun hanya oleh admin, saat member tidak bermain dan tidak punya sisa jam di kategori lain.
  - Member lama otomatis diberi jenis akun sesuai kategori jam terbanyaknya. Cek di menu Member.
- **API & Website** (Pengaturan, admin): status publik `/public/status` dan realtime `/public/events` (tanpa data pelanggan), kunci API tim IT untuk `/v1/...` (hanya baca). Contoh halaman status: `http://IP-PC-operator:8080/status.html`.
- **Anti ubah jam di client**: sisa waktu di PC client dihitung dari jam server dan penghitung internal, jadi mengubah jam Windows client tidak menambah waktu.

## Yang baru di v0.4.2

- **Pulihkan backup** (Pengaturan > Backup, admin saja): pilih file backup harian, isi ulang password admin, lalu semua data kembali ke isi file itu.
  - Data sekarang disimpan dulu sebagai `pre-restore-....json` di folder `data\backup`, jadi pemulihan bisa dibatalkan dengan memulihkan file itu.
  - Hanya bisa jika tidak ada sesi berjalan. Setelah pulih semua staff harus login ulang.
  - File unduhan (.json) bisa dipulihkan dengan menyalinnya ke folder `data\backup` lebih dulu.
- **Remote PC client (ala VNC)**: tombol **Remote** di menu Komputer & PS (panel kanan, toolbar, dan detail unit) dan di Perangkat > PC client.
  - Layar PC tampil langsung di dashboard. Pilih kualitas Hemat, Normal, atau Tajam.
  - Centang **Kontrol mouse & keyboard** untuk mengendalikan PC. Menu **Tombol…** berisi Win, Alt+Tab, Alt+F4, Ctrl+Esc, Win+D, Ctrl+C, Ctrl+V. **Layar penuh** untuk tampilan besar.
  - Tidak perlu memasang VNC terpisah: penangkap layar ada di client, penggerak mouse/keyboard memakai `RapsInput.exe` kecil yang ikut terpasang.
  - Hanya staff yang login yang bisa membuka remote. Buka, kontrol, dan tutup remote tercatat di Log (siapa dan berapa lama).
  - Batasan: Ctrl+Alt+Del tidak bisa dikirim (dikunci Windows), dan jendela yang berjalan sebagai Administrator tidak bisa dikendalikan jika client tidak berjalan sebagai Administrator.
- Menu Klien Cyberindo yang belum ada kini ada di **Perangkat > Aturan PC client** (admin):
  - **Website yang diblokir**: satu domain per baris (www ikut diblokir). Ditulis ke file hosts PC client, jadi client perlu jalan sebagai Administrator (biasanya begitu di CCBoot). Dihapus lagi saat teknisi menutup client.
  - **Akses client yang diizinkan**: IP atau awalan IP (contoh `192.168.1.`). Bila diisi, perangkat dari IP lain tidak bisa terhubung sebagai client; penolakan tercatat di Log.
  - **Password admin client**: password khusus teknisi untuk menutup client (Ctrl+Alt+Shift+Q), terpisah dari akun admin dashboard.
  - **Tampilkan daftar harga** di layar kunci dan **tampilkan nama/saldo member** di jendela timer bisa dimatikan.
- **Biaya lain di sesi** (ala Biaya Servis Cyberindo): tombol **Biaya lain** pada unit yang sedang dipakai, misalnya cetak atau sewa headset. Masuk ke tagihan sesi dan laporan, bisa ditandai belum dibayar.
- Kolom **Versi** client di Perangkat > PC client, untuk mengecek PC mana yang belum memakai image CCBoot terbaru.
- Dilepas sesuai arahan: poin member, pindah saldo antar member, update client otomatis (cukup lewat CCBoot), dan penjualan F&B.

## Yang baru di v0.4.1

- **Happy Hour** per kategori (menu Harga & Paket): diskon persen di hari dan jam tertentu. Harga dikunci saat sesi mulai.
- **Voucher warnet** (menu Member > Voucher):
  - buat banyak kode sekaligus dari paket Top up member, lalu langsung dicetak;
  - pelanggan memasukkan kode di tab **Voucher** layar PC;
  - sisa waktu tersimpan, bisa diberi masa berlaku, dan bisa dinonaktifkan (admin);
  - penjualan voucher tercatat sebagai top up.
- **Import member Cyberindo / CSV** (admin, menu Member):
  - mengimpor username, nama, password (teks atau hash MD5/SHA1 Cyberindo), grup Reguler/VIP, sisa saldo Rp, dan sisa menit;
  - dicatat sebagai koreksi saldo, bukan pemasukan;
  - database CyberIndo Pro terenkripsi, jadi daftar member perlu diekspor dulu ke CSV.
- **Pindah unit ke kategori lain** (misalnya PS4 ke PS5) untuk sesi paket durasi/paket jam, dengan biaya selisih opsional.
- **Jam member habis lanjut otomatis memakai deposit Rp**, jadi PC tidak terkunci di tengah main.
- **Pesan cepat di chat client** ("Panggil operator", "Mau tambah waktu", dll). Pesan masuk berbunyi di operator; klik notifikasinya untuk membuka chat.
- **Perbaikan bug**: tagihan per menit bisa lebih Rp 1 (contoh 60 menit x Rp 8.000/jam tertagih Rp 8.001). Sekarang tepat.
- **Keamanan** (lihat bagian 5).

## Yang baru di v0.4

- Menu baru **Harga & Paket**: harga diatur sendiri per kategori dan bisa diubah kapan saja.
- **Member warnet dengan jam**: member top up jam per kategori. Sisa jam tersimpan di database dan bisa dipakai di kunjungan berikutnya.
- PS tanpa member: langsung main dengan paket (1 jam, 3 jam, dll).
- Fitur operator:
  - mulai cepat dengan satu klik;
  - durasi bebas;
  - status **Belum bayar** / **Lunas**;
  - **Batal sesi**;
  - shortcut keyboard;
  - suara saat waktu habis;
  - tombol **Salin WA** untuk laporan grup.
- Client **mencari server otomatis**. Installer client meminta IP operator, jadi tidak perlu mengedit config.json.

---

## 1. Pasang server di PC operator

1. Jalankan **RapsBillingServer-Setup-0.7.5-lokal.exe (atau -cloud.exe)** di PC operator.
2. Di halaman port, biarkan 8080 kecuali port itu sudah dipakai aplikasi lain.
3. Installer otomatis:
   - memasang ke `C:\RapsBilling\Server`;
   - membuka firewall (TCP port server dan UDP 47130 untuk pencarian otomatis);
   - membuat shortcut di Desktop dan Start Menu.
4. Buka **Raps Billing Server**. Login awal: **admin / admin123**. Langsung ganti password di **Pengaturan > Akun saya**.
5. Buat IP PC operator statis (cek dengan `ipconfig`).

Perilaku aplikasi server:
- Tombol X hanya menyembunyikan jendela ke **tray** (ikon biru "R"). Server tetap jalan. Klik ikon tray untuk membuka lagi.
- Server otomatis jalan saat Windows login. Bisa dimatikan dari menu tray "Jalankan saat Windows mulai".
- Untuk benar-benar mematikan: klik kanan ikon tray > **Matikan server**.
- Data tersimpan di `C:\RapsBilling\Server\data`, dengan backup harian di `data\backup`.
  - Uninstall **tidak** menghapus folder data.
  - Memasang versi baru di atas versi lama juga aman: data, harga, dan member tetap ada.
- **Upgrade dari v0.3:** kategori lama tetap dipakai, lalu dilengkapi otomatis. Klik **Kategori standar** di menu Harga & Paket untuk menambah kategori Plus/VVIP yang belum ada.

Tanpa installer: salin folder `RapsBillingServer` dari zip portable, jalankan `buka-firewall.bat` sebagai administrator sekali, lalu buka `RapsBillingServer.exe`.

### Kontrol TV PS (opsional)

ADB sudah bawaan (tidak perlu Platform-Tools atau adb.exe), lewat jaringan port 5555.

1. Di TV: aktifkan Developer options dan *USB debugging* / *Network debugging* (ADB jaringan, port 5555), lalu beri IP statis.
2. Di menu **Perangkat > TV PlayStation**:
   - isi IP TV di baris unit PS, klik **Simpan**, lalu klik **Tes**;
   - di TV muncul pop-up *Allow debugging*: centang *Always allow*, pilih *Allow*;
   - klik **Tes** sekali lagi.
3. Klik **On** dan **Off** untuk memastikan TV merespons.

Catatan ADB bawaan:
- Kunci izinnya ada di `data\adbkey.pem`. Jangan dihapus. Kalau hilang, pop-up izin muncul lagi di setiap TV.
- *Wireless debugging* dengan kode pairing (Android 11 ke atas) belum didukung.
- Matikan dulu DragonPlay ADB Controller untuk TV yang sedang diuji.

---

## 2. Pasang client di PC warnet (CCBoot)

1. Di server CCBoot, masuk mode **Super User** untuk satu PC client.
2. Jalankan **RapsBillingClient-Setup-0.7.5.exe**.
3. Di halaman **Alamat server billing**, isi IP PC operator (contoh `192.168.1.10`) dan port (8080).
   - Jika IP dikosongkan, client mencari server sendiri di jaringan lewat UDP 47130.
   - Jika IP yang diisi salah atau berubah, client juga otomatis mencari server setelah beberapa kali gagal terhubung.
4. Di halaman **Pengaturan client**:
   - biarkan **Kode unit** kosong, supaya client memakai **nama komputer** yang diberikan CCBoot per PC (PC-01, PC-02, dst);
   - biarkan centang **Kunci keamanan Windows** dan **Jalankan otomatis**.
5. Selesai. Simpan perubahan image di CCBoot seperti biasa. Semua PC yang boot dari image itu akan punya client.
6. Di dashboard **Pengaturan > Unit**, daftarkan setiap PC dengan **Kode unit = nama komputer** client. Tombol **Tambah banyak** bisa membuat PC-01 sampai PC-28 sekaligus. Kategori bisa diatur nanti dari **Harga & Paket > Atur unit**.

Pemasangan tanpa tampilan (untuk teknisi): `RapsBillingClient-Setup-0.7.5.exe /S /IP=192.168.1.10 /PORT=8080`. Opsi lain: `/UNIT=PC-01`, `/NOLOCK`, `/NOAUTOSTART`.

Menutup client (untuk teknisi): tekan **Ctrl+Alt+Shift+Q** di layar kunci, lalu masukkan password admin dashboard.

### Penguncian Windows di client

Selama client jalan:
- **Task Manager diblokir**, termasuk lewat Ctrl+Shift+Esc, klik kanan taskbar, dan Ctrl+Alt+Del.
  - Jika tetap terbuka, client langsung menutupnya.
  - Hal yang sama berlaku untuk Process Explorer, Process Hacker, System Informer, dan aplikasi di daftar "Aplikasi yang tidak diizinkan".
- **Menu di layar Ctrl+Alt+Del dikosongkan**, jadi pelanggan hanya bisa menekan Cancel. Layar Ctrl+Alt+Del sendiri tidak bisa dicegah muncul oleh aplikasi apa pun (termasuk Cyberindo).

Jika perlu Task Manager saat client tertutup paksa, jalankan `C:\RapsBilling\Client\buka-kunci-windows.bat`.

Selama uji coba, jangan jalankan Cyberindo dan client ini bersamaan di PC yang sama.

---

## 3. Harga & Paket (menu baru)

Semua harga diatur di menu **Harga & Paket**. Harga hanya bisa diubah oleh akun admin, dan setiap perubahan dicatat di tab **Riwayat harga** (siapa, kapan, dari berapa ke berapa).

Kategori bawaan:

| Kategori | Jenis | Harga bawaan |
| --- | --- | --- |
| PC Reguler | Warnet | Dari pricelist Rapsstation (1j, 2j, 3j, 5j, 10j, Paket Pagi/Malam/Zombie) |
| PC VIP | Warnet | Dari pricelist Rapsstation |
| PS4 Reguler | PS | 30 mnt dan 1 jam dari pricelist |
| PS5 Reguler | PS | 30 mnt dan 1 jam dari pricelist |
| PS4 Reguler Plus | PS | Kosong *[Perlu konfirmasi]* |
| PS5 Reguler Plus | PS | Kosong *[Perlu konfirmasi]* |
| PS5 VVIP | PS | Kosong *[Perlu konfirmasi]* |

Kategori yang belum ada harganya diberi tanda **Belum ada harga** dan tidak bisa dipakai memulai sesi sampai harganya diisi.

Isi setiap kategori:
- **Paket durasi**:
  - durasi, nama, dan harga, dengan hitungan harga per jam sebagai pembanding;
  - **Tombol cepat** menampilkan paket itu sebagai tombol satu klik di kartu PS / panel operator;
  - **Aktif** menyembunyikan paket tanpa menghapusnya.
- **Open play**: tarif per jam untuk main tanpa batas waktu (ditagih saat Stop sesuai menit main). Jika kosong, dihitung dari harga paket 1 jam.
- **Paket jam**: contoh Paket Pagi 07:00-13:00. Hanya bisa dipilih di jam berlakunya.
- **Top up member** (khusus warnet): pilihan jam yang bisa dibeli member. Tombol **Salin dari paket durasi** mengisi otomatis.

Tombol lain:
- **Kategori**: tambah kategori baru;
- **Duplikat**: salin kategori, misalnya untuk membuat cabang dengan harga beda;
- **Hapus**;
- **Atur unit**: pindahkan PC/PS ke kategori ini;
- **Kategori standar**: tambah kategori bawaan yang belum ada.

Ada pengaman: perubahan yang belum disimpan akan ditanyakan sebelum pindah menu.

Tab **Daftar harga** menampilkan pricelist rapi yang bisa dicetak. Daftar harga yang sama juga tampil di layar kunci PC client.

Harga sesi yang sudah berjalan tidak ikut berubah. Sesi tetap dihitung dengan harga saat sesi dimulai.

---

## 4. Cara pakai harian

### Rental PS (tanpa member)
- Di menu **Komputer & PS**, kartu PS yang kosong menampilkan tombol paket cepat (misalnya 1 jam, 3 jam). Satu klik langsung memulai sesi dan menyalakan TV.
- Saat main, tombol cepat berubah menjadi **tambah waktu** (+30 mnt, +1 jam, dst).
- Kartu menampilkan warna kategori dan tanda **Belum bayar** jika belum ditandai lunas.

### Warnet
- **Paket langsung**: pilih PC, klik **Mulai** (atau F2), lalu pilih paket durasi, paket jam, open play, atau durasi bebas.
- **Member**:
  1. Buat member di menu **Member** atau langsung dari jendela Mulai (**Buat & top up**).
  2. **Top up jam** per kategori. Jam PC VIP hanya bisa dipakai di PC VIP, jam PC Reguler hanya di PC Reguler.
     - Selain jam, bisa juga top up **deposit Rp** yang dipotong sesuai tarif per menit.
  3. Member login sendiri di layar kunci PC client, atau operator memulai sesi dengan mode **Member**.
  4. Saat logout atau Stop, jam yang terpakai dipotong sesuai menit main. Sisanya tersimpan untuk kunjungan berikutnya.
  5. Member bisa top up saat sedang main. Waktunya langsung bertambah.
- Detail member menampilkan sisa jam per kategori, deposit, riwayat top up, dan riwayat sesi.
- **Koreksi** jam/saldo hanya untuk admin dan wajib alasan.

### Pembayaran
- Saat Mulai / Tambah waktu / Stop ada pilihan **Lunas** atau **Belum bayar**. Open play otomatis belum bayar sampai Stop.
- Kartu **Belum dibayar** di Ringkasan dan filter **Belum bayar** di Transaksi menampilkan semua yang belum lunas. Klik **Lunas** setelah pelanggan bayar QRIS.

### Batal sesi (salah input)
- Pilih unit > **Batal sesi** dan isi alasan. Waktu member dikembalikan, dan sesi tidak dihitung di pendapatan.
- Operator hanya bisa membatalkan dalam 5 menit pertama (bawaan, bisa diubah di **Pengaturan > Aturan transaksi**). Admin bisa kapan saja.
- Semua pembatalan tercatat di Log dan Laporan.

### Shortcut keyboard (menu Komputer & PS)

| Tombol | Fungsi |
| --- | --- |
| **F2** | Mulai |
| **F3** | Tambah waktu |
| **F4** | Jeda / Lanjut |
| **F8** | Stop |
| **Enter** | Detail / mulai |
| Panah | Pindah pilihan unit |

Di jendela dialog, **Enter** = simpan.

Saat waktu sebuah unit habis, server berbunyi dan muncul notifikasi yang tidak hilang sampai ditutup. Bunyi bisa dimatikan di **Pengaturan > Aturan transaksi**.

### Menu lain
- **Ringkasan**: unit dipakai, pendapatan, top up member hari ini, belum dibayar, sesi segera habis, booking berikutnya, rekap per shift.
- **Booking**: per tanggal, status Aktif / Sudah mulai / Dibatalkan / Tidak datang.
- **Chat**: percakapan per PC dan balasan cepat.
- **Transaksi**: semua sesi dengan filter, status pembayaran, sesi dibatalkan (dicoret), dan ekspor CSV.
- **Laporan**: per shift, per staff, per kategori, dan per unit, termasuk Top up, Total uang masuk, Jam member terpakai, Belum dibayar, dan Dibatalkan.
  - Tombol **Salin WA** menyalin ringkasan siap tempel ke grup WhatsApp. Baris FNB tetap diisi dari ESB.
- **Log**: semua aktivitas, termasuk perubahan harga dan pembatalan.
- **Perangkat**: TV PlayStation (IP, tes, on/off), PC client (status, pesan, layar, restart, shutdown), dan aturan PC client (peringatan waktu, shutdown idle, jadwal shutdown, aplikasi diblokir).
- **Pengaturan**: Umum, Shift, Unit, Staff, Aturan transaksi (pembulatan, minimal tagihan, durasi bebas untuk operator, batas waktu batal sesi, suara), Backup, Akun saya.

### Pelanggan (PC client)
- Layar kunci menampilkan daftar harga kategori PC itu dan login member.
- Saat main, ada timer di pojok kanan atas dan tombol **Chat**, **Kunci**, dan **Logout** (member). Member melihat sisa jam membernya.
- Peringatan muncul beberapa menit sebelum waktu habis.

---

## 5. Keamanan dan anti-curang

PC client (pelanggan):
- **Penjaga client:**
  - jika client ditutup paksa, client langsung jalan lagi dan PC terkunci kembali;
  - installer juga memasang penjaga terjadwal (Task Scheduler "RapsBillingClientGuard") yang mengecek tiap menit.
  - Setelah teknisi keluar resmi (Ctrl+Alt+Shift+Q + password admin), penjaga terjadwal diam selama 60 menit.
- **Alat yang bisa dipakai menutup client tidak bisa dibuka dari Explorer/Start:**
  - Run (Win+R), Command Prompt, taskkill, PowerShell, wmic, regedit, Resource Monitor, Process Explorer/Hacker;
  - file .bat launcher game tetap jalan.
- **Task Manager dan alat sejenis ditutup otomatis** jika terbuka.
- **Layar kunci tidak bisa diutak-atik:** DevTools, reload, dan menu dimatikan, dan link tidak bisa dibuka.
- **Batas tebak password:** password admin dan login member/voucher dari satu PC dibatasi 5 kali salah dalam 5 menit. Password admin yang salah langsung muncul sebagai peringatan berbunyi di operator.
- **Kode unit ganda:** dua PC dengan kode unit sama memunculkan peringatan.
- **Untuk teknisi:** `buka-kunci-windows.bat` membuka semua kunci di atas. Jalankan setelah client ditutup resmi.

Server dan operator:
- **Login dashboard:** dibatasi 5 kali salah per 5 menit per alamat IP, dan setiap login gagal tercatat di Log.
- **Staff dinonaktifkan** langsung keluar dari dashboard.
- **Jam Windows di PC server diubah:** muncul peringatan dan tercatat di Log.
- **Hak akses operator:**
  - operator hanya bisa membatalkan sesi dalam batas menit yang diatur admin;
  - harga, koreksi saldo, import, pengaturan, dan menonaktifkan voucher hanya untuk admin;
  - semua aksi tercatat di Log.
- **Celah yang masih ada:** file data di PC operator bisa diubah oleh orang yang punya akses Windows ke PC itu. Pakai akun Windows terbatas untuk operator, dan simpan salinan folder `data\backup` di luar PC.

## 6. Batasan prototipe

- Belum diuji di PC Windows sungguhan, CCBoot, atau TV. Installer juga belum dicoba dijalankan di Windows. Uji dulu di 1 PC operator, 1 PC client, dan 1 TV.
- Harga PS4/PS5 Reguler Plus dan PS5 VVIP belum diisi *[Perlu konfirmasi]*.
- Tombol Windows (Win key) belum diblokir. Saat layar terkunci, client otomatis kembali ke depan.
- Versi 2: member satu cabang **belum** bisa main di cabang lain. Saat ini server pusat menerima data dan status saja (hanya baca). Rancangan pinjam akun lintas cabang ada di README server pusat, perlu dikerjakan bersama tim IT.
- Versi 2: server pusat menyimpan data di file JSON; untuk jangka panjang tim IT disarankan memakai database. Hosting dan biayanya belum diputuskan *[Perlu konfirmasi]*.
- Belum ada integrasi ESB.
- Remote, installer, dan penggerak mouse/keyboard belum diuji di Windows asli. Daftar fitur ada di dokumen "Raps Billing: fitur yang belum ada dan usulan".
- Aplikasi belum ditandatangani digital:
  - perlu sertifikat code signing atas nama perusahaan dari penerbit sertifikat (biaya *[Perlu konfirmasi]*);
  - sampai saat itu, Windows SmartScreen memberi peringatan saat instalasi: pilih "More info" > "Run anyway";
  - peringatan hanya muncul di PC operator dan saat memasang di image CCBoot, pelanggan tidak melihatnya.

## 7. Untuk tim IT

Kode sumber ada di `RapsBilling-v0.4.8-source.zip`:
- `server/`:
  - Node.js + Express + WebSocket, dibungkus Electron (`desktop/main.js`);
  - `npm install`, lalu `npm start` (mode browser) atau `npm run start-desktop`;
  - `npm test` untuk semua uji otomatis, `npm run build` untuk membuat exe.
- `client/`: Electron. `npm install`, `npm start`, `npm run build`.
- `cloud/`: server pusat Versi 2 (lihat `cloud/README.md`). Edisi server cabang diatur file `server/src/edition.json` (`local` atau `cloud`) sebelum build.
- `installer/`: skrip NSIS. Build dengan `makensis -DVERSION=0.4.8 -DSRC=<folder hasil build> -DOUT=<file exe> client.nsi` (atau `server.nsi`).
- Pencarian server: client mengirim broadcast UDP `RAPSBILLING_DISCOVER` ke port 47130, dan server membalas port serta nama cabangnya.
