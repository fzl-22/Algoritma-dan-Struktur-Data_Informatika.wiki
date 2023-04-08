# 1. Pointer
## 1.1 Definisi Pointer
Setiap variabel yang dideklarasikan dalam bahasa C atau pemgrograman lainnya memiliki alamat memori, hal tersebut dikarenakan setiap variabel yang didekalrasikan akan dilakukan alokasi memori pada RAM untuk menyimpan nilai dari variabel tersebut. Untuk membuktikan bahwa setiap variabel memiliki alamat memori maka kita dapat menampilkannya dengan menggunakan tanda `&` pada sebuah variabel.

Contoh:
```C
int a = 0;
printf("nilai  a = %d\n",a);
printf("alamat a = %d\n",&a);
```

Kemudian, jika kita dapat mengambil alamat memori coba bayangkan apa yang terjadi jika kita menggunakan alamat memori sebagai sebuah value di dalam variabel lain? dalam kasus tersebut terdapat sebuah variabel yang unik yang disebut `variabel pointer`.

Pointer adalah sebuah variabel yang berisikan `alamat memori` dari variabel tertentu. Dengan berisikan alamat memori sebuah variabel lain pointer memiliki kemampuan untuk **mengakses dan memanipulasi** value yang tersimpan di dalam alamat memori yang variabel pointer simpan. Kemampuan tersebut seakan akan variabel pointer menunjuk atau melakukan `pointing` ke sebuah variabel lain untuk dilakukan operasi dan diakses, oleh karena itu variabel ini disebut `pointer`. Berikut ilustrasi dari pointer:

![](https://static.javatpoint.com/cpages/images/pointer.png)

## 1.2 Menggunakan Pointer
Untuk menggunakan pointer dapat dilakukan dengan mendeklarasikan variabel pointer tersebut. Namun, terdapat perbedaan dalam pendeklarasian variabel biasa dengan variabel pointer. Dalam variabel pointer dikenal operator asterisk `(*)` dan ampersand `(&)`. Operator asterisk memberikan kemampuan variabel pointer untuk mengakses alamat memori yang disimpan sehingga didapatkan nilai yang disimpan dalam alamat memori tersebut.

Adapun penggunaan dari 2 operator tersebut dapat dilihat dalam contoh pendeklarasian variabel pointer berikut:
```C
int x = 100;
int *ptr = &x; // --> variabel ptr
```


