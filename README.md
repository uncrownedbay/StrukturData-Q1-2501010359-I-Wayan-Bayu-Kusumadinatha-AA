# StrukturData-Q1-2501010359-I-Wayan-Bayu-Kusumadinatha-AA

1. Karakteristik Memori dan Akses Data

Array menyimpan data dalam memori kontinu, sehingga alamat elemen bisa dihitung langsung tanpa perlu menelusuri elemen lain. Karena itu, akses elemen memiliki kompleksitas O(1).
Sebaliknya, Linked List menggunakan memori tidak kontinu, sehingga harus traversal dari awal hingga posisi tertentu, sehingga kompleksitasnya O(n).

Array: memori kontinu → bisa hitung alamat langsung → O(1)
Linked List: memori tidak kontinu → harus traversal → O(n)

2. Analisis Efisiensi Operasi Manipulasi

Linked List lebih diunggulkan dibanding Array ketika sering dilakukan operasi penyisipan dan penghapusan di tengah data, terutama jika posisi node sudah diketahui. Secara teoritis, Linked List tidak memerlukan pergeseran elemen karena hanya perlu mengubah pointer, sehingga kompleksitasnya bisa O(1). 
Sebaliknya, Array harus menggeser elemen lain untuk menjaga urutan, sehingga membutuhkan waktu O(n). Oleh karena itu, Linked List lebih efisien untuk data yang bersifat dinamis dan sering berubah.
Linked List seperti rantai—untuk menambah atau melepas satu bagian, cukup sambung atau putuskan satu mata rantai tanpa mengganggu yang lain.
Sedangkan Array seperti barisan kursi—jika ingin menambah atau menghapus di tengah, semua orang setelahnya harus bergeser.

3. Konsep Doubly Linked List

Pada Doubly Linked List, setiap node memiliki tiga bagian: pointer ke node sebelumnya (prev), data, dan pointer ke node berikutnya (next). Adanya pointer tambahan (prev) membuat setiap node saling terhubung dua arah.
Dampaknya, penggunaan memori menjadi lebih besar dibanding Singly Linked List karena menyimpan dua pointer. Namun, fleksibilitas meningkat karena traversal bisa dilakukan maju dan mundur, serta operasi seperti penghapusan node menjadi lebih mudah tanpa harus mencari node sebelumnya.
Analogi: seperti jalan dua arah—kita bisa bergerak ke depan atau kembali ke belakang dengan mudah, tetapi membutuhkan ruang lebih dibanding jalan satu arah.

4. Mekanisme Circular Linked List


Perbedaan utama secara teoritis adalah pada node terakhir. Pada Linked List biasa, node terakhir menunjuk ke NULL, sedangkan pada Circular Linked List, node terakhir menunjuk kembali ke node pertama (head) sehingga membentuk struktur melingkar.
Akibatnya, traversal pada Circular Linked List bisa dilakukan terus menerus tanpa berhenti, tidak perlu pengecekan NULL, dan semua node memiliki kedudukan yang setara (tidak ada benar-benar “akhir”).
Contoh use case:
Sistem round robin (penjadwalan CPU), di mana setiap proses dijalankan secara bergiliran. Setelah proses terakhir, sistem langsung kembali ke proses pertama secara otomatis.

5. Array Dinamis di Python

Python list menggunakan dynamic array yang dapat bertambah ukuran secara otomatis. Ketika kapasitas array sudah penuh lalu dilakukan append, Python akan membuat array baru dengan kapasitas lebih besar, kemudian menyalin semua elemen lama ke array baru tersebut, dan akhirnya menambahkan elemen yang baru.
Proses ini sesekali membutuhkan waktu O(n) karena harus menyalin data, tetapi tidak terjadi setiap saat. Oleh karena itu, secara rata-rata (amortized), operasi append tetap efisien yaitu O(1).
Analogi: seperti memindahkan barang ke kotak yang lebih besar saat kotak lama sudah penuh—memang butuh usaha sekali waktu, tetapi setelah itu penambahan berikutnya jadi lebih mudah.
