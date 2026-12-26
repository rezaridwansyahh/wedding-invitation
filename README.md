# Undangan Nisa & Reza

Undangan pernikahan versi web, situs statis tanpa proses build.

- Situs: https://rezaridwansyahh.github.io/wedding-invitation/
- Nama tamu di amplop: tambahkan `#nama-tamu` di akhir tautan, misalnya `#budi-santoso`.
- Semua isi, gaya, dan animasi ada di `index.html`.
- Ucapan tamu: tersimpan di Google Sheet lewat Apps Script (`UCAPAN_API` di `index.html`). Bagian ini tersembunyi, kecuali "Tampilkan ucapan" di sheet konfigurasi berisi Ya.
- Jam sesi: tautan tamu berakhiran `_1` atau `_2`. Jam diambil dari sheet konfigurasi; `JAM` di `index.html` adalah cadangannya.
