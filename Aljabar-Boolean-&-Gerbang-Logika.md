# Aljabar Boolean

Aljabar boolean adalah aljabar yang berhubungan dengan variabel biner dan operasi logik, dimana aljabar boolean adalah sistem matematika yang terbentuk dari 3 operator logika berupa "negasi", Logika "AND" dan "OR". Aljabar Boolean adalah operasi matematika yang berguna dalam menganalisis gerbang dan sirkuit digital, dengan menggunakan "Hukum Boolean" ini maka akan dapat mengurangi atau menyederhanakan ekspresi Boolean yang kompleks dengan maksud untuk mengurangi jumlah gerbang logika yang diperlukan. 

## Sifat & aturan

![image](https://user-images.githubusercontent.com/59218445/216821329-53af93d8-ad20-472d-a216-17afd0e2b46e.png)

### Sifat komutatif

Sifat komutatif pada boolean dua variabel ialah `A+B = B+A` untuk penambahan dan `A.B = B.A` untuk pengalian.

### Sifat asosiatif

Sifat asosiatif pada boolean dua variabel ialah `A+(B+C) = (A+B)+C` untuk penambahan dan `A(BC) = (AB)C` untuk pengalian.

### Sifat distributif

Sifat distributif pada boolean dua variabel ialah `A(B + C) = AB + AC` untuk penambahan.

### Aturan lainnya
Selain itu, terdapat beberapa aturan dasar yang patut dipahami pada materi ini. Aturn-aturan ini biasa digunakan untuk memanipulasi aljabar boolean.
| No. | Aturan |
| --- | --- |
| 1. | A+0 = A |
| 2. | A+1 = 1 |
| 3. | A.0 = 0 |
| 4. | A+1 = 1 |
| 5. | A.1 = A |
| 6. | A+A = A |
| 7. | A+A' = 1 |
| 8. | A.A = A |
| 9. | A.A' = 0 |
| 10. | A'' = A |
| 11. | A+A'B = A+B |
| 12. | (A+B)(A+C) = A+BC |

* **Annulment Law** 
"A term AND‘ed with a “0” equals 0 or OR‘ed with a “1” will equal 1"

  * A.0=0 ; Variabel A di-AND dengan 0 akan selalu 0

  * A+1=1 ; Variabel A di-OR dengan 1 akan selalu 1

* **Identity Law** 
"A term OR‘ed with a “0” or AND‘ed with a “1” will always equal that term"
  
  * A+0=A ; Variabel A di-OR dengan 0 akan selalu sama dengan variabel

  * A.1=A ; Variabel A di-AND dengan 1 akan selalu sama dengan variabel

* **Idempotent Law** 
"An input that is AND‘ed or OR´ed with itself is equal to that input"

  * A+A=A ; Variabel A di-OR dengan dirinya sendiri akan selalu sama dengan variabel

  * A.A=A ; Variabel A di-AND dengan dirinya sendiri akan selalu sama dengan variabel

* **Complement Law** 
"A term AND‘ed with its complement equals “0” and a term OR´ed with 
its complement equals “1”"

  * A.Ā=0 ; Variable A di-AND dengan komplemennya akan selalu sama dengan 0

  * A+Ā=1 ; Variable A di-OR dengan komplemennya akan selalu sama dengan 1

* **Double Negation Law **
"A term that is inverted twice is equal to the original term"

  * Ā=A ; Dua komplemen dari sebuah variabel akan selalu sama dengan variabel itu sendiri

* **Teori de Morgan**

  * Secara singkat, Teori ini menyatakan bahwa komplemen dari hasil penjumlahan akan sama dengan hasil perkalian dari masing-masing komplemen. Teori ini melibatkan gerbang OR dan AND. Penulisan dalam bentuk fungsi matematisnya sebagai berikut

  ![image](https://user-images.githubusercontent.com/59218445/216825670-67422996-34a4-4caa-9219-bd0351f59d1a.png)

  * Teori ini menyatakan bahwa komplemen dari hasil kali akan sama dengan hasil penjumlahan dari masing-masing komlemen. Teori ini melibatkan gerbang AND dan OR. Penulisan dalam bentuk fungsi matematisnya sebagai berikut. 

  ![image](https://user-images.githubusercontent.com/59218445/216825681-f59a2684-5a6e-4d91-9184-2e880587a84e.png)

## Kanonis SOP & POS

### SOP (Sum of Product)

Prinsip Sum of Product adalah prinsip yang dapat digunakan untuk merancang
sebuah rangkaian digital. Langkah-langkah dalam merealisasikan rangkaian digital adalah
sebagai berikut:
* Tentukan tabel kebenaran dari kasus yang akan dibuat rangkaiannya.
* Tentukan persamaan aljabar dari tabel kebenaran dengan prinsip SUM of PRODUCT,
setiap kombinasi masukan yang menghasilkan keluaran 1, akan bersesuaiaan dengan
sebuah suku pada persamaan yang disusun.
* Buat rangkaian yang mengimplementasikan persamaan tersebut. 

![image](https://user-images.githubusercontent.com/59218445/221418539-1f56c3a9-936d-42ed-b2a1-b210b17a5278.png)

Dengan menggunakan prinsip Sum of Product, kita dapat melihat untuk tabelkebenaran di atas, persamaan M akan mempunyai 4 suku, masing-masing suku bersesuaian dengan kombinasi di mana hasil M bernilai 1, dengan demikian kombinasi A=0, B=1, dan C=1 akan menghasilkan suku pertama, yaitu A'BC. Demikian untuk suku ke-2, suku ke-3, dan suku ke-4, maka diperoleh persamaan sebagai berikut.
M = A'BC + AB'C + ABC' + ABC

![image](https://user-images.githubusercontent.com/59218445/221418677-0f6140b9-4e1c-4198-bbfe-b607293ff505.png)

Dalam bentuk POS (Product of Sum), yang dilihat adalah Y=0

![image](https://user-images.githubusercontent.com/59218445/221418721-233cca2a-44bd-4008-b55f-6614cc5dd477.png)



# Gerbang Logika

Gerbang logika atau logic gates adalah proses pengolahan input bilangan biner dengan teori matematika boolean. Seperti yang kita ketahui, bilangan biner sendiri terdiri dari angka 1 dan 0. Gerbang logika memiliki fungsi untuk melakukan fungsi logika dasar untuk membentuk sirkuit digital yang terintegrasi. Kebanyakan logic gate menggunakan bilangan biner 0 atau 1 bisa juga disebut true atau false. Biasanya terdiri dari dua buah nilai input dan satu nilai output.

Berdasarkan penjelasan sebelumnya, maka gerbang dasar AND, OR, NOT 2 input akan menghasilkan 16 fungsi yang ditunjukan pada tabel dibawah

![image](https://user-images.githubusercontent.com/59218445/216824803-5de4387a-9d8d-4575-9d0f-522fb0563cf3.png)

## Macam-macam gerbang logika

### AND

![image](https://user-images.githubusercontent.com/59218445/216821081-960d4032-fb06-413e-bf30-3f726b7d30f0.png)

### OR

![image](https://user-images.githubusercontent.com/59218445/216821106-17fc9917-a950-44a6-943d-f97b536b5c2e.png)

### NOT

![image](https://user-images.githubusercontent.com/59218445/216821118-3c23fea4-72bf-49a0-9b42-6831ae3ccc39.png)

### NAND

![image](https://user-images.githubusercontent.com/59218445/216821141-0ab8b633-382e-41c0-a386-a16f4ce00d72.png)

### NOR

![image](https://user-images.githubusercontent.com/59218445/216821164-a87dbac9-82b1-44f1-89a3-1ee31cb50042.png)

### XOR

![image](https://user-images.githubusercontent.com/59218445/216821181-b04fdb01-2846-46d5-b9c0-aac19e02adcc.png)

### XNOR

![image](https://user-images.githubusercontent.com/59218445/216821199-29a51f76-960a-4e36-bd62-eb080bfade71.png)


## Contoh

**Buatlah Tabel Kebenaran untuk fungsi logika pada titik C, D dan Q pada sirkuit berikut serta identifikasi gerbang logika tunggal yang dapat digunakan untuk mengganti seluruh rangkaian tersebut.**

![image](https://user-images.githubusercontent.com/59218445/216824880-51d5af5d-4184-461c-bb4b-8e10a39aff91.png)

Dari gambar rangkaian diatas dapat kita ketahui bawah terdapat 3 gerbang yaitu gerbang NAND 2-input, gerbang EX-OR 2-input dan terakhir gerbang EX-NOR 2-input pada bagian output. 

Karena hanya ada 2 input ke sirkuit A dan B, maka ada 4 kemungkinan kombinasi input (22) yaitu : 0-0, 0-1, 1-0 dan 1-1. Berdasarkan kombinasi input tersebut maka akan dibuat tabel kebenaran

![image](https://user-images.githubusercontent.com/59218445/216824896-b92876cd-30d4-4ebf-a049-e019c63fd800.png)

Dari tabel kebenaran di atas, kolom C mewakili fungsi keluaran yang dihasilkan oleh gerbang NAND, sedangkan kolom D mewakili fungsi keluaran dari gerbang Ex-OR. Dari kedua ekspresi output ini kemudian menjadi kondisi input untuk gerbang Ex-NOR.

Dapat dilihat dari tabel kebenaran bahwa output di Q akan bernilai 1 apabila salah satu dari dua input A atau B berada di logika 1. Satu-satunya tabel kebenaran yang memenuhi kondisi ini yaitu tabel kebenaran gerbang OR. Oleh karena itu, seluruh rangkaian di atas dapat diganti dengan gerbang OR 2 input.