**File:** `Meesterproef-SNSimulation/js/FileHandler.js`

## Description

The `FileHandler` class handles the importing and exporting of network data. It provides methods to convert maps to arrays, export network data to a JSON file, and import network data from a JSON file.

## Methods

- `mapToArray(map)`: Converts a map to an array of objects. Each object represents an item from the map, including nested maps and ignoring HTML elements.
  - **Parameters:**
    - `map` (Map): The map to convert to an array.
  - **Returns:** Array - The array representation of the map.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/FileHandler.js#L7)**

- `export(nodes)`: Exports the network nodes to a JSON file. Prompts the user for a filename and creates a downloadable file with the network setup.
  - **Parameters:**
    - `nodes` (Map): The map of nodes to export.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/FileHandler.js#L25)**

- `import(nodes, links)`: Imports network nodes and links from a JSON file. Prompts the user to select a file and updates the nodes and links based on the file content.
  - **Parameters:**
    - `nodes` (Map): The map of nodes to update with imported data.
    - `links` (Map): The map of links to update with imported data.
  - **Returns:** Promise - Resolves when the import is complete.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/FileHandler.js#L50)**
