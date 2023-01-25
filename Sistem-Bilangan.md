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

1. BCD (Binary Coded Decimal) Code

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

2. Excess-3 Code



3. Gray Code



