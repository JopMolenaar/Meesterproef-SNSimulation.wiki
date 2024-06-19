**File:** `Meesterproef-SNSimulation/js/UserData.js`

## Methods

- `fetchUserData(url)`: Retrieves user data from a specified URL.
  - **Parameters:**
    - `url` (string): The URL from which to fetch user data.
  - **Returns:** Promise<Object> - The fetched user data.

    **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/UserData.js#L10)**

- `get(key)`: Gets a specific piece of user data by key.
  - **Parameters:**
    - `key` (string): The key to look up in the user data.
  - **Returns:** any - The value associated with the key.

    **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/UserData.js#L20)**

- `getPosts(userId)`: Fetches posts made by a specific user.
  - **Parameters:**
    - `userId` (string): The ID of the user whose posts to fetch.
  - **Returns:** Promise<Array> - An array of posts.

    **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/UserData.js#L30)**

- `fetchPostData(postId)`: Retrieves detailed information about a specific post.
  - **Parameters:**
    - `postId` (string): The ID of the post to fetch.
  - **Returns:** Promise<Object> - The detailed post data.

    **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/UserData.js#L40)**

- `fetchRealPostData(postId)`: Fetches real-time data for a specific post.
  - **Parameters:**
    - `postId` (string): The ID of the post to fetch real-time data for.
  - **Returns:** Promise<Object> - The real-time post data.

    **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/UserData.js#L50)**

- `xmlToJson(xml)`: Converts XML data to JSON format for easier manipulation.
  - **Parameters:**
    - `xml` (string): The XML data to convert.
  - **Returns:** Object - The converted JSON object.

    **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/UserData.js#L60)**

- `filter(criteria)`: Filters the user data according to specified criteria.
  - **Parameters:**
    - `criteria` (Object): The criteria to filter the data.
  - **Returns:** Array - The filtered user data.

    **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/UserData.js#L70)**

- `reduce(callback, initialValue)`: Reduces the user data to a single value based on a reduction function.
  - **Parameters:**
    - `callback` (Function): The function to apply for reduction.
    - `initialValue` (any): The initial value for the reduction.
  - **Returns:** any - The reduced value.

    **[View Code](https://github.com/JopMolenaar/Meesterproef-SNSimulation/blob/main/js/UserData.js#L80)**

# Fetch User Data from API

This guide explains how to use an asynchronous function to fetch user data from the [randomuser.me](https://randomuser.me) API and process the fetched data. The function retrieves a specified number of user profiles, extracts the necessary details, and stores them in an array.

## Code Explanation

Here is the complete code snippet with detailed comments:

```javascript
async fetchUserData(count) {
    // Fetch user data from the randomuser.me API
    const response = await fetch(`https://randomuser.me/api/?results=${count}`);
    
    // Parse the JSON response
    const data = await response.json();

    // Iterate over each person in the results array
    data.results.forEach((person) => {
        // Create an object with the person's image URL and full name
        let personData = {
            image: person.picture.large, // User's large picture URL
            username: person.name.first + " " + person.name.last, // User's full name
        };
        
        // Add the person's data to the preFetchedData array
        this.preFetchedData.push(personData);
    });
}
```

# Detailed Function Breakdown

## Function Definition
- `async fetchUserData(count)`: An asynchronous function named `fetchUserData` that takes a single parameter `count`. The `async` keyword allows the function to use `await` inside it.

## Fetching Data
- `const response = await fetch(...)`: Uses the `fetch` API to make an HTTP GET request to `https://randomuser.me/api/?results=${count}`. The `await` keyword pauses the function execution until the promise returned by `fetch` resolves. The number of results is determined by the `count` parameter.

## Parsing Response
- `const data = await response.json();`: The response from `fetch` is a `Response` object. The `json` method is called on this object to parse the response body as JSON. `await` pauses execution until the promise resolves with the parsed JSON data.

## Processing Data
- `data.results.forEach((person) => { ... });`: The `data` object contains a `results` array with user data. The `forEach` method iterates over each `person` in this array.

## Extracting and Storing User Data
Inside the `forEach` loop, a `personData` object is created with two properties:
- `image`: The URL to the user's large picture.
- `username`: The user's first and last name concatenated with a space.

This `personData` object is then pushed to the `preFetchedData` array of the class or object.
