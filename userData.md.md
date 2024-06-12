# userData

**File:** `Meesterproef-SNSimulation/js/UserData.js`

## Methods

- `fetchUserData(url)`: Fetches user data from an external source.
  - **Parameters:**
    - `url` (string): The URL to fetch user data from.
  - **Returns:** Promise<Object> - The fetched user data.

- `get(key)`: Retrieves a specific piece of user data.
  - **Parameters:**
    - `key` (string): The key of the data to retrieve.
  - **Returns:** any - The value associated with the key.

- `getPosts(userId)`: Fetches the posts associated with the user.
  - **Parameters:**
    - `userId` (string): The ID of the user.
  - **Returns:** Promise<Array> - The list of posts.

- `fetchPostData(postId)`: Retrieves detailed information about a specific post.
  - **Parameters:**
    - `postId` (string): The ID of the post.
  - **Returns:** Promise<Object> - The post data.

- `fetchRealPostData(postId)`: Fetches real-time data about a specific post.
  - **Parameters:**
    - `postId` (string): The ID of the post.
  - **Returns:** Promise<Object> - The real-time post data.

- `xmlToJson(xml)`: Converts XML data to JSON format.
  - **Parameters:**
    - `xml` (string): The XML data to convert.
  - **Returns:** Object - The converted JSON object.

- `filter(criteria)`: Filters the user data based on specific criteria.
  - **Parameters:**
    - `criteria` (Object): The criteria to filter data.
  - **Returns:** Array - The filtered data.

- `reduce(callback, initialValue)`: Reduces the user data to a single value.
  - **Parameters:**
    - `callback` (Function): The reduction function.
    - `initialValue` (any): The initial value for the reduction.
  - **Returns:** any - The reduced value.
