# Edge

**File:** `Meesterproef-SNSimulation/js/Edge.js`

## Methods

- `drawLink(startPoint, endPoint)`: Draws a line connecting two points, representing a link between two nodes in the network.
  - **Parameters:**
    - `startPoint` (Object): The starting point of the link.
    - `endPoint` (Object): The ending point of the link.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/Edge.js#L10)**

```javascript
drawLink(startPoint, endPoint) {
    context.beginPath();
    context.moveTo(startPoint.x, startPoint.y);
    context.lineTo(endPoint.x, endPoint.y);
    context.stroke();
}
