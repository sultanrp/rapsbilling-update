# rapsbilling-update

Paket update otomatis RapsBilling (server + client). Jangan diubah manual.

- `latest.json`: manifest versi terbaru (ditandatangani Ed25519).
- `releases/<versi>/server.asar`, `client.asar`: isi aplikasi.

PC server RapsBilling membaca repo ini dengan token GitHub baca-saja (Pengaturan > Update).
File yang diubah tanpa tanda tangan yang sah akan ditolak aplikasi.
