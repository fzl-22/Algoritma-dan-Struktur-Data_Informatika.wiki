# Definisi Single Linked List Circular
Pada pertemuan sebelumnya kita telah belajar mengenai single linked list dan pada pertemuan kali ini kita akan membahas mengenai pengembangan lebih lanjut dari single linked list tersebut yaitu circular single linked list.

![](https://media.geeksforgeeks.org/wp-content/uploads/CircularSinglyLinkedList.png)

Adapun single linked list circular sama adalah single linked list yang pada tailnya merujuk pada headnya sehingga seperti memutar kembali ke awal. Terdapat beberapa operasi yang berbeda algoritmanya dengan single linked list biasa. Adapun operasi operasi tersebut circular linked list memiliki perilaku yang berbeda dari single linked list karena tailnya bukan null melainkan head.

```C
#include <stdio.h>
#include <stdlib.h>

typedef struct Node
{
    int value;
    struct Node *next;
} Node;

Node *createNode()
{
    Node *newNode = malloc(sizeof(Node));
    printf("add value : ");
    scanf("%d", &(newNode->value));
    return newNode;
}
```
## Insert Last Node 
```C
Node *addNode(Node *node)
{
    Node *newNode = createNode();
    if (node == NULL)
    {
        newNode->next = newNode;
        node = newNode;
    }
    else
    {
        Node *tail = node;
        while (tail->next != node)
        {
            tail = tail->next;
        }
        tail->next = newNode;
        newNode->next = node;
    }
    return node;
}
```
## Delete First Node
```C
Node *DeleteLast(Node *node)
{
    Node *tail = node;
    while (tail->next->next != node)
    {
        tail = tail->next;
    }
    Node *tmp = tail->next;
    tail->next = node;
    free(tmp);
    return node;
}
```
## Traversal Node
```C
void TraversalNode(Node *node)
{
    if (node == NULL)
    {
        printf("[ ]\n");
    }
    else
    {
        Node *tail = node;
        while (tail->next != node)
        {
            printf("[%d] ", tail->value);
            tail = tail->next;
        }
        printf("[%d]\n", tail->value);
    }
}
```
## Inser First
```C
Node *InsertFirst(Node *node)
{
    Node *newNode = createNode();
    Node *tail = node;
    while (tail->next != node)
    {
        printf("[%d] ", tail->value);
        tail = tail->next;
    }
    tail->next = newNode;
    newNode->next = node;
    return newNode;
}
```
## Delete First
```C
Node *DeleteFirst(Node *node)
{
    Node *tail = node;
    while (tail->next != node)
    {
        printf("[%d] ", tail->value);
        tail = tail->next;
    }
    tail->next = node->next;
    free(node);
    return tail->next;
}
```
## Main Function
```C
int main()
{
    Node *head = NULL;
    int choice;
    do
    {
        TraversalNode(head);
        printf("Menu : \n");
        printf("1. Insert Node\n");
        printf("2. Insert First\n");
        printf("3. Delete First\n");
        printf("4. Delete Last\n");
        scanf("%d", &choice);
        if (choice == 1)
        {
            system("cls");
            head = addNode(head);
        }
        else if (choice == 2)
        {
            system("cls");
            head = InsertFirst(head);
        }
        else if (choice == 3)
        {
            system("cls");
            head = DeleteFirst(head);
        }
        else if (choice == 4)
        {
            system("cls");
            head = DeleteLast(head);
        }
        system("cls");
    } while (choice != 0);
}
```