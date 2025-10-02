## 1. Jelaskan keputusan grid-cols/gap di tiap breakpoint — kenapa begitu?
Keputusan penggunaan lebar kolom dan gap di tiap breakpoint pada kode Tailwind bertujuan untuk menjaga tampilan tetap responsif dan nyaman digunakan di berbagai ukuran layar.
- Pada layar kecil (mobile), kolom dibuat penuh satu baris dengan kelas w-full agar konten mudah dibaca dan dijangkau.
- Pada layar sedang (tablet), lebar kolom diatur sekitar 50% dengan kelas md:w-[calc(50%-0.5rem)] sehingga dua kolom tampil berdampingan dan ukuran konten tetap proporsional.
- Pada layar besar (desktop), lebar kolom diatur sekitar 33.33% dengan kelas lg:w-[calc(33.333%-0.334rem)] agar tiga kolom dapat tampil berdampingan, memaksimalkan penggunaan ruang layar.
- Gap antar elemen diatur menggunakan kelas gap-1 pada feed untuk jarak yang rapat dan efisien, serta gap-9 pada highlights untuk jarak yang lebih longgar agar elemen lebih menonjol.
Dengan pengaturan ini, layout tetap rapi, proporsional, dan mudah diakses di semua perangkat. 
Sebagai contoh, pada bagian feed digunakan kombinasi berikut:
<div class="w-full lg:w-[calc(33.333%-0.334rem)] md:w-[calc(50%-0.5rem)]">
   ...
</div>
dan pada container feed menggunakan:
<div class="flex flex-wrap gap-1">
   ...
</div>

## 2.  Bagaimana kamu memanfaatkan utility responsive Tailwind untuk memecahkan masalah layout yang muncul di mobile?
Untuk mengatasi masalah layout di mobile, saya memanfaatkan utility responsive Tailwind dengan cara berikut:
- Menggunakan kelas lebar kolom responsif seperti w-full pada mobile agar elemen mengambil lebar penuh satu baris, sehingga konten mudah dibaca dan tidak terlalu padat.
- Pada breakpoint medium (md:) dan besar (lg:), lebar kolom diatur menjadi lebih kecil seperti md:w-[calc(50%-0.5rem)] dan lg:w-[calc(33.333%-0.334rem)] agar konten bisa tampil berdampingan sesuai ukuran layar.
- Menggunakan flex flex-wrap agar elemen otomatis membungkus ke baris baru saat ruang horizontal tidak cukup, menjaga layout tetap rapi.
- Mengatur jarak antar elemen dengan utility gap-1 atau gap-9 yang juga responsif, agar jarak antar elemen tetap proporsional dan tidak terlalu rapat di layar kecil.
- Pada bagian tombol dan elemen interaktif, menggunakan utility seperti w-full atau rounded agar tombol melebar penuh dan mudah dijangkau di layar kecil.
Contoh penerapan pada kode:
<div class="w-full lg:w-2/3 md:w-2/3">
   ...
</div>

<div class="flex flex-wrap gap-1">
   ...
</div>


## 3.  Jelaskan trade-off antara memakai banyak utility classes vs membuat component CSS tersendiri!
Menggunakan banyak utility classes:
>> Kelebihan:
1. Mempercepat pengembangan karena langsung menggunakan kelas bawaan Tailwind tanpa perlu menulis CSS tambahan.
2. Memudahkan penyesuaian responsif dan styling secara cepat dan granular.
3. Mengurangi kebutuhan file CSS eksternal sehingga ukuran file bisa lebih kecil.
>> Kekurangan:
1. Kode HTML bisa menjadi panjang dan sulit dibaca karena banyak kelas yang dipakai sekaligus.
2. Sulit untuk menjaga konsistensi styling jika utility classes digunakan secara tidak terstruktur.
3. Repetisi kelas yang sama di banyak elemen bisa membuat pemeliharaan lebih rumit.

Membuat component CSS tersendiri:
>> Kelebihan:
1. Kode HTML menjadi lebih bersih dan mudah dibaca karena styling dikemas dalam kelas khusus.
2. Memudahkan konsistensi dan pemeliharaan styling karena perubahan cukup dilakukan di satu tempat.
3. Memungkinkan penggunaan logika styling yang lebih kompleks dan reusable.
>> Kekurangan:
1. Membutuhkan waktu lebih untuk menulis dan mengelola file CSS tambahan.
2. Bisa menambah ukuran file CSS jika tidak dioptimasi dengan baik.
3. Kurang fleksibel untuk penyesuaian cepat dan granular dibanding utility classes.

KESIMPULAN:
Pemilihan antara banyak utility classes atau component CSS tersendiri bergantung pada kebutuhan proyek dan preferensi tim. Untuk prototyping cepat dan styling responsif granular, utility classes sangat efektif. Namun, untuk proyek besar dengan kebutuhan konsistensi dan pemeliharaan jangka panjang, membuat component CSS tersendiri bisa lebih menguntungkan.