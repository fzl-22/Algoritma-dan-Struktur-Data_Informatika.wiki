# Double Linked List

## # Pengertian Double Linked List:
Double linked list adalah linked list yang masing-masing elemennya memiliki 2 suksesor, yaitu Suksesor yang menunjuk pada elemen sebelumnya (Prev) dan suksesor yang menunjuk pada sesudahnya (Next).

## # Komponen dalam Double Linked List:
![1](https://github.com/fzl-22/Algoritma-dan-Struktur-Data_Informatika/assets/95136052/45b67469-c241-42f2-868f-e245f3a64b6e)

* First : Pointer pada list yang menunjukan pada elemen pertama list.
* Last : Pointer pada list yang menunjuk pada elemen terakhir list.
* Next : Pointer pada elemen sebagai suksesor yang menunjuk pada elemen didepannya.
* Prev : Pointer pada elemen sebagai suksesor yang menunjukan pada elemen dibelakangnya.

## # Keuntungan dari Double Linked List dibandingkan dengan singly linked list:
* Double Linked List dapat di-traverse (dilalui) baik secara maju (forward) maupun mundur (backward).
* Operasi penghapusan (delete) pada Double Linked List lebih efisien jika diberikan sebuah pointer ke node yang akan dihapus.
* Kita dapat dengan cepat menyisipkan (insert) sebuah node baru sebelum node yang diberikan.
* Pada single linked list, untuk menghapus sebuah node, diperlukan pointer ke node sebelumnya. Untuk mendapatkan node sebelumnya ini, kadang-kadang list harus dilalui. Pada Doubly Linked List, kita dapat mendapatkan node sebelumnya menggunakan pointer previous.

## # Kekurangan dari Double Linked List dibandingkan dengan singly linked list adalah:
* Setiap node pada Double Linked List membutuhkan ruang ekstra untuk menyimpan pointer previous.
* Semua operasi pada Double Linked List membutuhkan pointer previous tambahan yang harus dipelihara. Sebagai contoh, pada operasi penyisipan (insertion), kita perlu memodifikasi pointer previous bersama dengan pointer next. Sebagai contoh, pada fungsi-fungsi berikut untuk penyisipan pada posisi yang berbeda, kita membutuhkan 1 atau 2 langkah tambahan untuk mengatur pointer previous.

## # Aplikasi dari Doubly Linked List:
* Fungsi redo dan undo dalam perangkat lunak.
* Navigasi maju dan mundur dalam browser.
* Untuk sistem navigasi di mana navigasi maju dan mundur diperlukan.

## # Operasi pada Double Linked List
Beberapa operasi yang biasanya ada di dalam sebuah double linked list pada dasarnya sama dengan yang ada di dalam single linked list.

### 1. Create Node
```c
//create node
struct node{
    struct node *prev;
    int data;
    struct node *next;
};

typedef struct node node;

node *pHead = NULL;

//alokasi node
node *alokasiNodeBaru(){
    node *pNew = NULL;
    pNew = (node*) malloc(sizeof(node));
    return (pNew);
}
```

### 2. Insert First
![2](https://github.com/fzl-22/Algoritma-dan-Struktur-Data_Informatika/assets/95136052/d2087dab-3062-49f6-827d-727c06d19a09)

```c
void insertFirst(node *pNew){
  printf("Masukkan Bilangan: ");
  scanf("%d", &pNew->data);

  if(pHead == NULL){
    pNew->prev = pHead;
    pNew->next = pHead;
    pHead = pNew;
  } else {
    pNew->prev = pHead;
    pNew->next = pHead;
    pHead->prev = pNew;
    pHead = pNew;
  }
}
```

### 3. Insert Last
![3](https://github.com/fzl-22/Algoritma-dan-Struktur-Data_Informatika/assets/95136052/78d9dff1-0786-4e62-91e0-b864e771a32d)

```c
void inserLast(node *pNew){
    node *pEnd;
    pEnd = pHead;

    printf("Masukkan Nilai yang Ingin Ditambahkan: ");
    scanf("%d", &pNew->data);

    while(pEnd->next != NULL){
        pEnd = pEnd->next;
    }

    pEnd->next = pNew;
    pNew->prev = pEnd;
    pNew->next = NULL;
}
```

### 4. Insert After
![4](https://github.com/fzl-22/Algoritma-dan-Struktur-Data_Informatika/assets/95136052/09c73c5f-3942-45e2-958a-c4b3fea1daae)

```c
void insertAfter(node *pNew){
    node *pWalker;
    pWalker=pHead;

    int nilai, sisip;

    printf("Masukkan Nilai yang Ingin Ditambahkan: ");
    scanf("%d", &pNew->data);

    printf("Data Disisipkan Setelah Nilai: ");
    scanf("%d", &sisip);

    while(pWalker!=NULL && pWalker->data!=sisip){
        pWalker=pWalker->next;
    }

    if(pWalker==NULL){
        printf("\nData Tidak Ditemukan");
        getch();
    } else if (pWalker->data == sisip){
        pNew->next = pWalker->next;
        pWalker->next->prev = pNew;
        pWalker->next = pNew;
        pNew->prev = pWalker;
    } else {
        while(pWalker->next != NULL){
            pWalker = pWalker->next;
        }
        pWalker->next = pNew;
        pNew->prev = pWalker;
        pNew->next = NULL;
    }

}
```

### 5. Delete First
![5](https://github.com/fzl-22/Algoritma-dan-Struktur-Data_Informatika/assets/95136052/35d7465a-5aa2-4b39-8a80-c81e726cc0c4)

```c
void deleteFirst(){
    node *pHapus;

    if(pHead->next == NULL){
        pHead = NULL;
    } else {
        pHapus = pHead;
        pHead = pHead->next;
        pHead->prev = NULL;

        free(pHapus);
    }
}
```

###  6. Delete Last
![6](https://github.com/fzl-22/Algoritma-dan-Struktur-Data_Informatika/assets/95136052/e67ab63d-19cb-4848-9b37-ff837f13b019)

```c
void deleteLast(){
    node *pEnd;
    pEnd = pHead;

    if(pHead->next == NULL){
        pHead = NULL;
    } else {
        while(pEnd->next != NULL){
            pEnd = pEnd->next;
        }
        pEnd->prev->next = NULL;
        free(pEnd);
    }
}
```

### 7. Delete After
![7](https://github.com/fzl-22/Algoritma-dan-Struktur-Data_Informatika/assets/95136052/ea701f88-22b5-4846-8841-736a1c03882b)

```c
void deleteAfter(){
    node *pCari;
    int hapus;

    pCari = pHead;

    printf("head: %d", pHead->data);

    printf("Masukkan Bilangan yang Ingin Dihapus: ");
    scanf("%d", &hapus);

    while(pCari != NULL && pCari->data != hapus){
        pCari = pCari->next;
        printf("%d", pCari->data);
    }
    system("pause");
    if(pCari == NULL){
        printf("\nData Tidak Ditemukan");
        getch();
    } else if(pHead->next == NULL) {
        pHead = NULL;
    } else if (pCari == pHead){
        pCari = pHead;
        pHead = pHead->next;
        pHead->prev = NULL;

        free(pCari);
    } else if(pCari->next == NULL){
        pCari->prev->next = NULL;
        free(pCari);
    } else {
        pCari->prev->next = pCari->next;
        pCari->next->prev = pCari->prev;

        free(pCari);
    }
}
```

### 8. View
```c
void View(){
    node *pWalker = pHead;
    int i=1;

    if(pWalker == NULL){
        printf("\n[DATA KOSONG]");
    } else {
        printf("\n");
        while(pWalker != NULL){
            printf("[%d] ", pWalker->data);
            i++;
            pWalker = pWalker->next;
        }
    }
}
```

### 9. Main Program
```c
int main()
{
    node *pNew;
    int pilih, bil;

    do{
        system("cls");
        View();
        printf("\n\n");
        printf("------------ MENU ------------");
        printf("\n1. Insert First");
        printf("\n2. Insert Last");
        printf("\n3. Insert After");
        printf("\n4. Delete First");
        printf("\n5. Delete Last");
        printf("\n6. Delete After");
        printf("\n7. Exit");

        printf("\nPilihan: ");
        scanf("%d", &pilih);

        if(pilih == 1){
            pNew = alokasiNodeBaru();
            insertFirst(pNew);
        } else if (pilih == 2){
            pNew = alokasiNodeBaru();
            inserLast(pNew);
        } else if (pilih == 3){
            pNew = alokasiNodeBaru();
            insertAfter(pNew);
        } else if(pilih == 4){
            deleteFirst();
        } else if(pilih == 5){
            deleteLast();
        } else if (pilih == 6){
            deleteAfter();
        }
    } while (pilih != 7);

    printf("\n");
    return 0;
}
```

## # Soal Latihan
Kerjakan Praktikum diatas lalu tambahkan menu cari data.

Input: 5

Output: Data Ditemukan/Data Tidak Ditemukan

![8](https://github.com/fzl-22/Algoritma-dan-Struktur-Data_Informatika/assets/95136052/d4c7494c-487e-4d59-b37f-877e8483c4a4)

Kuis: https://forms.gle/iXGfrkvatHMLBWAY6
