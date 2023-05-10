# Teori Singkat
Stack adalah struktur data yang menyimpan kumpulan elemen secara linear. **Stack mengikuti prinsip Last-In-First-Out (LIFO)**, yang berarti elemen terakhir yang ditambahkan ke stack akan menjadi elemen pertama yang dihapus. Stack memiliki dua operasi utama: push, yang menambahkan elemen ke bagian atas stack, dan pop, yang menghapus elemen teratas dari stack.

Dalam ilmu komputer, stack banyak digunakan untuk menyimpan frame data pemanggilan fungsi di dalam memori. Ketika sebuah fungsi dipanggil, sebuah frame baru ditambahkan ke stack, yang berisi variabel lokal dan data terkait fungsi tersebut. Ketika fungsi selesai, frame-nya dihapus dari stack dan kontrol dikembalikan ke fungsi yang memanggilnya.

![Stack dengan Array](https://scaler.com/topics/images/Java-Stack-Implementation-using-Arrays.jpeg)

Di dalam bahasa C, stack dapat diimplementasikan menggunakan **array atau linked list**. Implementasi berbasis array menggunakan array berukuran tetap untuk menyimpan elemen-elemen stack, sementara implementasi berbasis linked list menggunakan linked list yang dialokasikan secara dinamis untuk menyimpan elemen-elemen tersebut.

![Operasi dalam Stack](https://www.scaler.com/topics/media/Stack-in-Java.jpeg)

Implementasi stack dalam bahasa C melibatkan definisi struct yang merepresentasikan stack, dan penulisan fungsi-fungsi yang melakukan operasi push, pop, peek, dan operasi stack lainnya pada struct tersebut. 

# Praktikum Stack dengan Array

Apabila Gambar bermasalah bisa akses [di sini](https://docs.google.com/document/d/1C6SrkOa709u-MgHcavBKxMmjGTaf6Vh9j6V_e9nIJtk/edit?usp=sharing)

## 1. Membuat Stack dengan Struct 
![](https://i.ibb.co/0FVdYkh/image.png)

## 2. Menginsisialisasi Stack Kosong
![](https://i.ibb.co/DrwhPyr/image.png)

## 3. Membuat Fungsi isEmpty, isFull, dan Peek
![](https://i.ibb.co/tzN4zm1/image.png)

## 4. Operasi dalam Stack (Push & Pop)
![](https://i.ibb.co/zXrvMZL/image.png)

## 5. Membuat Fungsi Print Stack
![](https://i.ibb.co/gTcn90v/image.png)

## 6. Membuat Fungsi Main
![](https://i.ibb.co/vvhX8Bt/image.png)

# Latihan 
> Note : Kerjakan di saat praktikum

Buatlah sebuah stack untuk membalikan karakter dalam String. 
Contoh : 
```
Input	: hallo
Output	: ollah
```

Kumpulkan [di sini](https://docs.google.com/forms/d/e/1FAIpQLSfjmXy0yepypoVTZ2PNVUwEVId-_5RaybP4czK5TWvCT_V1GA/viewform?usp=sf_link).