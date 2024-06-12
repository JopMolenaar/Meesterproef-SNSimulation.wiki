# Node

**File:** `Meesterproef-SNSimulation/js/Node.js`

## Methods

- `draw(context)`: Draws the node on the screen.
  - **Parameters:**
    - `context` (CanvasRenderingContext2D): The canvas context used for drawing.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/Node.js#L10)**

- `switch(state)`: Changes the state of the node (e.g., active to inactive).
  - **Parameters:**
    - `state` (string): The new state to set for the node.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/Node.js#L20)**

- `linkHandler(node)`: Connects this node to another node.
  - **Parameters:**
    - `node` (Node): The node to link to.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/Node.js#L30)**

- `friendsHandler(friendNode)`: Manages the list of friends for this node, adding or removing connections.
  - **Parameters:**
    - `friendNode` (Node): The friend node to manage.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/Node.js#L40)**

- `itemHandler(item)`: Manages items related to the node.
  - **Parameters:**
    - `item` (Object): The item to handle.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/Node.js#L50)**
