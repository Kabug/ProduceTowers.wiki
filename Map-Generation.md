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

# Pathfinding Generator Script

