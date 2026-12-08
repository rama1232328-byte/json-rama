# JSON Pesanan Speedboat

File ini di-host di GitHub Pages dan dibaca aplikasi Android PesananSpeedboat melalui Volley. Data saat ini adalah contoh anonim, bukan pesanan pelanggan nyata. Ganti placeholder dengan data pesanan yang memang boleh dipublikasikan sebelum memakai endpoint untuk operasional.

Endpoint: https://rama1232328-byte.github.io/json-rama/data.json

Nilai teratas berupa array JSON. Setiap pesanan memiliki field:
- `nomor`, `pelanggan`, `pembuat`, `tipe`
- `panjang` (meter), `jumlah`, `material`, `deadline`
- `catatan`, `prioritas`, `setujuDP`, `stageIndex`

`stageIndex` bernilai 0 sampai 5, sesuai urutan tahap produksi di aplikasi. GitHub Pages menyediakan JSON untuk dibaca; ia tidak menyimpan perubahan pesanan yang dikirim dari aplikasi.
