How the Encoder Method Works

1. Encoding Phase: The `encode_maze_to_graph()` function converts the 2D numpy array into a graph where:
   - Each open cell (value `0`) becomes a node
   - Edges connect nodes that are adjacent (up, down, left, right)

2. Search Phase: A* search operates on this graph representation using:
   - Cost function: number of steps taken
   - Heuristic: Manhattan distance to goal

3. Path Reconstruction: Once the goal is reached, backtrack through `came_from` to build the solution path.

Sample Output

The code successfully finds a 27-step path from `(0,0)` to `(9,9)` and visualizes it with `*` markers on the maze grid.
You can modify the `maze` array, `start`, and `end` positions to test different configurations. The encoder approach is generalizable to larger grids and can be extended with different heuristics or search algorithms as needed for your research.
