# VARIABLE, TIPE DATA DAN OPERATOR

## Variable
Variable adalah blok memori yang memiliki nama atau identifier. 

Variable dapat dirubah selama waktu ekseksi atau runtime.

Variable digunakan untuk memudahkan programmer dalam menyimpan atau memanipulasi data pada program.

![alt text](image/variable-initialization.png)

### Tipe Data
Tipe data pada variable adalah penentu data apa yang digunakan pada suatu varible 

Tipe data menentukan berapa banyak blok data yang diperlukan oleh variable

Tipe data yang pasti ada hampir di tiap bahasa pemrograman adalah
- String (Text) 
- Integer (Bilangan Bulat)
- Float (Bilangan Desimal)
- Boolean (True atau False)

<hr>

### Deklarasi
Deklarasi

``` C
<tipe-data> <nama-variabel>

int angka;

char[] string;
```

### Inisialisasi

``` C
<tipe-data> <nama-variabel> = <data>

int angka = 16;

char[] string = "Charles";
```

<hr>

### Name Convention

1. Mempunyai makna

```C
int alaiqwiojq; // Salah
int angka; // Benar
```

2. Menjelaskan data yang disimpan oleh variable

```C
char[] angka = "lorem ipsum"; // Salah
char[] lorem_text = "lorem ipsum"; // Benar
```

3. Jangan cuma satu huruf aja

```C
int k = (2 * p) + (2 * l); // Salah

int keliling = (2 * panjang) + (2 * lebar); // Benar
```

4. Hindari penggunaan kata reserved keyword pada variable

```C
int double = 2;
```

5. Hindari kata singkatan

```C
char[] lt = "lorem ipsum"; 
```

6. Gunakan camelCase untuk Fungsi

7. Gunakan snake_case untuk Variable

```C
void namaFungsi(){
    ...
}

int nama_variable;
```

<hr>

### Local Variable
Local Variable adalah variable yang dideklarasikan atau diinisialisasi di dalam blok kode dan hanya bisa diakses di dalam blok tersebut saja

### Global Variable
Global Variable adalah variable yang dideklarasikan atau diinisialisasi di luar blok kode dan bisa diakses di mana saja di seluruh kode tersebut

<hr>

## Operator
Operator adalah simbol yang merepresentasikan suatu operasi baik itu operasi aritmatika, relasional, bitwise, atau logika.

### Operaotr Unary, Binary, Ternary

#### Operator Unary
Operator yang memakai satu operand saja

```
<operand><simbol-operator>
```
atau
```
<operand><nama-variable>
```

Contoh Operator Unary
```
-integer;

integer--;

!boolean;
```

#### Operator Binary
Operator yang memakai dua operand

```
<operand> <simbol-operator> <operand>
```

Contoh Operator Binary
``` C
int integer = 999;

int aritmatika = 78 * 90;
```

#### Operator Ternary
Operator yang memakai tiga operand. Operator Ternary disebut juga operator kondisional

```
<nama-variable> = <kondisi> ? <statement1> : <statement2>;
```

atau

```
<kondisi> ? <nama-variable> = <statement1> : <nama-variable> = <statement2>;
```

Contoh Operator Ternary
``` C
bool makan = (uang > 100rb) ? true : false;

bool makan;
(uang > 100rb) ? (makan = true) : (makan = false);
```
<hr>

### Operator Aritmatika
Operator untuk melakukan operasi matematika

| Nama Operator | Simbol Operator | 
|---|---|
| Penambahan | + | 
| Pengurangan | - | 
| Perkalian | * | 
| Pembagian | / | 
| Modulo | % | 
| Increment | ++ | 
| Decrement | -- | 
| Positif | + | 
| Negatif | - | 

### Operator Relasional
Operator untuk melakukan operasi relasional

| Nama Operator | Simbol Operator | 
|---|---|
| Sama Dengan | == | 
| Tidak Sama Dengan | != | 
| Lebih Kecil Dari | < | 
| Lebih Besar Dari | > | 
| Lebih Kecil Dari atau Sama Dengan | <= | 
| Lebih Besar Dari atau Sama Dengan | >= | 

### Operator Bitwise
Operator untuk melakukan operasi manipulasi bit

| Nama Operator | Simbol Operator | 
|---|---|
| Bitwise AND | & | 
| Bitwise OR | \| | 
| Bitwise XOR | ^ | 
| Bitwise NOT | ~ | 
| Geser ke Kiri (Left Shift) | << | 
| Geser ke Kanan (Right Shift) | >> | 

### Operator Logika
Operator untuk melakukan operasi logika

| Nama Operator | Simbol Operator | 
|---|---|
| Logical AND | && | 
| Logical OR | \|\| | 
| Logical NOT | ! | 

## Rekomendasi Bacaan
https://www.geeksforgeeks.org/dsa/variables-programming/
https://www.geeksforgeeks.org/c/operators-in-c/
https://www.geeksforgeeks.org/c/bitwise-operators-in-c-cpp/

## Rekomendasi Video Youtube
https://youtu.be/KJgsSFOSQv0?si=QJdmoKCoN5_VWnWO
https://youtu.be/rJrd2QMVbGM?si=YhbaWza_UiiyhPK2
