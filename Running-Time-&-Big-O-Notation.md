# Mengenal running time
## Running Time
* Kita selalu dihadapkan pada kebutuhan untuk memilih algoritma yang paling efisien dimana kita selalu berusaha untuk melakukan optimasi
* Simple search: jumlah tebakan maksimumnya akan sama dengan jumlah elemen yang terdapat dalam list tersebut, sering disebut linear time
* Binary search: menerapkan logaritmik time atau log time

# Mengenal Big O Notation
* Notasi khusus yang bisa kita gunakan untuk mendeskripsikan seberapa cepat suatu algoritma
* dalam kehidupan sehari-hari, kita akan banyak menggunakan algoritma yang didorong oleh orang lain. Ada baiknya bagi kita untuk bisa mengidentifikasi atau membandingkan antara algoritma yang satu dengan algoritma lainnya

## Growth rate pada running time dari algoritma
### Contoh kasus
* bob diminta menuliskan sebuah algoritma untuk nasa, akan dijalankan sewaktu melakukan pendaratan roket di bulan untuk membantu proses perhitungan terkait lokasi pendaratan
* bob hanya memiliki waktu 10 detik saja
* algortima yang digunakan harus cepat dan benar. Binary search itu lebih cepat, tetapi simpensearch lebih mudah untuk ditulis, dan kecil kemungkinan untuk menghasilkan suatu bug.
* misalnya butuh 1 milidetik untuk mengecek satu elemen
* bob melakukan kalkulasi terhadap 100 elemen
* dengan simpel search, bob harus melakukan pengecekan terhadap 100 elemen, membutuhkan 100 ms
* dengan binary search, butuh pengecekan terhadap 7 elemen, membutuhkan waktu 7 ms
* secara realistis, listnya bakal punya sekitar lebih dari 1 miliar elemen
* permasalahannya adalah keduanya tidak berkembang dengan kecepatan yang sama
* seiring dengan meningkatnya jumlah item, peningkatan jumlah waktu yang dibutuhkan oleh binary search kecil bila dibandingkan dengan peningkatan waktu yang dibutuhkan oleh simple search yang cukup besar
* oleh karenanya tidaklah cukup untuk hanya mengetahui berapa lama suatu algoritma akan berjalan. Kita butuh untuk mencari tahu bagaimana running time nya akan meningkat seiring dengan peningkatan ukurannya

## Penerapan Big O Notation
* memberi tahu seberapa cepat suatu algoritma
* contoh nya list dengan elemen sejumlah n, simple search perlu mengecek setiap elemennya, akan membutuhkan sejumlah n operasi, sehingga penulisan big o notationnya adalah O(n)
* big o notation tidak mengekspresikan kecepatan suatu algoritma dalam satuan sekon atau detik. Big o notation memungkinkan kita untuk membandingkan jumlah operasi dimana. Memberitau bagaimana suatu algoritma berkembang, atau growth rate dari suatu algoritma 
* Binary Search running time big o notation is O(log n)
* memberi tahu berapa operasi algoritma yang akan dibuat

## Studi kasus: Big O Notation
* Menggambar 16 kotak
* dengan simple search, menggambar kotaknya satu per satu, menggunakan O(n) waktu
* dengan binary search, melipat kertas sebanyak 4 kali untuk menghasilkan 16 kotak, menggunakan 0(log ) waktu

* Best Case vs Worst Case run time
* simple search dinotasikan sebagai O(n)
* big o notation adalah worst case scenario, skenario terburuk. Meskipun kita menemukannya dengan cepat (best case scenario), notasinya tetap sama.

* Mengenal 5 Big O Notation yang umum ditemui
Daftar dari big O notation yang umum untuk ditemui, dari yang paling cepat ke paling lambat:

* O(log n), juga dikenal sebagai log time. Contohnya binary search
* O(n), juga dikenal sebagai linear time. Contohnya simple search.
* O(n*log n), fast sorting algorithm, contohnya quicksort
* O(n²), slow sorting algorithm, seperti selection sort
* O(n!), salah satu problem yang menggunakan inj adalah the traveling sales person problem

Berikut adalah berapa lama waktu yang akan digunakan untuk menggambar kotak untuk algoritma yang lain:

# Rangkuman Big O Notation
* Kecepatan algoritma tidak diukur dalam satuan detik, tapi berdasarkan pertumbuhan dari jumlah operasinya 
* mencari tahu seberapa cepat peningkatan dari runtime dari suatu algoritma seiring dengan meningkatnya jumlah input
* run time dari algoritma diekspresikan dengan menggunakan big o notation
* O(log n) lebih cepat dari O(n), dan perbedaan kecepatan ini akan makin signifikan seiring dengan meningkatnya jumlah items

