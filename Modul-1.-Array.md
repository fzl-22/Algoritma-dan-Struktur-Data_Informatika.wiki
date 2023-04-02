Pembahasan Materi :
1. Definisi Array
2. Mengapa Menggunakan Array?
3. Kekurangan dan Kelebihan menggunakan array
4. Pendeklarasian Array 
- Array 1 Dimensi 
- Array 2 Dimensi 
- Array Multidimensi
5. Mengubah nilai dalam Array 

# **Apa itu Array?**

![Array](https://media.geeksforgeeks.org/wp-content/cdn-uploads/gq/2015/05/Arrays.png)

Array adalah variabel yang dapat menyimpan beberapa nilai. Array merupakan kumpulan item data serupa yang disimpan di lokasi memori yang berdekatan dan elemen dapat diakses secara acak menggunakan indeks array. Array dapat digunakan untuk menyimpan koleksi tipe data primitif seperti int, float, double, char, dll dari jenis tertentu.  Array dapat dibayangkan seperti gedung yang mempunyai no ruangan masing-masing. Array biasanya digunakan untuk mengatasi penggunaan variabel banyak dengan tipe data yang sama. Misalnya, jika Anda ingin menyimpan 100 bilangan bulat, Anda dapat membuat array untuk itu.
 
# **Mengapa menggunakan Array?**
Kita dapat menggunakan variabel normal (var1, var2, var3, ..) ketika kita menggunakan data/objek yang kecil, tetapi jika kita ingin menggunakan data dengan jumlah yang banyak akan menjadi sulit untuk mengelolanya dengan variabel normal. Ide array adalah untuk mewakili banyak contoh dalam satu variabel. Misal membuat satu array berisi nilai integer bilang 1 - 100 lebih mudah dikelola daripada mengelola var1 - var100.

# **Kelebihan dan Kekurangan Penggunaan Array** 
![Perbandingan dengan Variable normal](https://media.geeksforgeeks.org/wp-content/cdn-uploads/20220728175227/Need-for-array.png)

## Kelebihan 
1. Code Optimization: kita dapat mengambil atau mengurutkan data secara efisien.
2. Easy to Access: Kita bisa mendapatkan data apa pun yang terletak di posisi indeks.
## Kekurangan
1. Size Limit : Kita hanya dapat menyimpan ukuran elemen tetap dalam array. Ukuran itu tidak bisa bertambah saat runtime*.

> *Compile-time adalah waktu di mana kode diubah menjadi kode yang dapat dieksekusi sedangkan runtime adalah waktu di mana kode yang dapat dieksekusi mulai berjalan.

# Mendeklarasikan Array 

## Array 1 Dimensi
Array satu dimensi adalah array yang mempunyai satu nilai indeks. Setiap indeks digunakan untuk mengakses isi array tersebut. Bentuk umum array satu dimensi sebagai berikut : 

```C
dataType arrayName[arraySize];
```
misalnya : 
```c
float iniArray[10]
```
keterangan  : 
1. dataType disesuaikan dengan isi array 
2. arrayName sesuai aturan penamaan variabel 
3. arraySize merupakan ukuran array harus bernilai integer 
4. Indeks array dimulai dari 0

Namun ada beberapa cara lainnya untuk mendeklarasikan array : 
```C
#include <stdio.h>
  
int main(void)
{    
    // 1. Deklarasi Array dengan menspesifikasikan ukuran array
    int arr1[10];
    // Deklarasi ukuran array dengan menggunakan variable
    int n = 10;
    int arr2[n];

    //2. Deklarasi Array dengan menginisialisasi elemen
    int arr3[] = { 10, 20, 30, 40};
    //Compiler akan membuat array berukuran 4, dengan cara ini ukuran dan elemen array telah dispesifikasi
	
    //3. Deklarasi array dengan menentukan ukuran dan menginisialisasi elemen
    int arr4[6] = { 10, 20, 30, 40 };
    //Compiler akan membuat array berukuran 6, dan akan mengisi indeks 0 - 3 dengan elemen yang ada
    //Index 4 - 5 akan di deklarasikan sebagai 0 
    // seperti "int arr[] = {10, 20, 30, 40, 0, 0}"
    
    printf("Nilai arr4 pada %i", arr4[4]);
    return (0);
}
```
> Jangan lupa index array **dimulai dari 0** 

Hasil dari kode di atas akan menampilkan hasil sebagai berikut : 
```
Nilai arr4 pada index 4 adalah 0
```




