# Edge

**File:** `Meesterproef-SNSimulation/js/Edge.js`

## Methods

- `drawLink(startPoint, endPoint)`: Draws a link between two nodes.
  - **Parameters:**
    - `startPoint` (Object): The starting point of the link.
    - `endPoint` (Object): The ending point of the link.

- `calcAngle(pointA, pointB)`: Calculates the angle between two points.
  - **Parameters:**
    - `pointA` (Object): The first point.
    - `pointB` (Object): The second point.
  - **Description:** This method calculates the angle between two points, which is used to determine the orientation of the link. The angle is calculated using the `Math.atan2` function, which returns the angle in radians between the positive x-axis and the line to the point `(pointB.x - pointA.x, pointB.y - pointA.y)`.
  - **Returns:** number - The angle in radians.
