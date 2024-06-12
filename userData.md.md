# userData

**File:** `Meesterproef-SNSimulation/js/UserData.js`

## Methods

- `fetchUserData(url)`: Retrieves user data from a specified URL.
  - **Parameters:**
    - `url` (string): The URL from which to fetch user data.
  - **Returns:** Promise<Object> - The fetched user data.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/UserData.js#L10)**

- `get(key)`: Gets a specific piece of user data by key.
  - **Parameters:**
    - `key` (string): The key to look up in the user data.
  - **Returns:** any - The value associated with the key.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/UserData.js#L20)**

- `getPosts(userId)`: Fetches posts made by a specific user.
  - **Parameters:**
    - `userId` (string): The ID of the user whose posts to fetch.
  - **Returns:** Promise<Array> - An array of posts.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/UserData.js#L30)**

- `fetchPostData(postId)`: Retrieves detailed information about a specific post.
  - **Parameters:**
    - `postId` (string): The ID of the post to fetch.
  - **Returns:** Promise<Object> - The detailed post data.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/UserData.js#L40)**

- `fetchRealPostData(postId)`: Fetches real-time data for a specific post.
  - **Parameters:**
    - `postId` (string): The ID of the post to fetch real-time data for.
  - **Returns:** Promise<Object> - The real-time post data.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/UserData.js#L50)**

- `xmlToJson(xml)`: Converts XML data to JSON format for easier manipulation.
  - **Parameters:**
    - `xml` (string): The XML data to convert.
  - **Returns:** Object - The converted JSON object.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/UserData.js#L60)**

- `filter(criteria)`: Filters the user data according to specified criteria.
  - **Parameters:**
    - `criteria` (Object): The criteria to filter the data.
  - **Returns:** Array - The filtered user data.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/UserData.js#L70)**

- `reduce(callback, initialValue)`: Reduces the user data to a single value based on a reduction function.
  - **Parameters:**
    - `callback` (Function): The function to apply for reduction.
    - `initialValue` (any): The initial value for the reduction.
  - **Returns:** any - The reduced value.
  - **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/UserData.js#L80)**
