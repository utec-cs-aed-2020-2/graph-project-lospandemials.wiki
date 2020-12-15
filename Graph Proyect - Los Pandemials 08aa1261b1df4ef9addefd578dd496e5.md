# Graph Proyect - Los Pandemials

Date: Nov 21, 2020

# Grafo

- [x]  Describir las clases
- [x]  Mostrar el codigo del grafo

La clase **Graph** que se utiliza para trabajar con la clase anteriormente definida se compone de dos estrcuturas **Edge** y **Vertex**.

**Graph** esta implementado con un **unordered map** que tiene como **key→** el ID del Aeropuerto y como **value** el Vertice.

- [x]  Como esta estructurado?
- **Graph**

    ```cpp
    template<typename TV, typename TE>
    class Graph{
    protected:    
        std::unordered_map<std::string, Vertex<TV, TE>*> vertexes;
        bool BFSisConnected(std::string id);
    public:
        Graph(){}
        virtual ~Graph(){
            this->clear();
        }

    	  bool insertVertex(std::string id, TV vertex);
        virtual bool createEdge(std::string id1, std::string id2, TE w) = 0;
        bool deleteVertex(std::string id);
        virtual bool deleteEdge(std::string id1, std::string id2) = 0;
        bool operator()(std::string start, std::string end);
        bool operator()(std::string id);
        float density() const;
        bool isDense(float threshold = 0.5) const;
        virtual bool isConnected() = 0;
        virtual bool isStronglyConnected() = 0;
        virtual bool isBipartite() = 0;
        bool empty();
        void clear();
        virtual void display() = 0;
        void graphSize();
        bool operator==(Graph& graph);

        friend class Prim<TV, TE>;
        friend class Kruskal<TV, TE>;
        friend class BFS<TV, TE>;
        friend class DFS<TV, TE>;
        friend class SCC<TV, TE>;
        friend class Dijkstra<TV, TE>;
        friend class FloydWarshall<TV, TE>;
        friend class BellmanFord<TV, TE>;
        friend class AStar<TV, TE>;
    };
    ```

- **Vertex**

    ```cpp
    template<typename TV, typename TE>
    struct Vertex {
        TV data;
        std::string id;
        std::list<Edge<TV, TE>*> edges;
        Vertex(TV data, std::string id){
            this->data = data;
            this->id = id;
        }
        void killSelf(){
            edges.clear();
            delete this;
        }
    };
    ```

- **Edge**

    ```cpp
    template<typename TV, typename TE>
    struct Edge {
        Vertex<TV, TE>* vertexes[2];
        TE weight;
        Edge(Vertex<TV, TE>* v1, Vertex<TV, TE>* v2, TE weight){
            this->vertexes[0] = v1;
            this->vertexes[1] = v2;
            this->weight = weight;
        }
        void killSelf(){
            this->vertexes[0] = nullptr;
            this->vertexes[1] = nullptr;
            delete this;
        }
    };
    ```

La estructura de grafo implementa los siguientes métodos comunes para los grafos **dirigidos** y **no dirigidos**

- Insert Vertex
- Delete Vertex
- Density
- isDense
- Empty
- Clear
- BFSisConnected
- Display
- GraphSize
- Operators → ==, ()
- **Métodos comunes**

    ```cpp
       bool insertVertex(std::string id, TV vertex);
        bool deleteVertex(std::string id);
        bool operator()(std::string start, std::string end);
        bool operator()(std::string id);
        float density() const;
        bool isDense(float threshold = 0.5) const;
        bool empty();
        void clear();
        virtual void display() = 0;
        void graphSize();
        bool operator==(Graph& graph);
    ```

A continuación se describen las diferencias de implementación entre el grafos:

- **Undirected Graph**

- **Directed Graph**

# Propiedades

- [x]  Poner imagenes de grafos
- [x]  Poner resultados de la consola

## Densidad

![Graph%20Proyect%20-%20Los%20Pandemials%2008aa1261b1df4ef9addefd578dd496e5/Graph_density1_-_isConnected1_-_isBipartite1.png](Graph%20Proyect%20-%20Los%20Pandemials%2008aa1261b1df4ef9addefd578dd496e5/Graph_density1_-_isConnected1_-_isBipartite1.png)

Undirected Graph 1

- **Resultado con Threshold 0.5**

    ```cpp
    ---------Density---------

    UnDirectedGraph 1
    ------------UnDirectedGraph-----------
    4 (4) <1>:
    	2 (1)

    3 (3) <2>:
    	1 (1)
    	2 (1)

    2 (2) <3>:
    	1 (1)
    	3 (1)
    	4 (1)

    1 (1) <2>:
    	2 (1)
    	3 (1)

    Density: 0.666667

    IsDense(0.5): YES
    ```

![Graph%20Proyect%20-%20Los%20Pandemials%2008aa1261b1df4ef9addefd578dd496e5/Graph_density2_-_isStronglyConnected1.png](Graph%20Proyect%20-%20Los%20Pandemials%2008aa1261b1df4ef9addefd578dd496e5/Graph_density2_-_isStronglyConnected1.png)

Directed Graph 1

- **Resultado con Threshold 0.4**

    ```cpp
    DirectedGraph 1
    -------------DirectedGraph------------
    4 (4) <0>:

    3 (3) <0>:

    2 (2) <2>:
    	3 (1)
    	4 (1)

    1 (1) <2>:
    	2 (1)
    	3 (1)

    Density: 0.333333

    IsDense(0.4): NO
    ```

## Conexo

![Graph%20Proyect%20-%20Los%20Pandemials%2008aa1261b1df4ef9addefd578dd496e5/Graph_density1_-_isConnected1_-_isBipartite1.png](Graph%20Proyect%20-%20Los%20Pandemials%2008aa1261b1df4ef9addefd578dd496e5/Graph_density1_-_isConnected1_-_isBipartite1.png)

Undirected Graph 1

- **Resultado IsConnected**

    ```cpp
    UnDirectedGraph 1
    ------------UnDirectedGraph-----------
    4 (4) <1>:
    	2 (1)

    3 (3) <2>:
    	1 (1)
    	2 (1)

    2 (2) <3>:
    	1 (1)
    	3 (1)
    	4 (1)

    1 (1) <2>:
    	2 (1)
    	3 (1)

    IsConnected: YES
    ```

![Graph%20Proyect%20-%20Los%20Pandemials%2008aa1261b1df4ef9addefd578dd496e5/Graph_isConnected2.png](Graph%20Proyect%20-%20Los%20Pandemials%2008aa1261b1df4ef9addefd578dd496e5/Graph_isConnected2.png)

Undirected Graph 2

- **Resultado IsConnected**

    ```cpp
    UnDirectedGraph 2
    ------------UnDirectedGraph-----------
    6 (6) <1>:
    	5 (1)

    5 (5) <1>:
    	6 (1)

    1 (1) <2>:
    	2 (1)
    	3 (1)

    2 (2) <3>:
    	1 (1)
    	3 (1)
    	4 (1)

    3 (3) <2>:
    	1 (1)
    	2 (1)

    4 (4) <1>:
    	2 (1)

    IsConnected: NO
    ```

## Fuertemente Conexo

![Graph%20Proyect%20-%20Los%20Pandemials%2008aa1261b1df4ef9addefd578dd496e5/Graph_density2_-_isStronglyConnected1.png](Graph%20Proyect%20-%20Los%20Pandemials%2008aa1261b1df4ef9addefd578dd496e5/Graph_density2_-_isStronglyConnected1.png)

Directed Graph 1

- **Resultado isStronglyConnected**

    ```cpp
    ---------isStronglyConnected---------

    DirectedGraph 1
    -------------DirectedGraph------------
    4 (4) <0>:

    3 (3) <0>:

    2 (2) <2>:
    	3 (1)
    	4 (1)

    1 (1) <2>:
    	2 (1)
    	3 (1)

    IsStronglyConnected: NO
    ```

![Graph%20Proyect%20-%20Los%20Pandemials%2008aa1261b1df4ef9addefd578dd496e5/Graph_isStronglyConnected2.png](Graph%20Proyect%20-%20Los%20Pandemials%2008aa1261b1df4ef9addefd578dd496e5/Graph_isStronglyConnected2.png)

Directed Graph 2

- **Resultado IsStronglyConnected**

    ```cpp
    DirectedGraph 2
    -------------DirectedGraph------------
    4 (4) <1>:
    	3 (1)

    3 (3) <1>:
    	1 (1)

    2 (2) <1>:
    	3 (1)

    1 (1) <2>:
    	2 (1)
    	4 (1)

    IsStronglyConnected: YES
    ```

## Debilmente Conexo

![Graph%20Proyect%20-%20Los%20Pandemials%2008aa1261b1df4ef9addefd578dd496e5/Graph_density2_-_isStronglyConnected1%201.png](Graph%20Proyect%20-%20Los%20Pandemials%2008aa1261b1df4ef9addefd578dd496e5/Graph_density2_-_isStronglyConnected1%201.png)

- **Resultado isWeaklyConnected**

    ```cpp
    DirectedGraph 1
    -------------DirectedGraph------------
    4 (4) <0>:

    3 (3) <0>:

    2 (2) <2>:
    	3 (1)
    	4 (1)

    1 (1) <2>:
    	2 (1)
    	3 (1)

    isWeaklyConnected: YES
    ```

![Graph%20Proyect%20-%20Los%20Pandemials%2008aa1261b1df4ef9addefd578dd496e5/Graphs.png](Graph%20Proyect%20-%20Los%20Pandemials%2008aa1261b1df4ef9addefd578dd496e5/Graphs.png)

- **Resultado isWeaklyConnected**

    ```cpp
    DirectedGraph 2
    -------------DirectedGraph------------
    5 (5) <0>:

    1 (1) <1>:
    	2 (1)

    2 (2) <1>:
    	3 (1)

    3 (3) <0>:

    4 (4) <1>:
    	5 (1)

    isWeaklyConnected: NO
    ```

## Bipartito

![Graph%20Proyect%20-%20Los%20Pandemials%2008aa1261b1df4ef9addefd578dd496e5/Graph_density1_-_isConnected1_-_isBipartite1.png](Graph%20Proyect%20-%20Los%20Pandemials%2008aa1261b1df4ef9addefd578dd496e5/Graph_density1_-_isConnected1_-_isBipartite1.png)

Undirected Graph 1

- **Resultado isBitartite**

    ```cpp
    UnDirectedGraph 1
    ------------UnDirectedGraph-----------
    4 (4) <1>:
    	2 (1)

    3 (3) <2>:
    	1 (1)
    	2 (1)

    2 (2) <3>:
    	1 (1)
    	3 (1)
    	4 (1)

    1 (1) <2>:
    	2 (1)
    	3 (1)

    IsBipartite: NO
    IsStronglyConnected: NO
    ```

![Graph%20Proyect%20-%20Los%20Pandemials%2008aa1261b1df4ef9addefd578dd496e5/Graph_isBipartite2.png](Graph%20Proyect%20-%20Los%20Pandemials%2008aa1261b1df4ef9addefd578dd496e5/Graph_isBipartite2.png)

Undirected Graph 3

- **Resultado isBitartite**

    ```cpp
    UnDirectedGraph 3
    ------------UnDirectedGraph-----------
    6 (6) <2>:
    	5 (1)
    	1 (1)

    5 (5) <2>:
    	4 (1)
    	6 (1)

    1 (1) <2>:
    	2 (1)
    	6 (1)

    2 (2) <2>:
    	1 (1)
    	3 (1)

    3 (3) <2>:
    	2 (1)
    	4 (1)

    4 (4) <2>:
    	3 (1)
    	5 (1)

    IsBipartite: YES
    ```

# Parser

En el proyecto se busca describir las conexiones de aeropuertos como grafos. Para esto se define una clase **Airport** descrita a continuación:

### Airport

```cpp
class Airport{
private:

    std::string city;
    std::string name;
    std::string country;
    double longitude;
    double latitude;

public:

	Airport& operator=(const Airport& o);
	double operator-(const Airport& o);
	bool operator==(const Airport& airport);
	bool operator!=(const Airport& airport);
	friend std::ostream &operator<<(std::ostream &os, const Airport &o);
};
```

A esta clase **Airport**  se sobrecargan los operadores ' - ', ' = ', == ', ' != ', ' << '. 

El operador ' - ' retorna la distancia pitagórica entre dos aeropuertos utilizando los atributos de **longitude** y **latitude**

# Algoritmos

## Kruskal

## Prim

## Breadth First Search (BFS)

## Depth First Search (DFS)

## Dijkstra

## A*

## Floyd-Warshall

## Bellman-Ford

## Strongly Connected Component (SCC)

Un SCC es un subgrafo de un grafo dirigido que es fuertemente conexo. El algoritmo de Tarjan devuelve los SCC en O(V+E) debido a que realiza un solo recorrido por sus vértices y aristas con ayuda de un stack. Se asigna un id a cada vértice y un lowValue para determinar a qué grupo pertenece. Los pasos del algoritmo son:

1. Durante el recorrido, se le asignará un id único a cada vértice y un lowValue para determinar a qué subgrafo corresponde.
2. Se agrega al stack cada vértice durante el recorrido., asignando el id único.
3. Cuando se encuentre un vértice con índice asignado, retrocedemos a través del stack y reemplazamos su lowValue con el menor del vértice actual y del padre.
4. Creamos los subgrafos dirigidos de acuerdo a su lowValue.

## Ejemplo 1

- **Resultado IsConnected**

    ```cpp
    UnDirectedGraph 1
    ------------UnDirectedGraph-----------
    4 (4) <1>:
    	2 (1)

    3 (3) <2>:
    	1 (1)
    	2 (1)

    2 (2) <3>:
    	1 (1)
    	3 (1)
    	4 (1)

    1 (1) <2>:
    	2 (1)
    	3 (1)

    IsConnected: YES
    ```

![Graph%20Proyect%20-%20Los%20Pandemials%2008aa1261b1df4ef9addefd578dd496e5/Graph_isConnected2.png](Graph%20Proyect%20-%20Los%20Pandemials%2008aa1261b1df4ef9addefd578dd496e5/Graph_isConnected2.png)

Undirected Graph 2

- **Resultado IsConnected**

    ```cpp
    UnDirectedGraph 2
    ------------UnDirectedGraph-----------
    6 (6) <1>:
    	5 (1)

    5 (5) <1>:
    	6 (1)

    1 (1) <2>:
    	2 (1)
    	3 (1)

    2 (2) <3>:
    	1 (1)
    	3 (1)
    	4 (1)

    3 (3) <2>:
    	1 (1)
    	2 (1)

    4 (4) <1>:
    	2 (1)

    IsConnected: NO
    ```

```markdown
Welcome to the graph-project-lospandemials wiki!

El proyecto del curso consiste en implementar una estructura de datos de grafo y un file parser con el cual leeremos un archivo json de aeropuertos del mundo y sus conexiones. Así mismo, debemos implementar un tester para mostrar todas las funciones implementadas.

La estructura del grafo debe soportar los métodos y algoritmos descritos a continuacion:

PENDIENTES:
- Dijkstra 
- A*

- FloydWarshall
- BellmanFord

Tester (Jorge)

Wiki

efdfd
```

# Orden de commits

# Orden de expo (20 min)

Grafo y Features → Amaru (2min)

Parser & Aeropuerto → Jorge (2min)

Print SMFL → Sebas 

Algoritmos (Implementacion + Test)

1. BFS (Amaru) (2min)
2. DFS (Amaru) (2min)
3. Kruskall & Prim (Sebastian)(2min)
4. Dijkstra (Sebastian) (2min)
5. Belman (Jorge)(2min)
6. A* (Amaru) (2min)
7. Floy Warshall (Sebastian)(2min)
8. SCC (Jorge)(2min)

Extras

- Graph Creator