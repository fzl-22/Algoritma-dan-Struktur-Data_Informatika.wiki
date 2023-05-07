# Teori Singkat

Stack adalah struktur data yang menyimpan kumpulan elemen secara linear. **Stack mengikuti prinsip Last-In-First-Out (LIFO)**, yang berarti elemen terakhir yang ditambahkan ke stack akan menjadi elemen pertama yang dihapus. Stack memiliki dua operasi utama: push, yang menambahkan elemen ke bagian atas stack, dan pop, yang menghapus elemen teratas dari stack.

Dalam ilmu komputer, stack banyak digunakan untuk menyimpan frame data pemaggilan fungsi di dalam memori. Ketika sebuah fungsi dipanggil, sebuah frame baru ditambahkan ke stack, yang berisi variabel lokal dan data terkait fungsi tersebut. Ketika fungsi selesai, frame-nya dihapus dari stack dan kontrol dikembalikan ke fungsi yang memanggilnya.

Di dalam bahasa C, stack dapat diimplementasikan menggunakan **array atau linked list**. Implementasi berbasis array menggunakan array berukuran tetap untuk menyimpan elemen-elemen stack, sementara implementasi berbasis linked list menggunakan linked list yang dialokasikan secara dinamis untuk menyimpan elemen-elemen tersebut.

Implementasi stack dalam bahasa C melibatkan definisi struct yang merepresentasikan stack, dan penulisan fungsi-fungsi yang melakukan operasi push, pop, peek, dan operasi stack lainnya pada struct tersebut. 

# Praktikum Stack dengan Array

## 1. Membuat Stack dengan Struct 
```C

// Stack implementation module in C

#include <stdio.h>
#include <stdlib.h>

#define MAX_STACK_SIZE 5

// Mendefinisikan Stack dengan Struct
typedef struct Stack {
    int data[MAX_STACK_SIZE];
    int top;
} Stack;
```
## 2. Menginsisialisasi Stack Kosong

```C
// membuat stack kosong
void createEmptyStack(Stack *stack) {
    stack->top = -1;
}
```
## 3. Membuat Fungsi isEmpty, isFull, dan Peek
```C
// Menegecek apakah Stack Kosong atau Tidak
int isEmpty(Stack *stack) {
    return stack->top == -1;
}

// Mengecek apakah stack penuh atau tidak
int isFull(Stack *stack) {
    return stack->top == MAX_STACK_SIZE - 1;
}
// Mengecek Elemen Top dalam Stack tanpa Menghapus elemen tersebut dari stack
int peek(Stack *stack) {
    if (isEmpty(stack)) {
        printf("Stack is empty\n");
        return -1;
    }
    return stack->data[stack->top];
}
```
## 4. Operasi dalam Stack (Push & Pop)
```C
// Memasukkan Elemen ke dalam Stack
void push(int value) {
    if (top >= MAX_SIZE - 1) {
        printf("Error: Stack penuh!\n");
    } else {
        top++;
        stack[top] = value;
        printf("Nilai %d telah ditambahkan ke dalam stack.\n", value);
    }
}

// Menarik / Menghapus elemen paling atas (top)
void pop() {
    if (top < 0) {
        printf("Error: Stack kosong!\n");
    } else {
        int value = stack[top];
        top--;
        printf("Nilai %d telah dihapus dari stack.\n", value);
    }
}
```
## 5. Membuat Fungsi Print Stack
```C
// Print the elements of the stack
void printStack(Stack *stack) {
    if (isEmpty(stack)) {
        printf("Stack is empty\n");
        return;
    }
    printf("Stack: ");
    for (int i = stack->top; i >= 0; i--) {
        printf("%d ", stack->data[i]);
    }
    printf("\n");
}
```
## 6. Membuat Fungsi Main
```C
// Main function for testing the stack
int main() {
    int choice, value;
   while (1) {
        display();
        printf("\nMenu Stack\n");
        printf("1. Push\n");
        printf("2. Pop\n");
        printf("3. Keluar\n");
        printf("Pilihan anda: ");
        scanf("%d", &choice);
        switch(choice) {
            case 1:
                printf("Masukkan nilai yang akan ditambahkan: ");
                scanf("%d", &value);
                push(value);
                break;
            case 2:
                pop();
                break;
            case 3:
                printf("Terima kasih!\n");
                return 0;
            default:
                printf("Error: Pilihan tidak valid!\n");
        }
    }
}
```
