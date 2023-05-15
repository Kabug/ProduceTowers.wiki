# Purpose & Description
Map generation is handled by the Map Generator Entity/Prefab.

The Map Generator Component has two purposes.
Grid Generation and Path Generation. With these two combined we have a Map!

# GridGenerator.cs

This script generates a grid of nodes using Perlin noise and creates game objects for each node in the grid.

## Public variables

- `blockPrefab`: The prefab for a standard block object.
- `waterPrefab`: The prefab for a water block object.
- `rockPrefab`: The prefab for a rock block object.
- `treePrefab`: The prefab for a tree object.
- `pathTexture`: The texture to use for paths.
- `bridgeTexture`: The texture to use for bridges.
- `rockRoadTexture`: The texture to use for rock roads.
- `startTexture`: The texture to use for the starting node.
- `endTexture`: The texture to use for the ending node.
- `xSize`: The width of the grid.
- `zSize`: The height of the grid.
- `C`: A coefficient to adjust the Perlin noise.
- `scale`: The scale of the Perlin noise.
- `calculatePath`: Whether or not to calculate a path.
- `gridGenerating`: Whether or not the grid is generating.
- `pathGenerating`: Whether or not a path is generating.
- `deleting`: Whether or not blocks are being deleted.
- `groundCost`: The cost of a ground block.
- `rockCost`: The cost of a rock block.
- `waterCost`: The cost of a water block.
- `startCoords`: The starting coordinates.
- `endCoords`: The ending coordinates.

## Private variables

- `seed`: The seed used for the Perlin noise.
- `grid`: A 2D array of `PathNode`s representing the grid.
- `FinalPath`: The final path.

## Methods

### `Start()`

This method is called before the first frame update. It starts the process of creating the grid.

### `CreateGrid()`

This method generates the grid using Perlin noise and creates game objects for each node in the grid.

### `GenerateNode(int x, int z, float y, int middlecost)`

This method generates a node at the given x and z coordinates with the given y value and middle cost. The type of the node is determined by the y value.

### `GetManhattenDistance(Vector2Int StartPos, Vector2Int EndPos)`

This method returns the Manhattan distance between the starting position and ending position.

### `GetNeighboringNodes(PathNode CurrentNode)`

This method returns a list of neighboring nodes for the given node.

# PathfindingGenerator.cs

## Overview
This script is responsible for generating a pathfinding algorithm to find the shortest path between a start node and an end node on a grid. It utilizes the A* algorithm to calculate the path.

## Public Variables
- `startNode`: The starting node of the path.
- `endNode`: The ending node of the path.

## Private Variables
- `grid`: Reference to the `GridGenerator` script.

## Methods
- `Awake()`: Called when the script instance is being loaded. Initializes the `grid` variable by getting the `GridGenerator` component.
- `Update()`: Called every frame. If the start and end nodes have been set, calculates the path using the A* algorithm and sets the `calculatePath` variable to `false`.
- `FindPath()`: Implements the A* algorithm to find the shortest path between the start and end nodes.
- `GetFinalPath(PathNode startNode, PathNode endNode)`: Generates the final path by backtracking through the parent nodes.
- `GetManhattenDistance(PathNode CurrentNode, PathNode NeighborNode)`: Calculates the manhattan distance between two nodes.

## Flow of Execution
1. `Awake()` initializes the `grid` variable.
2. `Update()` checks if the start and end nodes have been set and calculates the path using the A* algorithm if they have.
3. `FindPath()` implements the A* algorithm to find the shortest path between the start and end nodes.
4. `GetFinalPath(PathNode startNode, PathNode endNode)` generates the final path by backtracking through the parent nodes.
5. `GetManhattenDistance(PathNode CurrentNode, PathNode NeighborNode)` calculates the manhattan distance between two nodes.

## A* Algorithm
The A* algorithm is a popular pathfinding algorithm used to find the shortest path between two points on a graph. It is based on the idea of searching for the optimal path that minimizes the sum of the costs of its edges and the heuristic estimate of its distance to the target. 

## PathNode Class
The `PathNode` class is used to represent a node on the grid. It contains the following variables:
- `gCost`: The cost of moving from the start node to this node.
- `hCost`: The estimated cost of moving from this node to the end node.
- `fCost`: The sum of the `gCost` and `hCost`.
- `parent`: The parent node of this node in the path.
- `gridx`: The x coordinate of the node on the grid.
- `gridz`: The z coordinate of the node on the grid.
- `tCost`: The terrain cost of this node.

## GridGenerator Class
The `GridGenerator` class is used to generate a grid of `PathNode` objects. It contains the following variables:
- `gridSize`: The size of the grid.
- `tileSize`: The size of each tile in the grid.
- `terrainData`: The terrain data used to generate the grid.
- `terrainLayer`: The layer of the terrain to use.
- `calculatePath`: Whether to calculate the path or not.
- `gridGenerating`: Whether the grid is being generated or not.
- `pathGenerating`: Whether the path is being generated or not.
- `startCoords`: The coordinates of the start node.
- `endCoords`: The coordinates of the end node.
- `grid`: The grid of `PathNode` objects.
- `FinalPath`: The final path.
- `GetNeighboringNodes(PathNode node)`: Returns a list of neighboring nodes for a


