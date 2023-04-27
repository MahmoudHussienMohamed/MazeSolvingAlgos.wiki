# MazeSolvingAlgos Documentation
***MazeSolvingAlgos*** is a Python module written in C++ for generating and solving rectangular Mazes with **Graph Traversal Algorithms**. This Module is a part of **TurtleInTheMaze** Project (you can find it [here](https://github.com/MahmoudHussienMohamed/TurtleInTheMaze)) so it's especially created for ***2D grids***. I did my best to document this module So, I hope it's clearly demonstrated and well organized.
## Documentation content:
* 1 - [What's the content of this module](#1---content-of-module)?
    - 1.1 Helper Classes.
    - 1.2 Solving Algorithms.
* 2 - [How can I use this module](#2---how-to-use)?
    - 2.1 - [Usage of `RandomMazeGenerator` class](#21---randommazegenerator).
    - 2.2 - [Usage of `Index` class](#22---index).
    - 2.3 - [Usage of ***GTA***s classes](#23---gtas).
* 3 - [What does this module do and what's its workflow](#3---workflow)?
    - 3.1 - [Random Maze Generation](#31---random-maze-generation).
    - 3.2 - [Graph Traversal Algorithms (preprocessing)](#32---graph-traversal-algorithms-gtas):
        - 3.2.1 - [`UnWeightedGraph`s](#321---unweightedgraph)
        - 3.2.2 - [`WeightedGraph`s](#322---weightedgraph)
        - 3.2.3 - [Solving Classes Common Logic](#323---solving-classes-common-logic)
* 4 - [How does each algorithm work](#4---how-algorithms-work)?
    - 4.1 - [Depth First Search](#41---depth-first-search)
    - 4.2 - [Breadth First Search](#42---breadth-first-search)
    - 4.3 - [Dijkstra's Algorithm](#43---dijkstras-algorithm)
    - 4.4 - [A* Algorithm](#44---a-algorithm)
    - 4.5 - [Bellman-Ford Algorithm](#45---bellman-ford-algorithm)
    - 4.6 - [Floyd-Warshall Algorithm](#46---floyd-warshall-algorithm)
* 5 - [Materials](#5---materials)
    - 5.1 - [Refrences](#51---refrences)
    - 5.2 - [Used Tools And Softwares](#52---used-tools-and-softwares)
## 1 - Content of module
* Helper Classes
    * Index 
    * RandomMazeGenerator 
* Solving Algorithms Classes
    - DepthFirstSearch
    - BreadthFirstSearch
    - DijkstraAlgorithm
    - AStar
    - BellmanFord
    - FloydWarshall
<div class="page"/>

## 2 - How to use
### 2.1 - RandomMazeGenerator
Use `RandomMazeGenerator` class with arguments `H`, `W`: Height and Width of the maze respectively and call `generate()` to get **W** × **H** random maze (`H`, `W` must be unsigned integers and prefered to be even numbers).
``` Python
RMG = RandomMazeGenerator(50, 50) 
maze = RMG.generate()             # Now, maze is 50 * 50 random cells 
```
50 × 50 random maze from ***TurtleInTheMaze*** project:

![sample output](https://github.com/MahmoudHussienMohamed/MazeSolvingAlgos/blob/main/Imgs/rand50by50maze.png)
<div class="page"/>

### 2.2 - Index
Use `Index` class with arguments `row`, `col` to encapsulate a 2D cell's position and to pass `start` and `end` parameters to any ***Graph Traversal Algorithm*** (***Note that `row` and `col` must be unsigned integers***).

``` Python
idx = Index(2, 13) 
print(idx)             # output: "2, 13" 
print(f"cell's column = {idx.col}, cell's row = {idx.row}")             
# output: "cell's column = 13, cell's row = 2"
```
### 2.3 - GTAs
Let GTA be any solving algorithm; GTA accepts `grid`: 2D boolean list representing the maze (*`True` for **orifice** and `False` for **block or wall***), `start`: `Index` object representing the position of starting cell and `end`: same as `start` for the destination cell.
``` Python
WIDTH = HEIGHT = 50
RMG = RandomMazeGenerator(HEIGHT, WIDTH) 
maze = RMG.generate()
start = Index(0, 0)
end = Index(49, 49)

solver = AStar(maze, start, end)    # Convert the maze to Graph. 
solver.solve()                      # Fires the algorithm logic.
solver.SrcToDestDistance()          # Exact cells' number from start to end cell.
solver.SrcToDestPath()              # List of Index objects representing route. 
solver.TraversedNodesNo()           # Number of cells the algorithm visited (may be > total cells of maze).
solver.TraversedNodes()             # List of Index objects representing unique traversed cells. 
```
Note that:
* Any algorithm have same constructor and methods including but not limited to `Astar`.
* `SrcToDestDistance()` != `len(SrcToDestPath())` and `TraversedNodesNo()` != `len(TraversedNodes())` because I implemented the graph to be weighted for some algorithms and elemenate useless cells to increase memory efficiency and perfomance.
<div class="page"/>

## 3 - Workflow
**We can divide the logic to two parts:**
### 3.1 - Random Maze Generation
It accepts two parameters (`MazeHeight`, `MazeWidth`) and setup height and width by dividing them by 2 (half for cells and half for walls) each cell has at least 2 of 4 common walls (`North`, `South`, `East`, `West`). If you call `generate()` method random cell is chosen to start the backtracking technique from:
``` Python
Function BackTrack(currentRow, currentCol):
    directions = [North, South, East, West]
    randomShuffle(directions)
    for each direction in directions:
        nextRow = currentRow + direction
        nextCol = currentCol + direction
        if cell(nextRow, nextCol) inside maze and not visited:
            markAsVisited(nextRow, nextCol)
            removeWallBetween(currentRow, currentCol, nextRow, nextCol)
            BackTrack(nextRow, nextCol)
```
After setting up the walls, maze-building begins:
``` Python
Function generate():
    startRow = randomNumber() % height
    startCol = randomNumber() % width
    BackTrack(startRow, startCol)
    generated = []
    for i = 0 to height:
        row = []
        for j = 0 to width:
            row.push(true)                          # cell itself
            row.push(hasEasternWall(cell(i, j)))    # wall between cell(i, j) and its eastern neighbor cell(i, j+1)
        generated.push(row)
        row = []
        for j = 0 to width:
            row.push(hasSouthernWall(cell(i, j)))   # wall between cell(i, j) and its Southern neighbor cell(i+1, j)
            row.push(false)
        generated.push(row)
    return generated
```
Here's 10 by 10 random generated maze sample (*Actually, it's **12 * 12** for 4 borders but maze itself is 10 * 10*):

![](https://github.com/MahmoudHussienMohamed/MazeSolvingAlgos/blob/main/Imgs/rand10by10maze.png)
<div class="page"/>

### 3.2 - *G*raph *T*raversal *A*lgorithms (*GTA*s)
All ***GTA***s accept same parameters `grid`, `start` and `end`. Each ***GTA*** uses `UnWeightedGraph` (for `BreadthFirstSearch`) or `WeightedGraph` (for the remaining algorithms) both of them have common logic with some differences; Both have:
* `Node`s which have `Index` object called `value` representing the position of a cell in the maze and neighboring nodes are connected with each others. For `UnWeightedNode`s they are connected from one node to its neighbors (unweighted edges). But, on the other hand, `WeightedNode`s are connected with weighted `Edge`s each two neighbors `Nodeᵢ` and `Nodeⱼ` has `Edge` with some `weight` = distance between them.
* `Nodes` vector representing all the original nodes in graph.
* `StartNode`, `EndNode` pointers which point to graph start and end nodes respectively.

But the differences are huge a bit:
#### 3.2.1 - `UnWeightedGraph`
* Tokenize each cell which is not a wall as `UnWeightedNode`:
  ``` C++
  Class UnWeightedNode:
      value     = Index(0, 0)
      visited   = false
      neighbors = vector<UnWeightedNode>()
  ``` 
  ``` Python
  Function setNodes(Maze, Nodes):
      for each row in Maze:
          for each cell in row:
              if isNotWall(cell):
                  Nodes.push(Node(cell))
  ```
  *Note that nodes is pushed in increasing order by row and for each row they're increasing in column. **I know that's axiomatic but needed to mention for binary search**.*
  ```python
  (0, 0), (0, 1), ......, (0, W)
  (1, 0), (1, 1), ......, (1, W)
  .       .       .       .
  .   .   .   .   .   .   .
  .       .       .       . 
  (H, 0), (H, 1), ......, (H, W)
  ```
* for each `Node₍ᵢ,ⱼ₎` **if it's not upper border cell and** `Node₍ᵢ₋₁,ⱼ₎` exists, push `Node₍ᵢ₋₁,ⱼ₎` to `Node₍ᵢ,ⱼ₎`'s neighbors and so on for `Node₍ᵢ,ⱼ₋₁₎`, `Node₍ᵢ₊₁,ⱼ₎` and `Node₍ᵢ,ⱼ₊₁₎` applying binary search to find each neighbor node in `Nodes` vector:
  ``` Python
  Function find(target, Nodes):
      l = 0
      r = Nodes.size() - 1
      while r >= l:
          mid = (l + r) / 2
          midVal = Nodes[mid].value
          if target.row == midVal.row:
              if midVal.col == target.col:
                  return mid
              else if midVal.col > target.col:
                  r = mid - 1
              else:
                  l = mid + 1
          else if midVal.row > target.row:
              r = mid - 1
          else:
              l = mid + 1
      return -1 
  ```
  ``` Python
  Function pushIfExists(node, val, Nodes):
      idx = find(val, Nodes)
      if idx != -1:
          node.neighbors.push(Nodes[idx]) 
  ```
  ```Python
  Function setNeighbors(MazeW, MazeH, Nodes):
      for each node in Nodes:
          r = node.value.row
          c = node.value.col
          if r > 0:
              pushIfExists(node, Index(r - 1, c), Nodes)
          if r + 1 < MazeH:
              pushIfExists(node, Index(r + 1, c), Nodes)
          if c > 0:
              pushIfExists(node, Index(r, c - 1), Nodes)
          if c + 1 < MazeW:
              pushIfExists(node, Index(r, c + 1), Nodes)
  ```
  For $W × H$ maze: Time Complexity: $O(N ⋅ Log(N))$ and Space Complexity: $O(N ⋅ E)$ where $N ≤ W × H$, $N$ is nodes number, $E$ is neighbors number and $0 ≤ E ≤ 4$.
  
  For previous random generated maze:

  ![](https://github.com/MahmoudHussienMohamed/MazeSolvingAlgos/blob/main/Imgs/UnWeightedGraph.gif)

#### 3.2.2 - `WeightedGraph`
* First, we need to track latest node in each row and column and reset them if we found a wall because we don't want to connect cells that is blocked from each others by walls (it would be mess).
* We need to determine which cells to take or leave, but how? if cell is inside a **vertical** or **horizontal** tunnel (i.e. have just two vertical or two horizontal neighbors) it's useless cell because it's not decisional it's just transitional from one node to another and has no impact if eleminated.
* After filtering cells, the chosen cells is tokenized as `WeightedNode` and two nodes at same row without a wall blocking them from each others are connected with `Edge` with `weight` = `ManhattanDistance` between them and same for two neighbors Nodes in columns.
 
  ![](https://github.com/MahmoudHussienMohamed/MazeSolvingAlgos/blob/main/Imgs/UnwightedToWeighted-vertical.gif) 
  ![](https://github.com/MahmoudHussienMohamed/MazeSolvingAlgos/blob/main/Imgs/UnwightedToWeighted-horizontal.gif)
  ``` C++
  Class Edge:
      node   = null
      weight = 0 
  ```
  ``` C++
  Class WeightedNode:
      value   = Index(0, 0)
      visited = boolean(false)
      edges   = vector<Edge<WeightedNode>>()
  ``` 
  ``` Python
  Function ManhattanDistance(lhs, rhs):
      dist = abs(lhs.value.row - rhs.value.row)
           + abs(lhs.value.col - rhs.value.col)
      return dist
  ```
  ``` Python
  Function connect(lhs, rhs):
      weight = ManhattanDistance(lhs, rhs)
      lhs.edges.push({rhs, weight})
      rhs.edges.push({lhs, weight})
  ```
  ``` Python
  Function setNodes(Maze, Nodes):
      let deepestNodeForCol be an array with Maze.width length initialized to null 
      for i = 0 to Maze.height:
          lastConnectableNodeInRow = null
          for j = 0 to Maze.width:
              cell = Maze[i][j]
              if isWall(cell):
                  # there's a wall blocks the connection between incoming cell and latest node in the row 
                  #   and latest node in the column too. So, they must be reseted.
                  lastConnectableNodeInRow = null
                  deepestNodeForCol[j] = null
                  continue
              if (isStartingCell(cell) or isEndingCell(cell) or hasExact3Neighbors(cell) 
                or (hasVerticalNeighbor(cell) and hasHorizontalNeighbor(cell))):
                  node = Node(Index(i, j))
                  if hasLeftNeighbor(cell) and lastConnectableNodeInRow is not null:
                      connect(node, lastConnectableNodeInRow)
                  if hasUpperNeighbor(cell) and lastConnectableNodeInRow is not null:
                      connect(node, deepestNodeForCol[j])
                  Nodes.push(node)   
  ```
  For $W × H$ maze: Time Complexity: $O(N)$ and Space Complexity: $O(N ⋅ E)$ where $N ≤ W × H$, $N$ is nodes number, $E$ is neighbors number and $0 ≤ E ≤ 4$.

  For same maze:

  ![](https://github.com/MahmoudHussienMohamed/MazeSolvingAlgos/blob/main/Imgs/WeightedGraph.gif)
#### 3.2.3 - Solving Classes Common Logic
***GTA*** constructor's mission is done After converting 2D grid maze to `Graph`. Solution phase is specific for each algorithm, but have some similarities:
- Generic `solve()` method calls the actual solving method for each algorithm.
- After solving, path reconstruction begins.
- Logic of path reconstruction is almost same for all algorithms:
    - If algorithm succeeded to solve (to get from source to destination node), iterate from destination node to its parent and so on until we reach null (source node has no parent).
    - Note that in `WeightedGraph` neighboring Nodes are not adjacent all the time So, we need extract indices between any two connected nodes with distance (or `weight`) > 1.
    ``` C++
    Function completePath(from, to, path):
        index = from
        if from.row == to.row:
            dr = 0
            dc = 1 if from.col < to.col else -1
        else: # from.col == to.col
            dc = 0
            dr = 1 if from.row < to.row else -1
        while index != to:
            index.row = index.row + dr
            index.col = index.col + dc
            path.push(index)
    ```
    ``` Python
    Function reconstructPathIfValid(gta):
        if gta is not solved:
            return []
        path = []
        node = gta.graph.destination()
        while node is not null:
            if path.empty() or ManhattanDistance(node.value, path[path.size() - 1]) == 1:
                path.push(node.value)
            else:
                completePath(path[path.size() - 1], node.value, path)
            node = node.parent()
        gta.path = path
    ```
So, Now, how each algorithm works and implemented? This is for [next section](#how-algorithms-work).

## 4 - How Algorithms work
As we discussed before, all solving classes have similarities among each others, but each class has its own **node type** with similar Graph structure and connections with different procedures to get path from `source` to `destination` node. I will briefly demonstrate each algorithm with its pseudocode and node structure.
### 4.1 - Depth First Search
***DFS*** starts with source node and explores as far as (*as deep as*) possible along each branch (till dead-end or `destination` node reached) before backtracking and continue deepening from unvisited neighbor from latest visited node. 

``` C++
Class DFSNode isa WeightedNode:
    parentEdge = Edge<DFSNode>(null, 0)
    edges      = vector<Edge<DFSNode>>()
``` 

``` Python
Function DFS(src, dest):
    stack = Stack()
    stack.push(src)
    while stack is not empty:
        current = stack.top()
        stack.pop()
        if current.visited:
            continue
        current.visited = true
        if current is dest:
            return
        for each edge in current.edges:
            neighbor = edge.node
            if neighbor.visited:
                continue
            neighbor.parentEdge = Edge(current, edge.weight)
            stack.push(neighbor)
```

For actual distance we can traverse nodes from `destination` to `source` node and sum their weights (*that's why ***DFS*** node record **parent edges** not just **parent nodes***):
``` Python
Function setDistance(DFSobj):
    if DFSobj is not solved:
        return
    node = DFSobj.graph.destination()
    dist = 0
    while node is not null:
        dist = dist + node.parentEdge.weight
        node = node.parentEdge.node
    DFSobj.distance = dist
```  
For $W × H$ maze: Time Complexity: $O(N)$ and Space Complexity: $O(N ⋅ E)$ where $N ≤ W × H$, $N$ is nodes number, $E$ is edges number and $0 ≤ E ≤ 4$.


### 4.2 - Breadth First Search
***BFS*** starts with source node and explores all nodes at the present depth prior to moving on to the nodes at the next depth level untill `destination` node is reached or no more uvisited nodes reachable from `source` node.

``` C++
Class BFSNode isa UnWeightedNode:
    parent    = null
    neighbors = vector<BFSNode>()
``` 

``` Python
Function BFS(src, dest):
    Q = Queue()
    Q.push(src)
    while Q is not empty:
        current = Q.front()
        Q.pop()
        if current is dest:
            return
        for each neighbor in current.neighbors:
            if neighbor.visited:
                continue
            neighbor.visited = true
            neighbor.parent = current
            Q.push(neighbor)
```

`reconstructPathIfValid()` method must be overloaded for ***BFS*** because it uses `UnWeightedGraph` which its nodes have no weighted edges between each others So, no need to check the distance (or `weight`) among neighboring nodes.
``` Python
Function reconstructPathIfValid(BFSobj):
    if BFSobj is not solved:
        return []
    path = []
    node = BFSobj.graph.destination()
    while node is not null:
        path.push(node.value)
        node = node.parent()
    BFSobj.path = path
```
Actual distance for BFS = path length from `source` to `destination` **- 1** (*because the distance from each node to its parent = 1 **[ - 1 because we calculate steps number not cells number]***):
``` Python
Function setDistance(BFSobj):
    if BFSobj is not solved:
        return
    BFSobj.distance = BFSobj.path.length() - 1
```
For $W × H$ maze: Time Complexity: $O(N)$ and Space Complexity: $O(N ⋅ E)$ where $N ≤ W × H$, $N$ is nodes number, $E$ is edges number and $0 ≤ E ≤ 4$.

### 4.3 - Dijkstra's Algorithm
For a given `source` node in the graph, the algorithm finds the shortest path between that node and every other. It can also be used for finding the shortest paths from a single node to a single `destination` node by stopping the algorithm once the shortest path to the `destination` node has been determined. *(for `Node` **N**; **N.dist** is the shortest discovered path length from **N** to `source` node of graph)*

``` C++
Class DijkstraNode isa WeightedNode:
    parent = null
    edges  = vector<Edge<DijkstraNode>>()
    dist   = infinity
``` 

```Python
Function Dijkstra(src, dest):
    Q = PriorityQueue() # with priority to lowest dist (Ascending Order Priority Queue)
    src.visited = true
    src.dist = 0
    Q.push(src)
    while Q is not empty:
        current = Q.top()
        Q.pop()
        if current is dest:
            return
        for each edge in current.edges:
            alt = current.dist + edge.weight
            neighbor = edge.node
            if alt < neighbor.dist:         # relaxation
                neighbor.dist = alt
                neighbor.parent = current
                if neighbor.visited:
                    continue
                neighbor.visited = true
                Q.push(neighbor)
```

Actual distance for Dijkstra = `destination.dist` (*because `node.dist` is the shortest-path length from `node` node to `source`*):
``` Python
Function setDistance(DAobj):
    if DAobj is not solved:
        return
    DAobj.distance = DAobj.graph.destination().dist
```
For $W × H$ maze: Time Complexity: $O(N)$ and Space Complexity: $O(N ⋅ E)$ where $N ≤ W × H$, $N$ is nodes number, $E$ is edges number and $0 ≤ E ≤ 4$.

### 4.4 - A* Algorithm
Starting from a `source` node of a graph, **A*** aims to find a path to the given `destination` node having the smallest cost (least distance travelled). At each iteration of its main loop, **A*** needs to determine which of its paths to extend. It does so based on the cost of the path and an estimate of the cost required to extend the path all the way to the `destination`. Specifically, **A*** selects the path that minimizes: $f(n)=g(n)+h(n)$ where $n$ is the next node on the path, $g(n)$ is the cost of the path from the `source` node to $n$, and $h(n)$ is a heuristic function that estimates the cost of the cheapest path from n to the `destination` which is **Manhattan distance** in our case.

``` C++
Class AstarNode isa WeightedNode:
    parent = null
    edges  = vector<Edge<AstarNode>>()
    gScore = infinity
    fScore = infinity
``` 

``` Python
Function AStar(src, dest):

    Function heuristic(node):
        return ManhattanDistance(node, dest)

    Q = PriorityQueue() # with priority to lowest fScore (Ascending Order Priority Queue)
    src.visited = true
    src.gScore = 0
    src.fScore = heuristic(src)
    Q.push(src)
    while Q is not empty:
        current = Q.top()
        Q.pop()
        if current is dest:
            return
        for each edge in current.edges:
            alt = current.gScore + edge.weight
            neighbor = edge.node
            if alt < neighbor.gScore:         # relaxation
                neighbor.gScore = alt
                neighbor.parent = current
                neighbor.fScore = alt + heuristic(neighbor)
                if neighbor.visited:
                    continue
                neighbor.visited = true
                Q.push(neighbor)
```

Actual distance for **A*** = `destination.gScore` (*because `node.gScore` is the shortest-path length from `node` node to `source`*):
``` Python
Function setDistance(AstarObj):
    if AstarObj is not solved:
        return
    dest = AstarObj.graph.destination()
    AstarObj.distance = dest.gScore
```
For $W × H$ maze: Time Complexity: $O(N)$ and Space Complexity: $O(N ⋅ E)$ where $N ≤ W × H$, $N$ is nodes number, $E$ is edges number and $0 ≤ E ≤ 4$.

### 4.5 - Bellman-Ford Algorithm
Like **Dijkstra**'s algorithm, **Bellman–Ford** proceeds by relaxation, in which approximations to the correct distance are replaced by better ones until they eventually reach the solution. In both algorithms, the approximate distance to each node is always an overestimate of the true distance, and is replaced by the minimum of its old value and the length of a newly found path. However, **Dijkstra**'s algorithm uses a priority queue to greedily select the closest node that has not yet been processed, and performs this relaxation process on all of its outgoing edges; by contrast, the **Bellman–Ford** algorithm simply relaxes all the edges, and does this $N-1$ times, where $N$ is the number of nodes in the graph. In each of these repetitions, the number of nodes with correctly calculated distances grows, from which it follows that eventually all nodes will have their correct distances.
``` C++
Bellman-Ford uses DijkstraNode as it is.
``` 
```Python
Function BellmanFord(src, dest, Nodes):
    src.dist = 0
    N = Nodes.size() - 1
    for i = 0 to N:
        nothingChanged = true
        for each node in Nodes:
            for each edge in node.edges:
                neighbor = edge.node
                alt = node.dist + edge.weight
                if alt < neighbor.dist:         # relaxation
                    neighbor.dist = alt
                    neighbor.parent = node
                    nothingChanged = false
        if nothingChanged: 
            break
```
Actual distance for Bellman-Ford is same as [Dijkstra](#dijkstras-algorithm).

For $W × H$ maze: Time Complexity: $O(N^2)$ and Space Complexity: $O(N ⋅ E)$ where $N ≤ W × H$, $N$ is nodes number, $E$ is edges number and $0 ≤ E ≤ 4$.

### 4.6 - Floyd-Warshall Algorithm
***Floyd–Warshall*** algorithm compares all possible paths through the graph between each pair of nodes. And every combination of edges is tested. It does so by incrementally improving an estimate on the shortest path between two nodes, until the estimate is optimal. A single execution of the algorithm will find the lengths (summed weights) of shortest paths between all pairs of nodes. *(for `Node` **N**; **N.indexInVector** is the index of node **N** in `Nodes` vector)* 

``` C++
Class FloydWarshallNode isa WeightedNode:
    indexInVector = 0
    edges         = vector<Edge<FloydWarshallNode>>()
``` 

```C++
Function FloydWarshall(src, dest, Nodes):
    N = Nodes.size()
    let dist be a N * N array initialized to infinity  
    let next be a N * N array initialized to null  
    for each node in Nodes:
        u = node.indexInVector
        dist[u][u] = 0
        next[u][u] = node
        for each edge in node.edges:
            v = edge.node.indexInVector
            dist[u][v] = edge.weight
            next[u][v] = edge.node
    for k = 0 to N:
        for i = 0 to N:
            for j = 0 to N:
                if dist[i][j] > dist[i][k] + dist[k][j]:         # relaxation
                    dist[i][j] = dist[i][k] + dist[k][j]
                    next[i][j] = next[i][k]
    
```
`reconstructPathIfValid()` method must be overloaded for **Floyd-Warshall**. 
``` Python
Function reconstructPathIfValid(FWObj, dist, next):
    src = FWObj.graph.source()
    dest = FWObj.graph.destination()
    if next[src.indexInVector][dest.indexInVector] is null:
        return []
    path = []
    distance = dist[src.indexInVector][dest.indexInVector]      # instead of `setDistance()` method
    path.push(src.value)
    node = src
    while node is not dest:
        node = next[node.indexInVector][dest.indexInVector]
        if ManhattanDistance(node.value, path[path.size() - 1]) == 1:
            path.push_back(node.value)
            continue
        completePath(path[path.size() - 1], node.value, path)
    FWObj.path = path
```
For $W × H$ maze: Time Complexity: $O(N^3)$ and Space Complexity: $O(N^2)$ where $N ≤ W × H$, $N$ is nodes number, $E$ is edges number and $0 ≤ E ≤ 4$.

## 5 - Materials
### 5.1 - Refrences

* *DFS*:
  * https://en.wikipedia.org/wiki/Depth-first_search
* *BFS*:
  * https://en.wikipedia.org/wiki/Breadth-first_search
* *Dijkstra*:
  * https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm
  * https://youtu.be/GazC3A4OQTE
* *A**:
  * https://en.wikipedia.org/wiki/A*_search_algorithm
  * https://youtu.be/ySN5Wnu88nE
* *Bellman–Ford*:
  * https://en.wikipedia.org/wiki/Bellman%E2%80%93Ford_algorithm
  * https://www.youtube.com/watch?v=obWXjtg0L64
* *Floyd–Warshall*:
  * https://en.wikipedia.org/wiki/Floyd%E2%80%93Warshall_algorithm
  * https://youtu.be/4OQeCuLYj-4
* *Maze Generation using recursive backtracking*: 
  * https://weblog.jamisbuck.org/2010/12/27/maze-generation-recursive-backtracking.html
* *If you'r interested in creating Python modules with C++ you can see*:
  * https://learn.microsoft.com/en-us/visualstudio/python/working-with-c-cpp-python-in-visual-studio
  * https://packaging.python.org/en/latest/tutorials/packaging-projects/
### 5.2 - Used Tools And Softwares
* [Visual Studio Code](https://code.visualstudio.com/)
* [Visual Studio Community 2019](https://apps.microsoft.com/store/detail/visual-studio-community-2019/XP8CDJNZKFM06W)
* [EZGIF](https://ezgif.com/) to create GIFs