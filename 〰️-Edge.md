# Edge

**File:** `Meesterproef-SNSimulation/js/Edge.js`

## Description

The `Edge` class represents a connection (link) between two nodes in the network. It manages the visual representation and positioning of the link based on the coordinates of the nodes it connects.

## Methods

- `constructor(from, to, type)`: Initializes a new instance of the `Edge` class and draws the link.
  - **Parameters:**
    - `from` (Node): The starting node of the link.
    - `to` (Node): The ending node of the link.
    - `type` (string): The type of the link (e.g., "friend-link", "item-link").
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/Edge.js#L1)**

- `drawLink()`: Draws the link between the two nodes, creating a DOM element and positioning it based on the nodes' coordinates.
  - **Returns:** HTMLElement - The created link element.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/Edge.js#L7)**

- `calcAngle()`: Calculates the angle and length of the link based on the coordinates of the nodes it connects, and updates the link's visual representation accordingly.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/965068523ec6c13bbff9ab3d957073ca2c77ba70/js/Edge.js#L25-L36)**
