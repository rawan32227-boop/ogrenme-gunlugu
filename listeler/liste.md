# C++ Bagli Liste (Linked List) Temelleri

## Nerede karşılaştım?
Veri yapıları dersinde bellek yönetimini ve dinamik düğüm ekleme işlemlerini incelerken karşılaştım.

## Ne öğrendim?
Bağlı listede her düğümün veri ve sonraki düğümün adresini tuttuğunu, başa ekleme işleminin O(1) zamanda yapılabildiğini öğrendim.

## Örnek
struct Node {
    int data;
    Node* next;
};

void pushFront(Node*& head, int val) {
    Node* n = new Node{val, head};
    head = n;
}

## Kaynak
[cplusplus.com - Pointers](https://cplusplus.com/doc/tutorial/pointers/)
