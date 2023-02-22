# Sistem Bilangan

Sistem Bilangan pada dasarnya adalah sebuah aturan yang digunakan oleh bilangan ketika digunakan untuk merepresentasikan suatu besaran atau nilai. Sistem bilangan digital biasanya menggunakan sistem base. Base (basis) sendiri dapat dikatakan sebagai sebuah set dari digit yang digunakan untuk merepresentasikan bilangan. Base atau radiks ini melambangkan total digit yang digunakan untuk merepresntasikan angka. Setiap sistem bilangan menggunakan basis yang berbeda, seperti sistem bilangan yang akan dibahas dibawah

1. Biner (Basis 2)
2. Desimal (Basis 10)
3. Oktal (Basis 8)
4. Heksadesimal (Basis 16)

![Diagram](https://www.electronicsengineering.nbcafe.in/wp-content/uploads/2014/09/number-systems.png)

## Biner

Bilangan biner menggunakan dua digit, 0 dan 1, sehingga dikatakan sebagai bilangan berbasis 2. Setiap posisi digit di bilangan biner dilambangkan dengan 2<sup>posisi</sup> dan bilangan paling ujung dari bilangan biner dilambangkan dengan 2<sup>x</sup>-1, dimana x merepresentasikan posisi digit pada barisan bilangan biner. Notasi dari bilangan biner sendiri dilambangkan dengan subscript 2 (011010<sub>2</sub>).

Proses konversi bilangan biner dapat dilakukan sebagai berikut

| Step | Binary | Decimal
| ----------- | ----------- | ----------- |
| 1 | 011010<sub>2</sub> | ((0 x 2<sup>5</sup>) + (1 x 2<sup>4</sup>) + (1 x 2<sup>3</sup>) + (0 x 2<sup>2</sup>) + (1 x 2<sup>1</sup>) + (0 x 2<sup>0</sup>))<sub>10</sub> |
| 2 | 011010<sub>2</sub> | (0 + 16 + 8 + 0 + 2 + 0)<sub>10</sub> |
| 3 | 011010<sub>2</sub> | 26<sub>10</sub> |

## Desimal

Sistem desimal adalah sistwm yang biasa digunakan di kehidupan sehari-hari dan sistem bilangan yang paling familiar. Bilangan ini menggunakan basis 10 karena menggunakan 10 digit pada bilangannya (0 sampai 9). Bilangan biner sendiri dilambangkan dengan subscript 10 (1984<sub>10</sub>)

Proses penghitungan sistem bilangan desimal dapat dilakukan seperti berikut

```
(1×1000) + (9×100) + (8×10) + (4×l)
(1×10³) + (2×10²) + (3×10¹)  + (4×l0⁰)
1000 + 900 + 80 + 4
1984
```

## Oktal

Bilangan oktal merupakan sistem bilangan yang menggunakan angka 0 sampai 7 dan terdiri dari 8 macam angka, biasa disebut juga sistem bilangan basis 8. Bilangan ini dilambangkan dengan notasi 8 (12570<sub>10</sub>)

Proses konversi bilangan biner dapat dilakukan sebagai berikut

| Step | Octal | Decimal
| ----------- | ----------- | ----------- |
| 1 | 12570<sub>8</sub> | ((1 x 8<sup>4</sup>) + (2 x 8<sup>3</sup>) + (5 x 8<sup>2</sup>) + (7 x 8<sup>1</sup>) + (0 x 8<sup>0</sup>))<sub>10</sub> |
| 2 | 12570<sub>8</sub> | (4096 + 1024 + 320 + 56 + 0)<sub>10</sub> |
| 3 | 12570<sub>8</sub> | 5496<sub>10</sub> |

## Heksadesimal

Bilangan heksadesimal terdiri dari 10 angka (0-9) dan 6 huruf (A-F) sebagai bagian dari sistem bilangannya. Bilangan heksadesimal juga bisa disebut bilangan berbasis 16

| Step | Octal | Decimal
| ----------- | ----------- | ----------- |
| 1 | 2FD38<sub>16</sub> | ((2 x 16<sup>4</sup>) + (F x 16<sup>3</sup>) + (D x 16<sup>2</sup>) + (3 x 16<sup>1</sup>) + (8 x 16<sup>0</sup>))<sub>10</sub> |
| 2 | 2FD38<sub>16</sub> | ((2 x 16<sup>4</sup>) + (15 x 16<sup>3</sup>) + (13 x 16<sup>2</sup>) + (3 x 16<sup>1</sup>) + (8 x 16<sup>0</sup>))<sub>10</sub> |
| 3 | 2FD38<sub>16</sub> | (131072 + 61440 + 3328 + 48 + 8)<sub>10</sub> |
| 4 | 2FD38<sub>16</sub> | 195896<sub>10</sub> |

# Sistem Kode Bilangan

Sistem ini merupakan modifikasi dari sistem yang sudah anda dan bertujuan untuk menyempurnakan komputasi pada sistem yang diimplementasikan. Contoh dari sistem kode bilangan yang telah dimodifikasi adalah sebagai berikut:

1. BCD (Binary Coded Decimal) Code
2. Excess-3 Code
3. Gray Code

## BCD (Binary Coded Decimal) Code

BCD adalah proses pengubahan kode atau konversi bilangan desimal ke bilangan biner yang ekuivalen. Bentuk enkoding ini merepresentasikan bilangan desimal ke dalam bentuk bit atau biner. Proses enkoding dapat menghasilkan 4-bit atau 8-bit biner, namun biasanya 4 bit biner lebih sering digunakan karena lebih simpel dan tidak memakan ruang. BCD ini sering digunakan pada display digital.

BCD sering ditulis juga sebagai 8421 code, karena merepresentasikan bobot dari bit-bit BCD. BCD memiliki truth table sebagai berikut

| Desimal | BCD |
| ------- | ------- |
| 0 | 0000 | 
| 1 | 0001 | 
| 2 | 0010 |
| 3 | 0011 | 
| 4 | 0100 | 
| 5 | 0101 |
| 6 | 0110 | 
| 7 | 0111 | 
| 8 | 1000 |
| 9 | 1001 | 

Contoh perhitungan

```
Konversi 69420₁₀

6->0110
9->1001
4->0100
2->0010
0->0000
BCD = 0110 1001 0100 0010 0000
```

## Excess-3 Code

Excess-3 Code (XS-3) adalah sebuah varian dari BCD yang menggunakan tipe khusus pada sistem penomorannya. Excess-3 code didapatkan dengan menambahan 3 pada setiap digit desimal, lalu diubah penulisannya ke dalam bentuk biner 4-bit. Excess-3 code juga bisa ditambahkan apabila angka tersebut sudah dalam bentuk biner 4-bit, dengan menambahkan 0011. Contoh perhitungan dan truth table dari Excess-3 bisa dilihat dibawah.

| Desimal | BCD | Excess-3 |
| ------- | ------- | ------- |
| 0 | 0000 | 0011 (0000+0011) |
| 1 | 0001 | 0100 (0001+0011) |
| 2 | 0010 | 0101 (0010+0011) |
| 3 | 0011 | 0110 (0011+0011) |
| 4 | 0100 | 0111 (0100+0011) |
| 5 | 0101 | 1000 (0101+0011) |
| 6 | 0110 | 1001 (0110+0011) |
| 7 | 0111 | 1010 (0111+0011) |
| 8 | 1000 | 1011 (1000+0011) |
| 9 | 1001 | 1100 (1001+0011) |


## Gray Code

Gray Code, diambil dari penemunya Frank Gray, merupakan sebuah sistem bilangan yang dikenal juga dengan nama reflected binary code. Kode ini disebut reflected atau ter-refleksikan karena setiap dua nilai biner memiliki nilai yang berbeda hanya satu bit. Gray code digunakan untuk mencegah ambiguitas dan error dalam membaca bit-bit biner. Algoritma dari Gray code ini ialah nilai n/2 pertama dibandingkan dengan nilai n/2 yang terakhir secara terbalik, n yang dimaksud adalah banyak bit Gray code (n-bit Gray code)

![Diagram](https://www.tutorialspoint.com/assets/questions/media/18156/43_1.jpg)

![Diagram](https://static.javatpoint.com/tutorial/digital-electronics/images/gray-code2.png)

Berikut adalah truth table dari 1-bit Gray code hingga 4-bit Gray code

![image](https://user-images.githubusercontent.com/59218445/215066400-3875c591-4708-41f6-ab27-0b81bce36904.png)

| Desimal | BCD | Gray |
| ------- | ------- | ------- |
| 0 | 0000 | 0000 |
| 1 | 0001 | 0001 |
| 2 | 0010 | 0011 |
| 3 | 0011 | 0010 |
| 4 | 0100 | 0110 |
| 5 | 0101 | 0111 |
| 6 | 0110 | 0101 |
| 7 | 0111 | 0100 |
| 8 | 1000 | 1100 |
| 9 | 1001 | 1101 |
| 10 | 1010 | 1111 |
| 11 | 1011 | 1110 |
| 12 | 1100 | 1010 |
| 13 | 1101 | 1011 |
| 14 | 1110 | 1001 |
| 15 | 1111 | 1000 |

## ASCII Code

ASCII adalah singkatan dari American Standart Code for Information Interchange merupakan pengkodean karakter di dalam suatu komunikasi elektronik. Kode ASCII dapat digambarkan sebagai teks pada komputer, peralatan komunikasi dan perangkat lainnya. Kode ASCII merepresentasikan sebagai suatu nilai bilangan integer yang digunakan sebagai nilai pada suatu karakter seperti karakter huruf, angka, simbol, dan karakter lainnya yang tidak dapat dicetak seperti karakter khusus dan juga pengendali karakter seperti carriage return, tabulasi, dan DEL.

Pada umumnya kode-kode ASCII ini merepresentasikan kode-kode untuk:

* Angka (0, 1, 2, 3, 4, 5, 6, 7, 8, 9)
* Huruf ( a – z, A – Z )
* Simbol (&, ^, %, $ @ .)
* Tombol ( Enter, Esc, Backspace, Space, Tab, Shift, Ctrl )
* Karakter Grafis ( kode ASCII Standar nomor 128 s/d 255 )
* Kode Komunikasi (ETX, STX, ENQ, ACK.)

![Diagram](https://web.alfredstate.edu/faculty/weimandn/miscellaneous/ascii/ASCII%20Conversion%20Chart.gif)

## Hamming Code

Kode Hamming adalah kode yang mampu untuk mendeteksi sebanyak maksimal dua bit yang error secara bersamaan dan memperbaiki satu bit yang error. Kode awal akan diencode dengan menambahkan redundant bits pada pesan. Redundant bits sendiri merupakan bit biner tambahan yang ditambahkan secara eksternal ke dalam data bit yang asli untuk mencegah kerusakan terhadap data yang ditransfer dan juga digunakan untuk memperbaiki data asli. Redundant bits ini ditambahkan ke dalam pesan pada posisi yang spesifik. Ketika penerima menerima pesan ini, maka penerima akan menghitung kembali untuk mendeteksi perubahan atau error yang terjadi dan menemukan posisi bit yang error.

Dalam melakukan encoding pesan menggunakan kode Hamming, maka langkah-langkah yang perlu diperhatikan adalah

1. Menghitung banyaknya redundant bits

Apabila sebuah pesan memiliki `m` bit data, maka banyaknya `r` redundant bit yang ditambahkan ke dalam sehingga menjadi `mr` srtidaknya adalah `m`+`r`+ 1. (`m`+`r`) sendiri menunjukkan lokasi dari error pada setiap (`m`+`r`) posisi bit dan 1 keadaan tambahan untuk memastikan tidak ada error yang terjadi. Dikarenakan bit sebanyak `r` menunjukkan 2<sup>2</sup>`r` keadaan, maka 2<sup>2</sup>`r` harus setidaknya sama dengan `m`+`r`+ 1. Maka, persamaan yang didapatkan adalah 2<sup>2</sup>`r` ≥ `m`+`r`+ 1

2. Menentukan posisi redundant bits

`r` redundant bits kemudian diposisikan pada indeks dari 2<sup>2</sup> (1,2,4,8,16,32,dst.), yang apabila dikombinasikan akan menjadi `r1`, `r2`, `r3`, `r4`, dan seterusnya

3. Menghitung nilai pada setiap redundant bits 

Redundant bits kemudian menjadi bit paritas (parity bit), paritas ini merupakan bit tambahan yang menunjukkan banyaknya bit 1 itu ganjil atau genap. Ada dua tipe paritas, yaitu:

* **Paritas Genap** -- Jumlah dari bit pada pesan adalah genap
* **Paritas Ganjil** -- Jumlah dari bit pada pesan adalah ganjil

Langkah selanjutnya adalah menentukan bit-Hamming yang harus disisipkan ke dalam bit-bit data, dalam hal ini semua bit yang ditandai dengan huruf x adalah tempat posisi bit Humming yang seharus disisipkan. Dengan demikian data yang semula terdiri dari 4 bit data maka pada akhirnya jumlah bit adalah 7 bit

![image](https://user-images.githubusercontent.com/59218445/220593403-883d8d85-ef50-4515-bb61-97545052fc33.png)

![image](https://user-images.githubusercontent.com/59218445/220593489-2a9982df-eb25-4317-9e0f-51a381af3cfb.png)

Setelah itu, bit-bit kemudian disisipkan ke dalam data, sehingga pesan tersebut menjadi
 
![image](https://user-images.githubusercontent.com/59218445/220593641-7e0881d1-4ac6-443a-b165-543d4bee71df.png)

Penjelasan dari Humming Code dapat dilihat pada link [berikut](http://users.cs.fiu.edu/~downeyt/cop3402/hamming.html)