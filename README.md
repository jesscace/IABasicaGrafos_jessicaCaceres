# # UD04 - IA Básica Gafos - Jéssica Cáceres Llorens

# Estudio de las escenas:
## Labyrinth
Se presenta un laberinto, donde el cubo azul debe llegar a la casilla verde pasando por un laberinto. Hay cuatro modos de cruzarlo. 
- El algoritmo en modo BFS --> busca en anchura (tecla 1)
- El algoritmo en modo DFS iterativo --> busca en profundidad (tecla 2)
- El algoritmo en modo DFS recrusivo --> busca en profundidad recrusiva (tecla 3)
- El algoritmo de prueba (tecla 4)
- El algoritmo por defecto (tecla Enter)

Al ejecutar la escena se crea la red que forma el laberinto con el método *InitializeGrid()*. La principal funcionalidad de este es crear un array bidimensional con los elementos del laberinto por filas. Cada elemento puede ser *true* o *false* según si se puede andar por esa casilla o no. 
```csharp
bool[,] walkablePattern = {
    { true,  true,  false, true,  true,  true  },   // Fila 0
    { true,  false, true,  true,  true,  true  },   // Fila 1
    { true,  false, true,  true,  true,  true  },   // Fila 2
    { true,  true,  true,  false, true,  true  },   // Fila 3
    { true,  true,  true,  true,  false, true  },   // Fila 4
    { true,  true,  false, true,  false, true  },   // Fila 5
    { true,  false, false, true,  true,  true  }    // Fila 6
};
```
Se sigue con la creación de la estructura de datos con el método *SetupStartAndEndNodes()*. Esta es la inicialización del array primario que establece la información de la red de casillas del laberinto.
```csharp
void CreateGridFromPattern(bool[,] walkablePattern)
{
    int rows = walkablePattern.GetLength(0);    // Número de filas
    int cols = walkablePattern.GetLength(1);    // Número de columnas
    
    // Inicializar o array principal que conterá todos os nodos
    grid = new LabNode[rows, cols];
    
    // Crear cada nodo individual coa súa configuración
    for (int i = 0; i < rows; i++)
    {
        for (int j = 0; j < cols; j++)
        {
            // Crear nodo pasándolle a súa posición e estado de camiñabilidade
            // O construtor LabNode(row, col, walkable) establece todo automaticamente
            grid[i, j] = new LabNode(i, j, walkablePattern[i, j]);
        }
    }
}
```
Finalmente, se posiciona el cubo azul en la posición inicial con el método *MoveToStartPosition()*.

Ahora es el momento de probar los diferentes métodos para llegar al destino final.
- Con **BFS (Breadth-First Search)** realizamos una exploración del laberinto por igual, se expande en todas direcciones por igual. Al utilizar **Queue (FIFO)**, el primero que entra, es el primero que sale, eso es la causa de explorar por niveles. Reconstruye el camino yendo hacia atrás desde la meta. Encuentra el camino más óptimo del laberinto. 
```csharp
public static List<LabNode> BFS(LabNode start, LabNode end)
{
    Queue<LabNode> toVisit = new Queue<LabNode>();  // Queue FIFO para BFS
    List<LabNode> visited = new List<LabNode>();     // Nodos xa explorados

    LabNode currentNode = start;
    currentNode.Depth = 0;           // O inicio ten profundidade 0
    toVisit.Enqueue(currentNode);    // Comeza co nodo inicial

    List<LabNode> finalPath = new List<LabNode>();

    while (toVisit.Count > 0)
    {
        currentNode = toVisit.Dequeue();  // Extrae o primeiro (FIFO)

        // Evita procesar o mesmo nodo varias veces
        if (visited.Contains(currentNode))
            continue;

        visited.Add(currentNode);

        // Comprobación de obxectivo alcanzado
        if (currentNode.Equals(end))
        {
            // Reconstrúe o camiño seguindo as profundidades decrecentes
            while (currentNode.Depth != 0)
            {
                foreach (LabNode n in currentNode.Neighbors)
                {
                    if (n.Depth == currentNode.Depth - 1)
                    {
                        finalPath.Add(currentNode);
                        currentNode = n;
                        break;
                    }
                }
            }
            finalPath.Reverse();  // Inverte para ter orde inicio→destino
            break;
        }
        else
        {
            // Explora todos os veciños camiñables non visitados
            foreach (LabNode n in currentNode.Neighbors)
            {
                if (!visited.Contains(n) && n.Walkable)
                {
                    n.Depth = currentNode.Depth + 1;  // Profundidade = pai + 1
                    toVisit.Enqueue(n);                // Engade á queue
                }
            }
        }
    }

    return finalPath;
}
```

- Con **DFS (Depth-First Search)** se basa en recorrer una posibilidad de camino hasta que se encuentra sin salida y retrocede hasta la última bifurcación. Al utilizar **Stack (LIFO)**, el último que entra, es el primero que sale, debido a ello, va en una dirección hasta o encontrar la salida o verse forzado a retroceder. La solución encontrada es un camino, pero no el más óptimo. Gasta menos memoria, pero el camino encontrado puede ser mucho más largo que el corto.
```csharp
 public static List<LabNode> DFS(LabNode start, LabNode end)
 {
     Stack<LabNode> toVisit = new Stack<LabNode>();              // Stack LIFO para DFS
     List<LabNode> visited = new List<LabNode>();                // Nodos xa explorados
     Dictionary<LabNode, LabNode> parent = new Dictionary<LabNode, LabNode>(); // Para reconstrución

     toVisit.Push(start);    // Comeza co nodo inicial
     parent[start] = null;   // O inicio non ten pai

     while (toVisit.Count > 0)
     {
         LabNode currentNode = toVisit.Pop();  // Extrae o último (LIFO)

         // Evita procesar o mesmo nodo varias veces
         if (visited.Contains(currentNode))
             continue;

         visited.Add(currentNode);

         // Comprobación de obxectivo alcanzado
         if (currentNode.Equals(end))
         {
             List<LabNode> finalPath = new List<LabNode>();
             LabNode pathNode = currentNode;

             // Reconstrúe o camiño seguindo os pais desde destino→inicio
             while (pathNode != null)
             {
                 finalPath.Add(pathNode);
                 parent.TryGetValue(pathNode, out pathNode);  // Vai ao pai
             }

             finalPath.Reverse(); // Inverte para ter orde inicio→destino
             return finalPath;
         }

         // Explora todos os veciños camiñables non visitados
         foreach (LabNode neighbor in currentNode.Neighbors)
         {
             if (!visited.Contains(neighbor) && neighbor.Walkable)
             {
                 toVisit.Push(neighbor);                    // Engade á stack
                 if (!parent.ContainsKey(neighbor))         // Establece parentesco
                 {
                     parent[neighbor] = currentNode;
                 }
             }
         }
     }

     // Se non se atopa camiño, retorna lista baleira
     return new List<LabNode>();
 }
```

- Con **DFS Recursivo (versión recursiva)** busca el camino paraa llegar al final, pero en lugar de utilizar el **Stack**, lo hace a través de **llamadas a si mismo**. Añade las casillas a la lista *path* al entrar, si llega a la meta, devuelve *true* y todas las llamadas anteriores propagan ese *true* hacia arriba. En caso contrario, si se queda sin salida, hace *backtracking*, quita la casilla de la lista y devuelve *false*.
```csharp
public static bool DFSRecursive(LabNode start, LabNode end, 
                               List<LabNode> visited, List<LabNode> path)
{
    visited.Add(start);     // Marca como visitado
    path.Add(start);        // Engade ao camiño actual

    // Caso base: chegamos ao destino
    if (start.Equals(end))
    {
        return true;        // Éxito! Camiño atopado
    }

    // Explora recursivamente todos os veciños
    foreach (LabNode neighbor in start.Neighbors)
    {
        if (!visited.Contains(neighbor) && neighbor.Walkable)
        {
            // Chamada recursiva: explora este veciño
            if (DFSRecursive(neighbor, end, visited, path))
            {
                return true;    // Se atopa camiño, propaga o éxito
            }
        }
    }

    // BACKTRACKING: se ningún veciño leva ao destino,
    // elimina este nodo do camiño e retrocede
    path.RemoveAt(path.Count - 1);
    return false;               // Este camiño non funciona
}
```

## Simple
Se nos presenta un cubo azul, el jugador, y unos círculos rojos que representan *waypoints*. Al ejecutar la escena, el jugador recorre uno por uno los *wayponts* de forma cíclica. Cuando llega al último *waypoint* de la lista, empieza de nuevo por el primero. Esto se realiza a partir del script *WalkWaypoints.cs*.
Utilizando un array, se guardan todos los *waypoints* que necesitemos. En el método *Update()* se establece la lógica de navegación a partir de:
Primero se establece en la variable *goal* de tipo Vector3 la posición del primer punto del array. Se realiza gracias a la variable de tipo int llamada *currentNode*, esta se encargará de establecer qué *waypoint* es el que va a ir el jugador.
Se determina la dirección a seguir restando el punto del *waypoint* con la posición actual del jugador.

Finalmente, si la magnitud de la dirección es mayor a la distancia de seguridad entre el jugador y el punto, significa que aún no llego al punto y que debe orientarse hacia su destino, con *Quaternion.Slerp()* y desplazarse hacia ahí, con *transform.Translate()*. 
En el caso de que el jugador haya llegado a su destino, la magnitud de la distancia es menor a la distancia de seguridad, el valor de *currentNode* pasa a tener el siguiente valor del *waypoint* y en el caso que sobrepasa al último, se iguala a cero para mantener el ciclo.

## TanksRacing
Se pensentan doce tanques, tres de color verde, tres de color azul, tres de color rojo y tres de color amarillo. Todos tienen el objetivo de recorrer un circuito basado en unos *waypoints*.
Los tanques verdes tienen 40 de velocidad de movimiento y 3 de velocidad de rotación. A causa de que rota demasiado despacio y que se mueve demasiado rápido, no llega correctamente al punto final del primer *waypont* y algunas veces se quedan en bucle dando vueltas.
Los tanques azules tienen 50 de velocidad de movimiento y 8 de velocidad de rotación. Estos tienen la velocidad de rotación suficiente como para pasar por los *waypoints*. Además como presentan el mayor valor de velocidad de movimiento, son los más veloces de la carrera, los primeros.
Los tanques rojos tienen 15 de velocidad de movimiento y 10 de velocidad de rotación. Estos tienen unos valores de velocidad correctos para realizar una carrera funcional. En la posición de clasificación son los segundos.
Los tanques amarillos tienen 5 de velocidad de movimiento y 15 de velocidad de rotación. La velocidad de rotación es más que suficiente, pero al desplazarse tan despacio es el último de la clasificación.

## TanksWaypoints
Utilizando un conjunto de nodos conocido como **grafo**, se translada un tanque desde la posición que se encuentra, hasta la posición deseada, pasando por nodos de la forma más corta posible.
Tenemos tres clases nuevas, (tres scripts)
- **Edge**: Representa la unión entre dos **nodos**. Se indica el punto de inicio y el punto final. Con el método público llamado *Edge()*, un constructor, se establece el **nodo** de inicio y el final.
- **Graph**: Recoge en forma de estructura simple, la representación de los nodos, aristas y ejecuta el algoritmo A*.
Contiene las dos principales listas, una para aristas y una para nodos, con sus correspondientes métodos para poder añadir elementos a estas de forma externa.
La principal funcionalidad del script está en el método *AStar()*. Calcula si hay un recorrido posible para ir del punto de inicio al punto final. Si lo encuentra retorna el valor *true* y al contrario retorna *false*. Al llamarlo, se adjuntan dos nodos, el punto donde se encuentra el jugador, y el destino final, el destino establecido según el botón que utiliza el usuario.
```csharp

Node start = FindNode(startID);
Node end = FindNode(endID);
```

Estos nodos son buscados a través del método *FindNode()* que busca en la lista de nodos y retorna la clase *Node* que define el *waypoint*.
```csharp
private Node FindNode(GameObject id) {
    foreach (Node n in nodes) {
        if (n.getID() == id) return n;
    }
    return null;
}

```

A continuación se inicializan dos listas, la abierta (nodos por explorar) y la cerrada (nodos explorados), que se utilizan al trabajar con el algoritmo A* y crean dos variables.
```csharp
List<Node> open = new List<Node>();
List<Node> closed = new List<Node>();

float tentative_g_score = 0.0f;
bool tentative_is_better;

```

Se establecen los *floats* **g**(coste desde el nodo de inicio hasta el nodo n), **h**(estimación del coste, estimación de coste desde el nodo n, hasta el destino, heurística), **f**(g + n, valoración total usada para priorizar nodos). en este momento se establece **g** como 0.0f, **h** como la distancia entre el nodo de inicio y el nodo final, y **f** el mismo valor que **h**.
```csharp
start.g = 0.0f;
start.h = distance(start, end);
start.f = start.h;

```

Para empezar con el algoritmo, añadimos el primer nodo, *start*, a la lista abierta, para seguir con la lectura de todos los elementos de la lista. Por cada elemento, se estudia si es el nodo final, si es así, devuelve *true*, reconstriye el camino y se termina el cálculo.
```csharp
if (thisNode.getID() == endID) {
    ReconstructPath(start, end);
    return true;
}

```
Para reconstruir el camino utiliza el método *ReconstructPath()* que se baja en establecer en la lista *pathList* los nodos desde el inicio hasta el final en orden.
```csharp
private void ReconstructPath(Node startId, Node endId) {

    pathList.Clear();
    pathList.Add(endId);

    var p = endId.cameFrom;

    while (p != startId && p != null) {
        pathList.Insert(0, p);
        p = p.cameFrom;
    }

    pathList.Insert(0, startId);
}

```

Volviendo a lo anterior, en el caso de que el nodo no sea el destino final, se pasa el nodo a la lista de cerrado.
```csharp
open.RemoveAt(i);
closed.Add(thisNode);

```

Se procede a analizar cada arista en el nodo trabajado. Si el nodo se encuentra en la lista de cerrados, se ignora. Después continua con el famoso cálculo tentativo de **g**. El valor se forma por el valor inicializado que era 0 más la distancia del nodo que estudiamos y su vecino (el que forma la arista). 
```csharp
foreach (Edge e in thisNode.edgeList) {

    neighbour = e.endNode;

    // Se xa está en pechados, ignoralo
    if (closed.IndexOf(neighbour) > -1) continue;

    // Cálculo do custo tentativo g desde o inicio ata o veciño pasando por esteNode
    tentative_g_score = thisNode.g + distance(thisNode, neighbour);
    ...
}

```
A continuación se valora la situación. Si se encuentra el mejor valor (la verdad no entendí muy bien esta parte), se pone el boleano *tentative_is_better* en *true* y se actualiza la información del nodo vecino. En el caso contrario, se pone en *false*. 
```csharp
foreach (Edge e in thisNode.edgeList) {

    ...
    if (open.IndexOf(neighbour) == -1) {
        // Primeiro encontro deste nodo: engadímolo a abertos
        open.Add(neighbour);
        tentative_is_better = true;
    } else if (tentative_g_score < neighbour.g) {
        // Este camiño é mellor que o coñecido
        tentative_is_better = true;
    } else
        tentative_is_better = false;

    if (tentative_is_better) {
    // Actualizar información do veciño
    neighbour.cameFrom = thisNode;
    neighbour.g = tentative_g_score;
    neighbour.h = distance(thisNode, end);
    neighbour.f = neighbour.g + neighbour.h;
}

```

Tras el análisis de cada vecino del nodo estudiado, se estudia el siguiente nodo hasya que el nodo actual sea el nodo final.

```csharp
public bool AStar(GameObject startID, GameObject endID) {

    ...

    // Bucle principal: mentres haxa nodos abertos por explorar
    while (open.Count > 0) {

        ...

        // Se chegamos ao nodo destino, reconstruímos o camiño
        if (thisNode.getID() == endID) {
            ReconstructPath(start, end);
            return true;
        }

        ... 
        // Para cada aresta saínte, avaliar veciños
        foreach (Edge e in thisNode.edgeList) {

            ...
        }
    }
    return false;
}

```

- **Node**: Representa un nodo en el **grafo** usado para el cálculo de las rutas (A*). Con el constructor *Node()*, se establece la variable *id* con el *GameObject* indicado al llamar al constructor, este *gameObject* es el objeto que representa visualmente el nodo. 

En la escena nos encontramos con un *Waypoint Manager*. Su funcionalidad es recoger en un array de tipo *GameObject* los *waypoints* existentes (puntos rojos del escenario que representan los *waypoints*) y recoger en otro array de tipo *Link*, la *struct* creada al inicio del script para utilizarla en el inspector y definir las conexiones entre nodos, pudiendo ser unidireccional o bidireccional. También guarda en la variable *graph*, la estructura de grafo programada en el script *Graph*, para utilizar su funcionalidad. Al ejecutar la escena, este script a través del método *Start()*, recorre el array *waypoints* y por cada elemento en su interior, se crea un nodo a través de la estructura *graph*. Después, según la información introducida en el array *links*, se añade la arista del nodo trabajado, y en el caso de ser bidireccional, se añade la arista en la dirección inversa.

El tanque que se desplaza por los puntos establecidos en la escena, tiene el script llamado *TanksWaypointsFollow*. Esta clase busca la mejor ruta para llegar al destino final a través de un cálculo basado en el algoritmo A*.
Este contiene:
- Array con los *waypoints* existentes que obtiene a través del *Waypoint Manager*.
- Variable *GameObject* que se guarda la variable en la que se encuentra el tanque.
- *Graph* en una variable para poder utilizar las rutas, las listas de aristas y nodos existentes.
- Varias variables con los valores de velocidad de movimiento, rotación, distancia prudencial a los puntos a dirigirse y el índice del *waypoint* en el que se encuentra el tanque.
Las principales funciones del script son los cuatro métodos públicos que son llamados según el botón que presiona el usuario para dirigir al tanque a una localidad en concreto.
Finalmente, en el método *LateUpdate()* se gestiona el movimiento del tanque. 
Empieza comprobando si hay alguna ruta calculada para dirigirse. En caso negativo, sale del método.
```csharp
if (graph.pathList.Count == 0 || currentWP == graph.pathList.Count) return;
```
En el caso de tener un destino, se obtiene el nodo actual según el indice de la ruta, al empezar este es 0.
```csharp
currentNode = graph.getPathPoint(currentWP);
```
Si la distancia entre el nodo a ir y la posición del tanque es menor a la distancia de seguridad, se avanza al siguiente nodo del recorrido para llegar al nodo final.
```csharp
if (Vector3.Distance(graph.pathList[currentWP].getID().transform.position, transform.position) < accuracy) {
    currentWP++;
}
```
Para conseguir llegar al final y aún quedan nodos por recorrer, se establece el siguiente destino a seguir con la posición del siguiente nodo en la variable *goal*. Se calcula la posición a dirigirse, manteniendo la posición en Y. Se calcula la dirección para mirar al siguiente destino. Finalmente se rota el tanque hacia el destino calculado y se translada hacia su eje Z con la velocidad establecida previamente.
```csharp
if (currentWP < graph.pathList.Count) {

    // Establecer obxectivo actual como o transform do waypoint
    goal = graph.pathList[currentWP].getID().transform;

    // Calcular posición á que mirar mantendo a altura (Y) actual
    Vector3 lookAtGoal = new Vector3(
        goal.position.x,
        transform.position.y,
        goal.position.z);

    // Dirección cara ao obxectivo
    Vector3 direction = lookAtGoal - this.transform.position;

    // Rotación suave cara á dirección obxectivo
    transform.rotation = Quaternion.Slerp(
        this.transform.rotation,
        Quaternion.LookRotation(direction),
        Time.deltaTime * rotSpeed);

    // Movemento cara adiante segundo a velocidade definida
    transform.Translate(0.0f, 0.0f, speed * Time.deltaTime);
}
```

# Modificaciones
## Labyrinth
En el método **TestPath()** he programado que el cubo vaya de una casilla a otra, especificando cada una de ellas. En la lista **finalPath**, he añadido un *LabNode* llamado *Grid* con la coordenada correspondiente. Para lograr todo esto he añadido una variable de tipo *LabNode* de array bidimensional.
```csharp
public static LabNode[,] Grid;
```

Por otro lado, en el script *GridWaypoints*, he inicializado el Grid creado con la grella bidimensional que contienen todos los nodos del laberinto. 
```csharp
void Start()
{
    // Fase 1: Crear toda a estrutura da grella
    InitializeGrid();

    PathfindingAlgorithms.Grid = grid;

    // Fase 2: Configurar puntos de referencia especiais
    SetupStartAndEndNodes();
    
    // Fase 3: Posicionar o obxecto na posición inicial
    MoveToStartPosition();
}
```

Y a partir de aquí, el método *TestPath()*, queda así:
```csharp
public static List<LabNode> TestPath(LabNode start, LabNode end)
{
    List<LabNode> finalPath = new List<LabNode>();

    finalPath.Add(start);
    finalPath.Add(Grid[1, 0]);
    finalPath.Add(Grid[2, 0]);
    finalPath.Add(Grid[3, 0]);
    finalPath.Add(Grid[3, 1]);
    finalPath.Add(Grid[3, 2]);
    finalPath.Add(Grid[2, 2]);
    finalPath.Add(Grid[1, 2]);
    finalPath.Add(Grid[1, 3]);
    finalPath.Add(Grid[0, 3]);
    finalPath.Add(Grid[0, 4]);
    finalPath.Add(Grid[0, 5]);
    finalPath.Add(Grid[1, 5]);
    finalPath.Add(Grid[2, 5]);
    finalPath.Add(Grid[3, 5]);
    finalPath.Add(Grid[4, 5]);
    finalPath.Add(Grid[5, 5]);
    finalPath.Add(Grid[6, 5]);
    finalPath.Add(end);       
    


    Debug.Log(finalPath);

    return finalPath;
}
```

En resumen, el laberinto queda igual, pero el cubo azul recorre de la siguiente forma:
| - - - - - F       
| O O O X X O       
| - O X O O O       
X - - - O X X       
O X X | O O X       
I - - - O O O

I: casilla de inicio
F: casilla final
O: casilla caminable
X: casilla obstaculo
|: ruta del cubo azul
-: ruta del cubo azul
       

## Simple
Al modificar la **velocidad de movimiento**, el cubo se desplaza más rápido, pero hay que ir con cuidado. Si tiene muchaa velocidad de movimiento, pero poca velocidad de rotación, no llega nunca al *waypoint*.
Al modificar la **distancia de seguridad** con el nodo. Si aumentamos el número, recorre los puntos, pero su recorrido disminuye, acercándose cada vez más al centro. Si la distancia de seguridad es muy alta, pasa de nodo a nodo instantáneamente, porque está a la distancia de seguridad correcta de cada uno de los puntos, lo que resulta que el cubo azul no necesita moverse.

## TanksRacing
Al añadir palmeras, se deben añadir específicamente a cada tanque (se puede hacer seleccionando varios). Esto permite programar que los tanques de un color hagan X recorrido y otros Y. En mi caso, los tanques amarillos tienen 4 palmeras más que recorrer. Los tanques azules recorren dos palmeras menos.

## TanksWaypoints
En primer lugar, he creado un *waypoint* nuevo llamado **WP009**. Este es un atajo para llegar del **helipuerto** a la **fábrica**. En el *WPManager* he añadido un nuevo valor al array *Waypoints* con el *WP009* nuevo. Además, he añadido dos links nuevos más. En el array llamado *Links*, añadí un link de **WP001** a **WP009** bidireccional y otro link de **WP009** a **WP005** también bidireccional.
Esto nos permite tener un atajo en el recorrido.

Una vez el atajo creado, quise probar a solo permitir que el atajo funcione cuando el tanque va del **helipuerto** a la **fábrica**, en el sentido contrario, no. Por ello, he puesto los links **WP001** a **WP009** y **WP009** a **WP005** unidireccionales. De esta forma, el tanque va a la fábrica por el atajo, pero vuelve pasando por el centro del escenario.

Además, he creado una zona nueva llamada **Shelter** la cual se accede por los *waypoints* llamados **WP010** y **WP011**.
Para hacerla funcional, primero he añadido los *waypoints* mencionados con los *links* correspondientes al *WPManager*. A continuación, he creado un botón con el texto *Go to Shelter* y le he enlazado un nuevo método. Este nuevo método está en el script *TanksWaypointsFollow* y es el siguiente:
```csharp
public void GotoShelter() {
    graph.AStar(currentNode, waypoints[10]);
    currentWP = 0;
}
```

Como los demás, se encarga de ordenar que el tanque vaya del nodo en el que se encuentra, hacia el nodo de destino, en el caso del refugio, el nodo número 10 del array *waypoints*.