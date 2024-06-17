**File:** `Meesterproef-SNSimulation/js/app.js`

## Description

This file initializes and handles the main application logic for the network simulation, including event listeners, canvas resizing, and node management.

## Functions

- `resizeCanvas()`: Sets the canvas size to the window size.
  - **Parameters:** None
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/app.js#L41)**

- `calculatePostPopularity(numOfReaders)`: Calculates the popularity of a post based on the number of readers.
  - **Parameters:**
    - `numOfReaders` (Number): Number of readers of the post.
  - **Returns:** Number - The calculated popularity.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/app.js#L151)**

- `calculatePersonPopularity(numOfFriends, numOfInfoRefs)`: Calculates the popularity of a person based on the number of friends and info-links.
  - **Parameters:**
    - `numOfFriends` (Number): Number of friends of the person.
    - `numOfInfoRefs` (Number): Number of info-links of the person.
  - **Returns:** Number - The calculated popularity.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/app.js#L160)**

- `drawRandom(label, count, userData)`: Draws random nodes (persons or social media posts) on the canvas.
  - **Parameters:**
    - `label` (String): The label for the type of nodes ("Person" or "Social Media Post").
    - `count` (Number): The number of nodes to draw.
    - `userData` (Array): The data to use for drawing the nodes.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/app.js#L216)**

- `spawnNode(evt)`: Spawns a node on the canvas at the position of the cursor.
  - **Parameters:**
    - `evt` (Event): The event object containing cursor position.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/app.js#L274)**

- `setEventListeners(node)`: Sets event listeners for a node.
  - **Parameters:**
    - `node` (Object): The node to set event listeners for.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/app.js#L322)**

- `getMousePosOnCanvas(canvas, e, scroll)`: Gets the position of the cursor on the canvas.
  - **Parameters:**
    - `canvas` (Element): The canvas element.
    - `e` (Event): The event object.
    - `scroll` (Object): The scroll position.
  - **Returns:** Object - The position of the cursor.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/app.js#L375)**

- `showNodeDataContainer(nodeData)`: Displays the node data container with information about a node.
  - **Parameters:**
    - `nodeData` (Object): The data of the node to display.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/app.js#L392)**

- `resizeNodes(nodes)`: Resizes the nodes based on their popularity and other factors.
  - **Parameters:**
    - `nodes` (Map): The map of nodes to resize.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/app.js#L440)**

- `findAllConnectedComponents()`: Finds all connected components in the network.
  - **Parameters:** None
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/app.js#L407)**

- `calculateAdjustedClosenessCentrality()`: Calculates the adjusted closeness centrality of all nodes.
  - **Parameters:** None
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/app.js#L480)**

- `bfsShortestPath(graph, startNode)`: Calculates the shortest paths between all nodes.
  - **Parameters:**
    - `graph` (Map): The map of nodes (graph).
    - `startNode` (Object): The starting node for BFS.
  - **Returns:** Object - The distances from the start node to all other nodes.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/app.js#L520)**

- `selectNode(node)`: Selects a node and highlights it.
  - **Parameters:**
    - `node` (Object): The node to select.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/app.js#L463)**

- `deselectNode()`: Deselects the currently selected node and removes the highlight.
  - **Parameters:** None
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/app.js#L484)**

- `showMobile(nodeData)`: Shows the selected node options container with the right data when a node is selected.
  - **Parameters:**
    - `nodeData` (Object): The data of the selected node.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/app.js#L505)**

- `updateFriendList(nodeData)`: Updates the friend list for the selected node.
  - **Parameters:**
    - `nodeData` (Object): The data of the selected node.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/app.js#L515)**

- `updateFeedList(nodeData)`: Updates the feed list for the selected node.
  - **Parameters:**
    - `nodeData` (Object): The data of the selected node.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/app.js#L529)**

- `updateLikedList(nodeData)`: Updates the liked list for the selected node.
  - **Parameters:**
    - `nodeData` (Object): The data of the selected node.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/app.js#L548)**

- `checkInfoLinkRefs(nodeId)`: Checks which nodes have an info link with a given node.
  - **Parameters:**
    - `nodeId` (Number): The ID of the node to check.
  - **Returns:** Array - The list of nodes with info links.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/app.js#L569)**

- `showPreLink(from)`: Shows a link that follows the cursor.
  - **Parameters:**
    - `from` (Object): The starting point of the link.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/app.js#L590)**

- `frameLooper()`: Automatically plays simulation steps
  -  **Explanation:**
  
     The function calls its self to request the next frame/step. The timeout prevents this from happening too quickly.
  
  -  **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/app.js#L800)**

## Event Listeners

- Various event listeners are set up to handle user interactions such as clicking, hovering, and changing input values.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/app.js#L46)**

## Global Variables

- `nodes`: Global map of nodes.
- `links`: Global map of links.
- `selectedNode`: Variable to keep track of the selected node.
- `hoveredNode`: Variable to keep track of the hovered node.
- `filteredEdges`: List of filtered edges.
- `canvas`: The canvas element.
- `canvasContainer`: The container for the canvas.
- `canvasSize`: The size of the canvas.
- `nodeDataContainer`: Container to display node data.
- `selectedNodeOptions`: Options for the selected node.
- `generalOptions`: General options for the application.
- `randomPeopleButton`: Button to add random people.
- `randomContentButton`: Button to add random content.
- `deleteNodeButton`: Button to delete a node.
- `calcClosenessCentrality`: Button to calculate closeness centrality.
- `increasedPopularityInput`: Input to increase the popularity of a node.
- `calcGroupsButton`: Button to calculate groups.
- `countInputs`: Input elements for counters.
- `legendListItems`: List items for the legend.

## Imported Classes

- `Person`: Represents a person in the network.
- `Post`: Represents a social media post in the network.
- `Edge`: Represents an edge (connection) between nodes.
- `Cursor`: Manages the cursor state and appearance.
- `UserData`: Handles user data and post data.
- `FileHandler`: Handles importing and exporting of network data.
- `WebData`: Manages web-related data like battery status and time updates.
