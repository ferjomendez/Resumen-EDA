# Estructuras de Datos y Algoritmos: Árboles y Grafos

A continuación se presenta toda la información recopilada de los documentos, estructurada detalladamente en formato Markdown.

## 1. Conceptos Básicos de Árboles
Un árbol es una estructura de datos compuesta por diversos elementos [1]. Sus principales componentes y conceptos son:

*   **Nodo**: Cada uno de los elementos del árbol que no son conexiones [2].
*   **Arista**: Relación que une dos nodos, usualmente representada por flechas [3].
*   **Raíz**: Es el único nodo que no tiene padre (por ejemplo, el nodo inicial desde donde parte el árbol) [4].
*   **Hoja**: Un nodo hoja es aquel que no tiene hijos [5].
*   **Hermanos**: Dos o más nodos que tienen el mismo padre [6].
*   **Primos**: Se les llama nodos primos a los hijos de dos hermanos [7].
*   **Descendencia**: Se dice que un nodo es descendiente de otro cuando se puede llegar a él a través de los caminos (flechas) del árbol [8].
*   **Profundidad**: Es la distancia desde cada nodo al nodo raíz, en términos de aristas [9].
*   **Camino**: Es la secuencia de nodos y aristas que conectan un nodo con su descendiente [10].
*   **Altura**: Es el número de aristas entre un nodo y la hoja más lejana alcanzable. Todos los nodos tienen altura, a excepción de las hojas [11].

---

## 2. Árboles Binarios (Binary Trees)
Son árboles en donde cada nodo tiene **entre 0 y 2 hijos** [12].
*   **Composición**: Cada nodo contiene uno o varios datos, un puntero al hijo izquierdo y un puntero al hijo derecho [12].

### Implementación en C
La estructura básica de un nodo en C se define de la siguiente manera [3]:
```c
#include <stdio.h>
#include <stdlib.h>

struct node{
    int data;
    struct node *left;
    struct node *right;
};
```

Para crear y agregar nodos manualmente de forma básica [4]:
```c
int main(){
    struct node *root = NULL;
    struct node *tmp = (struct node *)malloc(sizeof(struct node));
    tmp->data = 0;
    tmp->left = NULL;
    tmp->right = NULL;
    root = tmp;

    // Agregar un nodo a la izquierda
    tmp = (struct node *)malloc(sizeof(struct node));
    tmp->data = 2;
    tmp->left = NULL;
    tmp->right = NULL;
    root->left = tmp;

    // Agregar un nodo a la derecha
    tmp = (struct node *)malloc(sizeof(struct node));
    tmp->data = 7;
    tmp->left = NULL;
    tmp->right = NULL;
    root->right = tmp;
}
```

### Recorridos Típicos en Árboles Binarios
Para mostrar y recorrer los nodos de un árbol existen tres recorridos principales (donde R = raíz, I = Sub-árbol izquierdo, D = Sub-árbol derecho) [5]:
1.  **Preorden**: R, I, D [5].
2.  **Inorden**: I, R, D [5].
3.  **Postorden**: I, D, R [5].

Función recursiva de ejemplo para mostrar nodos [5]:
```c
void show_nodes(struct node *root){
    if(root->left != NULL) show_nodes(root->left);
    printf("%i ",root->data);
    if(root->right != NULL) show_nodes(root->right);
}
```

---

## 3. Árboles Binarios de Búsqueda (BST)
El Árbol Binario de Búsqueda (Binary Search Tree) es una variación que busca mantener un orden para disminuir la complejidad temporal [11, 12].
*   **Regla principal**: Todos los elementos a la izquierda de un nodo (hijos, nietos, etc.) son **menores** que él, y todos los elementos a la derecha son **mayores** [12].
*   La creación de un nodo es exactamente igual que en un árbol binario estándar [8].

### Inserción en un BST
Para agregar un nodo en un BST, se evalúa si el dato es menor o mayor que el nodo actual, navegando recursivamente hasta encontrar una posición vacía (`NULL`) [10]:
```c
struct node* insert(struct node* node, int data) {
    if (node == NULL) return newNode(data);
    if (data < node->data)
        node->left  = insert(node->left, data);
    else if (data > node->data)
        node->right = insert(node->right, data);
    return node;
}
```

### Eliminación de un Nodo en un BST
Existen distintas reglas según el nodo que se desee eliminar [6]:
1.  Si el nodo es **hoja**, simplemente se elimina [6].
2.  Si el nodo tiene **un hijo**, se elimina y su posición es tomada por su hijo [6].
3.  Si el nodo tiene **más de dos hijos**, hay varias opciones que buscan mantener la altura del árbol:
    *   El nodo eliminado es reemplazado por el elemento más profundo de la derecha [6].
    *   El nodo eliminado es reemplazado por el elemento más profundo de la izquierda [7].

Código auxiliar para encontrar el valor máximo de un sub-árbol [9]:
```c
struct node * maxValueNode(struct node* node) {
    struct node* it = node;
    while (it && it->right != NULL) {
        it = it->right;
    }
    return it;
}
```

### Ejemplos de Recorridos (Ejercicios Prácticos)
Dado un árbol BST con raíz 45, hijos 20 y 70, etc. [13, 14]:
*   **InOrder**: 5, 10, 15, 20, 25, 30, 35, 45, 55, 60, 65, 70, 80, 85, 90 [15].
*   **PreOrder**: 45, 20, 10, 5, 15, 30, 25, 35, 70, 60, 55, 65, 85, 80, 90 [14].
*   Otro ejemplo con PostOrder: 7, 15, 12, 26, 29, 41, 34, 18, 60, 74, 67, 88, 95, 91, 82, 50 [16].

---

## 4. Árboles AVL (Adelson-Velsky and Landis)
Son Árboles Binarios de Búsqueda **auto-balanceados** [9]. Permiten balancear el árbol tanto en la inserción como en el borrado, asegurando que la complejidad temporal sea la más pequeña posible [10, 11].
*   **Condición de balanceo**: Las alturas de los dos hijos (sub-árboles) de cualquier nodo tienen una diferencia de **a lo más 1** [10, 17, 18].

### Rotaciones AVL
Al agregar un nodo como en un BST normal, se revisa la diferencia de alturas. Si el balance se rompe, se debe rotar el sub-árbol hacia la izquierda o derecha según corresponda [10].

Existen rotaciones simples y dobles:
*   **Rotación doble izquierda-derecha (LR)**: Consiste en hacer primero una rotación simple a la izquierda en el hijo izquierdo, y luego una rotación simple a la derecha en el nodo raíz [19].
```c
RotarDobleIzquierdaDerecha(AVL A){
    A->izq = RotarSimpleIzquierda(A->izq);
    A = RotarSimpleDerecha(A);
    return A;
}
```
*   **Rotación doble derecha-izquierda (RL)**: Consiste en hacer primero una rotación simple a la derecha en el hijo derecho, y luego una rotación simple a la izquierda en el nodo raíz [19].
```c
RotarDobleDerechaIzquierda(AVL A){
    A->der = RotarSimpleDerecha(A->der);
    A = RotarSimpleIzquierda(A);
    return A;
}
```

*Ejemplos de creación de árboles AVL* [16, 20]:
*   Al insertar: 4, 61, 6, 40, 91, 79, 76, 75, 51, 83, 22.
    *   Insertar 6: Caso RL en nodo 4.
    *   Insertar 79: Caso RR en nodo 6 (Rotación simple izquierda).
    *   Insertar 76: Caso LL en nodo 91 (Rotación simple derecha).
*   Al insertar: 74, 46, 59, 35, 85, 71, 78, 94, 1, 50, 95.
    *   Insertar 59: Caso LR en nodo 74.
    *   Insertar 1: Caso LL en nodo 46.
    *   Insertar 95: Caso RR en nodo 74.

**Comparativa general**: Un Árbol AVL no siempre será "mejor" que uno sin balancear de manera absoluta, ya que depende del caso de uso. Las operaciones de inserción pueden tomar más tiempo en un AVL debido a las rotaciones requeridas para mantener el balance, pero compensan haciendo las búsquedas más rápidas y consistentes [21, 22].

---

## 5. Grafos y sus Algoritmos

### Conceptos de Grafos
*   Buscar una conexión en una **lista de adyacencia** tiene una complejidad algorítmica de **$O(n)$** (o depende del largo de la lista particular del nodo) [23, 24].

### Algoritmos para Árbol de Expansión Mínima (MST)
El objetivo de un Árbol de Expansión Mínima es conectar todos los nodos de un grafo sin formar ciclos, minimizando la suma del peso de las aristas [25, 26]. 
Tanto el algoritmo de Prim como el de Kruskal se usan para este propósito, pero pueden comportarse distinto en caso de empates de peso: Kruskal siempre generará el mismo *spanning tree*, mientras que Prim puede variar dependiendo del nodo desde el cual se inicie el algoritmo [27, 28].

1.  **Algoritmo de Kruskal**: Se seleccionan secuencialmente las aristas de menor peso global, siempre y cuando no formen un ciclo en el árbol parcial que se está construyendo [29, 30].
2.  **Algoritmo de Prim**: Se comienza en un nodo arbitrario y, en cada paso, se selecciona la arista de menor peso que conecta un nodo del árbol parcial con un nodo fuera de él [30, 31].
    *   Ejemplo de recorrido Prim: Se utiliza una tabla con atributos `{distancia, padre}`, donde la distancia representa el menor peso desde el árbol construido al nodo en cuestión [30]. 
    *   *Ejemplo de resultado de MST*: Aristas seleccionadas `{A−C, C−E, A−B, B−D, E−F, F−G, G−H}` dando un costo total de 37 [30, 31].

### Algoritmo de Dijkstra
Sirve para encontrar los **caminos más cortos (mínimos)** desde un nodo origen (por ejemplo, el nodo A) hacia todos los demás nodos de un grafo [25, 26, 31]. 
*   Utiliza una tabla iterativa que actualiza el conjunto de nodos visitados y un arreglo de tuplas de la forma `{distancia_acumulada, nodo_padre, visitado}` [32, 33]. 
*   En cada iteración, se selecciona el nodo no visitado con la distancia acumulada más pequeña, y se exploran sus vecinos para relajar (minimizar) sus distancias desde el origen [32].
