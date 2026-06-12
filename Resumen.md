# Estructuras de Datos y Algoritmos: Árboles y Grafos

## 1. Estructuras Jerárquicas: Árboles Generales y Binarios

Un **árbol** es un Tipo de Dato Abstracto (TDA) jerárquico y no lineal utilizado para organizar información estructurada a través de elementos llamados **nodos** conectados por enlaces denominados **aristas**.

### Componentes Clave

- **Raíz:** Es el único nodo superior del árbol que no tiene un nodo padre.
- **Padre / Hijo:** Relación directa generada por una arista; la base es el padre y la punta de la flecha es el hijo.
- **Hoja:** Todo nodo terminal que carece por completo de hijos.
- **Hermanos:** Nodos que comparten exactamente el mismo padre.
- **Primos:** Nodos cuyos respectivos padres son hermanos entre sí.
- **Descendencia:** Conjunto de nodos alcanzables a través de los caminos del árbol.

### Métricas Estructuradas

- **Profundidad o Nivel:** Distancia medida en aristas desde el nodo raíz (la raíz se sitúa siempre en el Nivel 0).
- **Camino:** Secuencia contigua de nodos y aristas que conectan un nodo con un descendiente.
- **Altura:** Número de aristas entre un nodo y la hoja más lejana alcanzable.

## 2. Árboles Binarios y sus Recorridos

Un **árbol binario** es aquel donde cada nodo posee un límite estricto de entre 0 y 2 hijos (Hijo Izquierdo e Hijo Derecho).

- **Árbol Lleno (Full):** Estructura donde todos los nodos tienen exactamente 0 o 2 hijos (Materia visual de Clase Arboles.svg).
- **Árbol Completo (Complete):** Estructura donde todos los niveles están totalmente llenos, a excepción del último, el cual se completa de izquierda a derecha (Materia visual de Clase Arboles.svg).

### Métodos de Recorrido

Son algoritmos recursivos sistemáticos utilizados para visitar todos los nodos:

- **Preorden (R - I - D):** Se visita primero la Raíz, luego el subárbol Izquierdo y al final el Derecho.
- **Inorden (I - R - D):** Se recorre el subárbol Izquierdo, se procesa la Raíz y concluye con el Derecho.
- **Postorden (I - D - R):** Se procesa el subárbol Izquierdo, luego el Derecho y finalmente la Raíz.

## 3. Árboles Binarios de Búsqueda (ABB / BST)

Un **Árbol Binario de Búsqueda (ABB)** introduce una regla estricta de orden posicional para optimizar las operaciones de localización de datos:

- **Regla de Oro:** Para cualquier nodo, todos los elementos de su subárbol izquierdo deben ser **menores o iguales** a él, y todos los de su subárbol derecho deben ser **mayores**.
- **Propiedad del Inorden:** Al ejecutar un recorrido Inorden en un ABB, los elementos siempre se devuelven ordenados matemáticamente de menor a mayor (Materia visual de Clases AVL.svg).

### Operaciones Principales

#### Inserción
Se compara recursivamente el nuevo elemento con el nodo actual. Si es menor, se desciende por la izquierda; si es mayor, por la derecha, repitiendo el proceso hasta hallar un espacio vacío (NULL).

#### Eliminación
Contempla tres escenarios operativos diferentes:
- **El nodo es hoja:** Se elimina y libera de la memoria directamente.
- **El nodo tiene un solo hijo:** Se borra el nodo y su único hijo toma directamente su lugar en la estructura.
- **El nodo tiene dos hijos:** Se debe buscar un reemplazo idóneo para no romper la propiedad de orden del ABB. Se puede sustituir por el **mayor valor del subárbol izquierdo** (predecesor) o el **menor valor del subárbol derecho** (sucesor inorden).

## 4. Árboles Auto-balanceados AVL

Cuando un ABB recibe datos en orden secuencial (por ejemplo: 9, 13, 88, 89...), pierde su estructura ramificada y se degrada en una lista lineal perdiendo su eficiencia temporal (Materia visual de Clases AVL.svg). Los **árboles AVL** solucionan esto auto-balanceándose dinámicamente.

### Factor de Balance (FB)

Es el indicador clave que mide la diferencia de alturas de los subárboles de un nodo:

$$FB = \text{Altura}_{\text{izq}} - \text{Altura}_{\text{der}}$$

### Condición de Balanceo

Un árbol se considera balanceado si en todos sus nodos se cumple que el $FB$ pertenece al conjunto $\{-1, 0, 1\}$. Si un nodo alcanza un $FB \ge 2$ o $FB \le -2$, se debe corregir mediante **rotaciones**.

### Los 4 Casos de Rotación

1. **Caso Izquierda-Izquierda (Left-Left Case):** El nodo está desbalanceado hacia la izquierda. Se soluciona aplicando una **Rotación Simple Derecha**.
2. **Caso Derecha-Derecha (Right-Right Case):** El nodo está desbalanceado hacia la derecha. Se soluciona aplicando una **Rotación Simple Izquierda**.
3. **Caso Izquierda-Derecha (Left-Right Case):** Desbalance en zigzag. Primero se aplica una rotación simple izquierda sobre el hijo izquierdo, y luego una rotación simple derecha sobre la raíz desbalanceada.
4. **Caso Derecha-Izquierda (Right-Left Case):** Desbalance en zigzag inverso. Primero se aplica una rotación simple derecha sobre el hijo derecho, y luego una rotación simple izquierda sobre la raíz desbalanceada.

## 5. Teoría de Grafos y Modelos de Representación

Un **grafo** es una estructura relacional no lineal definida por el par ordenado $G = (V, E)$, donde $V$ representa a los **vértices** (nodos) y $E$ a las **aristas** (enlaces) (Materia visual de Clase Grafos.svg).

### Clasificaciones Fundamentales

- **Dirigido (Dígrafo) vs. No Dirigido:** En los dirigidos las aristas tienen un sentido único (flechas); en los no dirigidos, las relaciones son bidireccionales y simétricas (Materia visual de Clase Grafos.svg).
- **Ponderado vs. No Ponderado:** En los ponderados, cada arista posee un costo, peso o distancia numérica asociada; los no ponderados carecen de valores diferenciales (Materia visual de Clase Grafos.svg).
- **Conexo vs. No Conexo:** Un grafo es conexo si existe al menos un camino para viajar entre cualquier par de vértices; si tiene secciones o nodos aislados, es no conexo (Materia visual de Clase Grafos.svg).
- **Grafo Completo:** Estructura donde absolutamente todos los vértices están conectados de forma directa entre sí (Materia visual de Clase Grafos.svg).

### Formas de Almacenamiento en Memoria

- **Matriz de Adyacencia:** Matriz bidimensional de tamaño $|V| \times |V|$. Las celdas guardan un 1 (o el costo/peso si es ponderado) si hay conexión, y 0 (o $\infty$) si no la hay (Materia visual de Clase Grafos.svg). Es simétrica en grafos no dirigidos (Materia visual de Clase Grafos.svg).
- **Lista de Adyacencia:** Un vector dinámico de listas enlazadas donde cada posición representa un vértice y contiene exclusivamente la lista de sus vecinos directos (Materia visual de Clase Grafos.svg). Ahorra memoria en grafos con pocas conexiones (Materia visual de Clase Grafos.svg).

## 6. Algoritmos de Recorrido y Optimización en Grafos

### Búsquedas Ciegas (Recorridos)

- **Búsqueda en Anchura (BFS):** Explora el grafo de manera concéntrica nivel por nivel utilizando una **Cola FIFO (OPEN)** (Materia visual de Clase Grafos 2.svg). Garantiza hallar el camino mínimo en cantidad de pasos en grafos de costo uniforme (Materia visual de Clase Grafos 2.svg).
- **Búsqueda en Profundidad (DFS):** Explora adentrándose lo máximo posible en una sola rama antes de retroceder (backtracking) empleando una **Pila LIFO (OPEN)** (Materia visual de Clase Grafos 2.svg).

### Árbol de Expansión Mínima (MST)

Un **MST** es un subgrafo que conecta todos los vértices de un grafo ponderado no dirigido sin formar ciclos, minimizando la suma total de los pesos de las aristas (Materia visual de Clase Grafos.svg).

- **Algoritmo de Kruskal:** Enfoque greedy (codicioso) enfocado en las aristas. Ordena todas las conexiones del grafo de menor a mayor peso y las va uniendo secuencialmente, utilizando estructuras de conjuntos disjuntos (Disjoint-Sets) para descartar aquellas aristas que formen ciclos (Materia visual de Clase Grafos.svg).
- **Algoritmo de Prim:** Enfoque greedy enfocado en los nodos. Comienza en un nodo raíz arbitrario y expande el árbol seleccionando de forma continua la arista más barata que conecte un nodo del árbol con un nodo vecino fuera de él, utilizando una cola de prioridad mínima (Materia visual de Clase Grafos.svg y Clase Grafos 2.svg).

### Camino Mínimo (Algoritmo de Dijkstra)

Diseñado por Edsger Dijkstra, este algoritmo calcula las rutas más cortas desde un único nodo origen hacia todos los demás vértices del grafo (Materia visual de Clase Grafos 2.svg).

- **Condición:** Requiere obligatoriamente que los pesos de las aristas sean no negativos ($w \ge 0$) (Materia visual de Clase Grafos 2.svg).
- **Mecánica:** Utiliza una cola de prioridad para extraer siempre el nodo con la menor distancia acumulada estimada. A partir de allí, realiza la **relajación de aristas**, evaluando si viajar hacia un nodo vecino a través del nodo actual disminuye el costo previamente conocido para actualizar la tabla de distancias y padres (Materia visual de Clase Grafos 2.svg).
