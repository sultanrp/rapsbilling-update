# rapsbilling-update

Paket update otomatis RapsBilling (server + client). Jangan diubah manual.

- `latest.json`: manifest versi terbaru (ditandatangani Ed25519).
- `releases/<versi>/server.asar`, `client.asar`: isi aplikasi.

PC server RapsBilling membaca repo ini dengan token GitHub baca-saja (Pengaturan > Update).
File yang diubah tanpa tanda tangan yang sah akan ditolak aplikasi.

## Installer (untuk pasang baru / install ulang)

Folder `installer/` berisi installer versi terbaru:
- `RapsBillingServer-Setup-<versi>-lokal.exe` untuk PC operator (server)
- `RapsBillingClient-Setup-<versi>.exe` untuk PC client (CCBoot superuser)
- `PANDUAN.md` panduan lengkap

Klik nama file lalu tombol **Download raw file** (ikon unduh) di kanan atas.
PC yang sudah memakai v0.5.3 ke atas tidak perlu install ulang; update masuk otomatis.
