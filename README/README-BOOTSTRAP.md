## 1. Mengapa memilih konfigurasi col tertentu untuk tiap breakpoint?
Pemilihan konfigurasi col pada Bootstrap bertujuan untuk menjaga agar layout tetap responsif dan nyaman digunakan di berbagai ukuran layar.
- Pada layar besar (desktop), kolom lebih banyak agar lebih banyak konten bisa ditampilkan sekaligus.
- Pada layar sedang (tablet), jumlah kolom dikurangi supaya ukuran konten tetap proporsional.
- Pada layar kecil (mobile), kolom dibuat penuh satu baris agar konten mudah dibaca dan dijangkau.
Sebagai contoh, pada bagian feed digunakan kombinasi berikut:
<div class="col-lg-4 col-md-6 col-sm-12">
   ...
</div>

## 2. Bagaimana kamu memastikan tombol Follow/Edit Profile tetap mudah dijangkau di mobile? Jelaskan pendekatannya!
Tombol Follow / Edit Profile perlu ditata agar tetap terlihat jelas dan mudah ditekan pada layar kecil. Pendekatan yang digunakan adalah dengan memanfaatkan Bootstrap Grid dan utility class:
- Pada layar besar, tombol ditempatkan sejajar dengan username.
- Pada layar kecil, tombol otomatis turun ke baris berikutnya (col-sm-12) sehingga posisinya lebih mudah dijangkau.
- Jika diperlukan, tombol dapat diberi class w-100 agar melebar penuh di layar mobile sehingga lebih nyaman ditekan.
Contoh penerapannya pada kode:
<div class="col-lg-8 col-md-8 col-sm-12">
   <div class="d-flex align-items-center gap-2">
      <button class="btn btn-profile">Edit Profile</button>
      <button class="btn btn-profile">View Archive</button>
   </div>
</div>
Dengan pendekatan ini, tombol selalu adaptif mengikuti ukuran layar, sehingga tetap fungsional dan mudah digunakan di perangkat mobile.

## 3. Jika postingan bertambah jadi 50, apa potensi masalah dan bagaimana solusi gridmu mengatasinya?
Potensi masalah:
- Memuat 50 gambar sekaligus dapat memperlambat waktu muat halaman, terutama pada perangkat dengan koneksi internet lambat atau spesifikasi rendah.
- Tampilan menjadi sangat panjang dan padat, sehingga pengguna harus menggulir jauh dan bisa merasa kurang nyaman.
- Penggunaan memori dan bandwidth meningkat, yang berdampak negatif terutama pada perangkat mobile.
- Jika grid tidak diatur dengan baik, tampilan bisa menjadi berantakan atau terlalu padat di layar kecil.
Solusi yang diterapkan pada grid:
- Gunakan pagination atau infinite scroll untuk memuat postingan secara bertahap, sehingga halaman tidak memuat semua konten sekaligus dan tetap responsif.
- Terapkan lazy loading pada gambar dengan menambahkan atribut loading="lazy" pada tag <img>, agar gambar hanya dimuat saat hampir terlihat di layar.
- Pertahankan konfigurasi grid responsif seperti col-lg-4 col-md-6 col-sm-12 agar tampilan tetap rapi dan proporsional di berbagai ukuran layar.
- Optimasi ukuran gambar agar tidak terlalu besar sehingga mempercepat loading halaman.
- Jika memungkinkan, sediakan fitur filter atau sortir agar pengguna dapat menemukan postingan yang diinginkan tanpa harus melihat semua sekaligus.