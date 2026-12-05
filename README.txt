AGROVA v45.5 - PATCH PAPARAN UPAH & PESANAN

Kandungan:
- index.html: aplikasi AGROVA.
- manifest.webmanifest, sw.js, icon.svg: fail PWA.

Pembaikan yang dibawa dalam pakej ini:
- Mengekalkan pembaikan asas v45.4: hentikan auto-penukaran pesanan lama kepada jualan semasa aplikasi dibuka, normalisasi struktur data asas dan unit Ikat, serta elak fungsi edit belian lama menindih editor yang lebih lengkap.
- Paparan sejarah bayaran upah diperjelas dengan butang Ubah dan Padam yang lebih ketara pada telefon. Fungsi edit/padam turut mengemas kini atau membuang belanja upah yang dipautkan.
- Modul pesanan menggunakan paparan carian barang dan senarai barang dipilih, serta cadangan nama pelanggan terdahulu. Pesanan kekal bukan jualan sehingga barang diserahkan.
- Cache PWA dinaikkan kepada v45.5 supaya fail shell baharu dimuat semula.

Data:
- Kekalkan localStorage key agrova_trial_db.
- Reset hanya jika pemilik memang mahu memulakan ujian dari kosong.

Status ujian:
- JavaScript syntax check: LULUS (node --check).
- Ujian browser penuh, ujian sentuh telefon, serta simulasi transaksi dan migrasi data: BELUM DISAHKAN.
- Ini patch percubaan, bukan pengesahan bahawa semua modul AGROVA telah sempurna. Buat ujian dengan data percubaan sebelum penggunaan sebenar.
