# Node

**File:** `Meesterproef-SNSimulation/js/Node.js`

## Methods

- `draw(context)`: Draws the node on the canvas.
  - **Parameters:**
    - `context` (CanvasRenderingContext2D): The drawing context of the canvas.

- `switch(state)`: Toggles the state of the node.
  - **Parameters:**
    - `state` (string): The new state to switch to.

- `linkHandler(node)`: Handles linking to another node.
  - **Parameters:**
    - `node` (Node): The node to link to.

- `friendsHandler(friendNode)`: Manages the friends of this node.
  - **Parameters:**
    - `friendNode` (Node): The friend node to add or remove.

- `itemHandler(item)`: Deals with items associated with the node.
  - **Parameters:**
    - `item` (Object): The item to handle.
