# 2609076004_Nendra-Haikal-Nurcahyo_projekuts_kalkulator-daya-pada-hp-dan-laptop-dan-menghitung-biaya

PROGAM KALKULATOR DAYA MENGHITUNG BIAYANYA DALAM HP DAN LAPTOP di buat oleh Nendra haikal nur cahyo dengan studi kasus:

Penggunaan perangkat elektronik seperti handphone (HP) dan laptop sudah menjadi bagian dari kehidupan sehari-hari, baik untuk kegiatan belajar, bekerja, maupun berkomunikasi. Kedua perangkat tersebut membutuhkan energi listrik untuk mengisi daya baterai agar dapat digunakan kembali. Dalam proses pengisian baterai, daya charger dan lama waktu pengisian menjadi faktor yang memengaruhi jumlah energi listrik yang digunakan. Namun, sebagian pengguna belum mengetahui berapa besar konsumsi energi listrik yang dibutuhkan serta perkiraan biaya yang harus dikeluarkan untuk mengisi daya perangkat tersebut.

Perhitungan konsumsi daya dan biaya pengisian baterai yang dilakukan secara manual dapat menimbulkan beberapa kendala, seperti kesalahan dalam memasukkan data, kesulitan menghitung penggunaan energi listrik, serta kurangnya pemahaman mengenai hubungan antara daya charger, lama pengisian, dan biaya listrik. Sebagai contoh, ketika seseorang mengisi daya handphone menggunakan charger berdaya 20 Watt selama 2 jam, energi listrik yang digunakan diperkirakan sebesar 0,04 kWh. Jika menggunakan tarif listrik Rp1.444,70 per kWh, biaya pengisian yang dikeluarkan sekitar Rp57,79. Perhitungan serupa juga dapat dilakukan pada laptop dengan menyesuaikan daya charger dan lama waktu pengisiannya. Oleh karena itu, diperlukan sebuah program sederhana yang dapat membantu melakukan perhitungan konsumsi energi dan perkiraan biaya pengisian baterai secara lebih praktis.

Berdasarkan permasalahan tersebut, dikembangkan sebuah Program Kalkulator Konsumsi Daya dan Biaya Pengisian Baterai HP dan Laptop menggunakan bahasa pemrograman Java dengan sistem berbasis konsol. Program ini menyediakan beberapa pilihan perangkat, yaitu handphone, laptop, dan keluar dari program. Pengguna dapat memilih jenis perangkat, memasukkan daya charger dalam satuan Watt, serta menentukan lama waktu pengisian dalam satuan jam. Selanjutnya, program akan menghitung konsumsi energi listrik menggunakan rumus daya dikalikan waktu kemudian dibagi 1.000 untuk memperoleh hasil dalam satuan kilowatt-hour (kWh).

Selain menghitung konsumsi energi listrik, program ini juga dilengkapi dengan fitur perhitungan perkiraan biaya pengisian baterai berdasarkan tarif listrik sebesar Rp1.444,70 per kWh. Hasil perhitungan akan menampilkan jenis perangkat, daya charger, lama pengisian, jumlah energi listrik yang digunakan, serta perkiraan biaya yang harus dibayarkan. Program juga dilengkapi dengan validasi input untuk mencegah pengguna memasukkan nilai daya dan waktu pengisian yang bernilai nol atau negatif. Penggunaan perulangan memungkinkan pengguna melakukan perhitungan kembali tanpa harus menjalankan program dari awal.

Keterbatasan program ini terletak pada sistem yang masih berbasis konsol dan perhitungan biaya yang menggunakan perkiraan berdasarkan daya charger serta lama pengisian. Hasil perhitungan belum sepenuhnya menggambarkan konsumsi listrik sebenarnya karena dapat dipengaruhi oleh efisiensi charger, kondisi baterai, dan perubahan daya selama proses pengisian. Meskipun demikian, program ini diharapkan dapat membantu pengguna memahami perhitungan konsumsi energi listrik dan perkiraan biaya pengisian baterai HP maupun laptop. Selain itu, pengembangan program ini menjadi sarana penerapan konsep dasar pemrograman Java, seperti penggunaan variabel, tipe data, operator aritmatika, percabangan, perulangan, input, output, dan validasi data.

ALGORITMA
Algoritma Kalkulator Daya HP dan Laptop
1. Mulai.
2. Inisialisasi variabel daya, waktu, energi, dan biaya dengan tipe data double.
3. Menentukan tarif listrik sebesar Rp1.444,70 per kWh.
4. Menampilkan judul program Kalkulator Daya HP dan Laptop.
5. Menampilkan menu pilihan perangkat:
   - 1. Handphone
   - 2. Laptop
   - 3. Keluar
6. Meminta pengguna memasukkan pilihan menu.
7. Jika pilihan adalah 1 atau 2, lanjutkan ke proses perhitungan.
8. Meminta pengguna memasukkan daya charger dalam satuan Watt.
9. Meminta pengguna memasukkan lama pengisian dalam satuan jam.
10. Memeriksa apakah daya dan waktu lebih dari 0.
11. Jika input valid, hitung energi listrik dengan rumus:
   Energi = (Daya × Waktu) / 1000

12. Menghitung biaya pengisian listrik dengan rumus:

   Biaya = Energi × Tarif Listrik

13. Menampilkan hasil perhitungan berupa:
- Nama perangkat.
- Daya charger.
- Lama pengisian.
- Energi listrik dalam kWh.
- Biaya pengisian dalam Rupiah.
14. Jika daya atau waktu tidak valid, tampilkan pesan bahwa input harus lebih dari 0.
15. Jika pilihan adalah 3, tampilkan pesan program selesai.
16. Jika pilihan tidak sesuai, tampilkan pesan pilihan tidak tersedia.
17. Mengulangi proses menu selama pengguna belum memilih keluar.
18. Menutup input Scanner.
19. Selesai.


FLOWCHART


<img width="837" height="1350" alt="image" src="https://github.com/user-attachments/assets/8876fe76-7a9f-4e03-98a3-ec07de1eb084" />
