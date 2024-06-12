# Edge

**File:** `Meesterproef-SNSimulation/js/Edge.js`

## Methods

- `drawLink(startPoint, endPoint)`: Draws a line connecting two points, representing a link between two nodes in the network.
  - **Parameters:**
    - `startPoint` (Object): The starting point of the link.
    - `endPoint` (Object): The ending point of the link.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/df23529b9292cd02a8370891d702d82fae15f4da/js/Edge.js#L10)**

- `calcAngle(pointA, pointB)`: Calculates the angle between two points. This helps in determining the direction of the link.
  - **Parameters:**
    - `pointA` (Object): The first point.
    - `pointB` (Object): The second point.
  - **Description:** Uses `Math.atan2` to calculate the angle in radians between the positive x-axis and the line formed by `pointA` and `pointB`.
  - **Returns:** number - The angle in radians.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/df23529b9292cd02a8370891d702d82fae15f4da/js/Edge.js#L20)**
