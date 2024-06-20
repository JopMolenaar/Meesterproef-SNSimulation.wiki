# Meesterproef SNSimulation

* Algemeen hoe we code schrijven -> object oriented
* Code conventions

## Classes & Methods

| Class | Explanation | Methods |
| --- | --- | --- |
| [`App()`](https://github.com/JopMolenaar/Meesterproef-SNSimulation/wiki/%F0%9F%8E%9B%EF%B8%8F-App-(main-file)) | Initializes and manages the main application logic. | `calculatePostPopularity(numOfReaders)`, `calculatePersonPopularity(numOfFriends, numOfInfoRefs)`, `resizeCanvas()`, `findAllConnectedComponents()`, `resizeNodes(nodes)`, `drawRandom(label, count, userData)`, `spawnNode(evt)`, `setEventListeners(node)`, `getMousePosOnCanvas(canvas, e, scroll)`, `showNodeDataContainer(nodeData)`, `getNodesWithReaders(nodes)`, `showMobile(nodeData)`, `updateFriendsList(nodeData, node)`, `addFriendToFriendList(friendsUl, friend, nodeData)`, `updateAddFriendsList(nodeData)`, `addFriendToAddFriendList(friendsUl, friend, nodeData)`, `updateFeedList(nodeData)`, `addPostToFeedList(feedUl, item, nodeData)`, `updateLikedList(nodeData)`, `deleteButtonLikes.click`, `addPostToLikedList(likedUl, item, nodeData)`, `checkInfoLinkRefs(nodeId)`, `showPreLink(from)`, `selectNode(node)`, `deselectNode()`, `calculateAdjustedClosenessCentrality()`, `bfsShortestPath(graph, startNode)`, `stepAllNodes()`, `framelooper()`, `navigateToPage(pageId)` |
| [`Node()`](https://github.com/JopMolenaar/Meesterproef-SNSimulation/wiki/%F0%9F%94%B5-Node) | Represents a node in the network. | `draw(context)`, `switch(state)`, `linkHandler(node)`, `friendsHandler(friendNode)`, `itemHandler(item)` |
| [`Person()`](https://github.com/JopMolenaar/Meesterproef-SNSimulation/wiki/person) extends `Node()` | Represents a person in the network. | `readSocialMediaPost(nodes, links)`, `forwardSocialMediaPost(links)`, `receiveSocialMediaPost(sender, post, relationshipScore, links)`, `calculateScore(myScore, post)`, `manageRelationships(links)`, `addFriendThroughContent(links)`, `moveNode(links)`, `moveLinks(links)`, `findLink(node, links)`, `step(nodes, links)`, `spawnForwardButtons(links, filteredEdges)`, `removeForwardButtons()`, `addFriend(node, links, score)`, `removeFriend(node, links)`, `addItemLink(item, from, links, score)`, `removeItemLink(item, links)`, `addInfoLink(from, to, links, score)`, `removeInfoLink(from, to, links)` |
| [`Post()`](https://github.com/JopMolenaar/Meesterproef-SNSimulation/wiki/post) extends `Node()` | Represents a social media post in the network. |  |
| [`Edge()`](https://github.com/JopMolenaar/Meesterproef-SNSimulation/wiki/%E3%80%B0%EF%B8%8F-Edge) | Represents an edge (connection) between two nodes. | `drawLink(startPoint, endPoint)`, `calcAngle(pointA, pointB)` |
| [`UserData()`](https://github.com/JopMolenaar/Meesterproef-SNSimulation/wiki/%F0%9F%92%BD-UserData-(API)) | Handles user data and post data, fetching both fake and real data from APIs. | `fetchUserData(url)`, `get(key)`, `getPosts(userId)`, `fetchPostData(postId)`, `fetchRealPostData(postId)`, `xmlToJson(xml)`, `filter(criteria)`, `reduce(callback, initialValue)` |
| [`WebData()`](https://github.com/JopMolenaar/Meesterproef-SNSimulation/wiki/%F0%9F%93%8A-WebData) | Manages web-related data like battery status and time updates. | `updateBatteryStatus(status)`, `getBatteryStatus()`, `updateTime()` |
| [`FileHandler()`](https://github.com/JopMolenaar/Meesterproef-SNSimulation/wiki/%F0%9F%93%82-Import-&-Export-(FileHandler)) | Handles importing and exporting of network data. | `mapToArray(map)`, `export(nodes)`, `import(nodes, links)` |
| [`Cursor()`](https://github.com/JopMolenaar/Meesterproef-SNSimulation/wiki/%E2%86%96%EF%B8%8F-Cursor) | Manages cursor state and appearance. |  |
| [`Onboarding()`](https://github.com/JopMolenaar/Meesterproef-SNSimulation/wiki/Onboarding) | Handles the onboarding process for new users. |  |

