# Simple Search & Binary Search
## Pengenalan binary search & simple search
Binary Search
-kasusnya seperti kamus, misalnya ketika mencari huruf K dalam kamus, kita langsung membuka ke tengah
-search problem, binary search adalah suatu algoritma, inputannya adalah suatu list yang terdiri dari sejumlah elemen yang terurut, kata kata yang terurut secara alfabetik
- ketika elemen yang dicari ada di list, binary search akan mengembalikan posisi dari kata tadi. Kalau tidak ditemukan, maka binary search akan mengembalikan nilai null atau nilai kosong

Sedangkan Simple Search akan mencari kata dalam kamus satu persatu 

## Studi kasus: menebak angka
-pikirkan suatu angka dari 1-100
-coba menebak angka yang saya pikirkan dengan jumlah tebakan sesedikit mungkin
-setiap tebakan, saya akan memberi tau anda apakah tebakannya terlalu kecil, terlalu tinggi, atau benar

### Cara untuk mencari dengan Simple Search
-menebak angka satu persatu urut hingga angka yang dicari ditemukan
-untuk setiap tebakan hanya mengeliminasi satu angka
-jika angkanya adalah 99, butuh 99 tebakan

### Cara untuk mencari dengan Binary Search
-Mulai dari 50
Terlalu kecil, tetapi 50 angka sudah tereliminasi
-Tebakan selanjutnya: 75
Terlalu tinggi, tetapi berhasil mengeliminasi setengah dari sisa angkanya
-Selanjutnya: 63 (nilai tengah antara 50 dan 75)
Terlalu tinggi
-Selanjutnya: 57 
Benar!