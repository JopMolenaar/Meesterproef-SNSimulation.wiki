**File:** `Meesterproef-SNSimulation/js/main.js`

## Description

This file initializes and handles the main application logic for the network simulation, including event listeners, canvas resizing, and node management. It imports various classes and sets up global variables, event listeners, and functions to manage the network.

## Imported Classes

- `Person`: Represents a person in the network.
- `Post`: Represents a social media post in the network.
- `Edge`: Represents an edge (connection) between nodes.
- `Cursor`: Manages the cursor state and appearance.
- `UserData`: Handles user data and post data.
- `FileHandler`: Handles importing and exporting of network data.
- `WebData`: Manages web-related data like battery status and time updates.
- `Onboarding`: Manages the onboarding process for new users.

## Methods

- `resizeCanvas()`: Sets the canvas size to the window size.
  - **Parameters:** None
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/ecffb156a5c277fe63f4c40edb9c55388eb73eb2/js/app.js#L304-L310)**

- `calculatePostPopularity(numOfReaders)`: Calculates the popularity of a post based on the number of readers.
  - **Parameters:**
    - `numOfReaders` (Number): Number of readers of the post.
  - **Returns:** Number - The calculated popularity.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/ecffb156a5c277fe63f4c40edb9c55388eb73eb2/js/app.js#L290-L292)**

- `calculatePersonPopularity(numOfFriends, numOfInfoRefs)`: Calculates the popularity of a person based on the number of friends and info-links.
  - **Parameters:**
    - `numOfFriends` (Number): Number of friends of the person.
    - `numOfInfoRefs` (Number): Number of info-links of the person.
  - **Returns:** Number - The calculated popularity.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/ecffb156a5c277fe63f4c40edb9c55388eb73eb2/js/app.js#L299-L301)**

- `findAllConnectedComponents()`: Finds all connected components in the network.
  - **Parameters:** None
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/ecffb156a5c277fe63f4c40edb9c55388eb73eb2/js/app.js#L313-L362)**

- `resizeNodes(nodes)`: Resizes the nodes based on their popularity and other factors.
  - **Parameters:**
    - `nodes` (Map): The map of nodes to resize.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/ecffb156a5c277fe63f4c40edb9c55388eb73eb2/js/app.js#L368-L378)**

- `drawRandom(label, count, userData)`: Draws random nodes (persons or social media posts) on the canvas.
  - **Parameters:**
    - `label` (String): The label for the type of nodes ("Person" or "Social Media Post").
    - `count` (Number): The number of nodes to draw.
    - `userData` (Array): The data to use for drawing the nodes.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/ecffb156a5c277fe63f4c40edb9c55388eb73eb2/js/app.js#L386-L423)**

- `spawnNode(evt)`: Spawns a node on the canvas at the position of the cursor.
  - **Parameters:**
    - `evt` (Event): The event object containing cursor position.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/ecffb156a5c277fe63f4c40edb9c55388eb73eb2/js/app.js#L429-L461)**

- `setEventListeners(node)`: Sets event listeners for a node.
  - **Parameters:**
    - `node` (Object): The node to set event listeners for.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/ecffb156a5c277fe63f4c40edb9c55388eb73eb2/js/app.js#L469-L546)**

- `getMousePosOnCanvas(canvas, e, scroll)`: Gets the position of the cursor on the canvas.
  - **Parameters:**
    - `canvas` (Element): The canvas element.
    - `e` (Event): The event object.
    - `scroll` (Object): The scroll position.
  - **Returns:** Object - The position of the cursor.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/ecffb156a5c277fe63f4c40edb9c55388eb73eb2/js/app.js#L554-L567)**

- `showNodeDataContainer(nodeData)`: Displays the node data container with information about a node.
  - **Parameters:**
    - `nodeData` (Object): The data of the node to display.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/ecffb156a5c277fe63f4c40edb9c55388eb73eb2/js/app.js#L574-L586)**

- `checkInfoLinkRefs(nodeId)`: Checks which nodes have an info link with a given node.
  - **Parameters:**
    - `nodeId` (Number): The ID of the node to check.
  - **Returns:** Array - The list of nodes with info links.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/ecffb156a5c277fe63f4c40edb9c55388eb73eb2/js/app.js#L930-L941)**

- `showPreLink(from)`: Shows a link that follows the cursor.
  - **Parameters:**
    - `from` (Object): The starting point of the link.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/ecffb156a5c277fe63f4c40edb9c55388eb73eb2/js/app.js#L947-L972)**

- `selectNode(node)`: Selects a node and highlights it.
  - **Parameters:**
    - `node` (Object): The node to select.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/ecffb156a5c277fe63f4c40edb9c55388eb73eb2/js/app.js#L978-L991)**

- `deselectNode()`: Deselects the currently selected node and removes the highlight.
  - **Parameters:** None
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/ecffb156a5c277fe63f4c40edb9c55388eb73eb2/js/app.js#L994-L1014)**

- `stepAllNodes()`: Performs all behaviors of the nodes in one step.
  - **Parameters:** None
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/ecffb156a5c277fe63f4c40edb9c55388eb73eb2/js/app.js#L1127-L1147)**

- `framelooper()`: Automatically plays animation frames.
  - **Parameters:** None
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/ecffb156a5c277fe63f4c40edb9c55388eb73eb2/js/app.js#L1152-L1161)**

- `navigateToPage(pageId)`: Switches pages in the mobile interface.
  - **Parameters:**
    - `pageId` (String): The ID of the page to navigate to.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/ecffb156a5c277fe63f4c40edb9c55388eb73eb2/js/app.js#L910-L924)**

### Event Listeners

- Various event listeners are set up to handle user interactions such as clicking, hovering, changing input values, and window resizing.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/main.js#L81)**

### Global Variables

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
- `increasedPopularityInput`: Input to increase the popularity of a node.
- `calcGroupsButton`: Button to calculate groups.
- `countInputs`: Input elements for counters.
- `legendListItems`: List items for the legend.
- `friendsUl`: Unordered list element for displaying friends.
- `feedUl`: Unordered list element for displaying feed items.
- `likedUl`: Unordered list element for displaying liked items.
- `addFriendsUl`: Unordered list element for displaying add friends.
- `calcSection`: Section element for displaying calculation results.
- `linkStripe`: Element for displaying links.
- `mouseMoveHandler`: Handler for mouse move events.
- `scrollMoveHandler`: Handler for scroll events.
- `canvasRect`: Rectangle representing the canvas.
- `calcGroupsBool`: Boolean for calculating groups.
- `playing`: Boolean for play/pause state.
