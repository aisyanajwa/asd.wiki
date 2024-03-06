
<img width="414" alt="Screenshot_2024-03-07_020533" src="https://github.com/aisyanajwa/asd/assets/162336746/d655afd6-9f3c-4f26-b95a-5ac02c03be1a">
## Pengenalan binary search & simple search
Binary Search
* kasusnya seperti kamus, misalnya ketika mencari huruf K dalam kamus, kita langsung membuka ke tengah
* search problem, binary search adalah suatu algoritma, inputannya adalah suatu list yang terdiri dari sejumlah elemen yang terurut, kata kata yang terurut secara alfabetik
* ketika elemen yang dicari ada di list, binary search akan mengembalikan posisi dari kata tadi. Kalau tidak ditemukan, maka binary search akan mengembalikan nilai null atau nilai kosong

Sedangkan Simple Search akan mencari kata dalam kamus satu persatu 

## Studi kasus: menebak angka
* pikirkan suatu angka dari 1-100
* coba menebak angka yang saya pikirkan dengan jumlah tebakan sesedikit mungkin
* setiap tebakan, saya akan memberi tau anda apakah tebakannya terlalu kecil, terlalu tinggi, atau benar

## Cara untuk mencari dengan Simple Search
* menebak angka satu persatu urut hingga angka yang dicari ditemukan
* untuk setiap tebakan hanya mengeliminasi satu angka
* jika angkanya adalah 99, butuh 99 tebakan

## Cara untuk mencari dengan Binary Search
* Mulai dari 50
* Terlalu kecil, tetapi 50 angka sudah tereliminasi
* Tebakan selanjutnya: 75
* Terlalu tinggi, tetapi berhasil mengeliminasi setengah dari sisa angkanya
* Selanjutnya: 63 (nilai tengah antara 50 dan 75)
* Terlalu tinggi
* Selanjutnya: 57 
* Benar!
* Dengan menggunakan Binary Search kita selalu menebak angka di posisi tengah, dan selalu mengeliminasi setengah dari angka yang tersisa setiap kali melakukan tebakan

## Performa dari binary search vs simple search

Binary search
* menebak angka di posisi tengah, dan selalu mengeliminasi setengah dari angka yang tersisa setiap kali melakukan tebakan
* jika ada 100 item, jumlah tebakan maksimum atau tebakan terburuk yang bisa dilakukan adalah 7 tebakan  
* misalnya mencari kata dalam kamus yang memiliki 240.000 kata, berapa tebakan terburuk yang bisa dilakukan?

jika menggunakan Simple search, jumlah tahapan terbanyak yang bisa dilakukan adalah 240.000 tahapan
Dengan binary search, kita mengeliminasi setengah kata yang tersisa sampai tersisa satu kata. Jumlah tahapan terburuknya adalah 18
<img width="506" alt="Screenshot_2024-03-06_224216" src="https://github.com/aisyanajwa/asd/assets/162336746/af8334e9-2898-43cb-bfb2-50a815f07140">

Secara umum, untuk elemen sejumlah n, binary search akan membutuhkan log2n tahapan untuk kondisi terburuknya, sedangkan kalau menggunakan simple search akan menggunakan n tahapan

## Logaritma
* logaritma adalah kebalikan eksponensial
<img width="161" alt="Screenshot_2024-03-07_015646" src="https://github.com/aisyanajwa/asd/assets/162336746/cb434156-5d20-4164-800b-9730c87f85f4">

* untuk list dengan 8 elemen, simple search harus melakukan pengecekan paling banyak sebanyak 8 kali
* untuk list dengan 8 elemen, binary search bisa menggunakan log n elemen untuk worst case nya, log 8= 3. Jadi hanya perlu paling banyak 3 kali pengecekan

## Implementasi binary search dengan python
* menampung nilai dalam list, posisi pertama adalah index 0, posisi kedua adalah index 1, posisi ketiga adalah index 2, dan seterusnya
* posisi paling depan adalah low dan paling belakang adalah high
<img width="157" alt="Screenshot_2024-03-07_015917" src="https://github.com/aisyanajwa/asd/assets/162336746/82a27697-b569-4955-8f3b-247c6de340d9">


contoh implementasi:
<img width="414" alt="Screenshot_2024-03-07_020533" src="https://github.com/aisyanajwa/asd/assets/162336746/46802b3b-9575-44fa-851b-5ee51ee203c0">
