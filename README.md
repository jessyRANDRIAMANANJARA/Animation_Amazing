# Animation_Amazing
Animation
Interactive Visualization — DFS vs. Wilson: 
A step-by-step animation (`maze_dfs_vs_wilson_stepper.html`, which can be opened directly in any browser without any dependencies) illustrates the inner workings of the project’s two generation algorithms and its solution algorithm, based precisely on the actual code:
    - **DFS (`DFSearch.generate_maze()`)** — reconstructs `move_stack` in real time, calls to `get_available_cells()`, opening walls cell by cell (`current_cell.east = True` / `next_cell.west = True`), and backtracking when encountering a dead end.
    - **Wilson (`WilsonsAlgorithm.generate_maze()`)** — visualizes `existing_maze`, `move_stack`/`movements`, the random walk, and loop removal (`while newest in move_stack: pop()`), and validating all the walls of a step at once using `add_walk_to_maze()`.
    - **Solution (`BFS.pathfind()`)** — shows `queue.popleft()`, the construction of `parent{}`, and the final reconstruction of the path.

    - Usage
    Open `maze_dfs_vs_wilson_stepper.html` in a browser, then:

    | Key / Button | Action |
    |---|---|
    | `Space` | Auto-play / pause |
    | `←` / `→` | Previous / next step |
    | `D` / `W` | Toggle between DFS and Wilson |
    | `R` | Reset |
    | Speed slider | Adjust the auto-play tempo |

    A badge labeled `ƒ function_name()` shows at all times which function in the code is "currently running," and a log at the bottom of the screen details each operation (variables, broken walls, etc.) as it happens.

    > Educational tool generated for this project— not part of the executable program (`a_maze_ing.py`), used solely to understand and explain the algorithms.
