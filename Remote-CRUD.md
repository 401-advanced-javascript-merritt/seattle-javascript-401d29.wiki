Reddit Example:
* uses redux
* actions:
  * select subreddit
  * invalidate subreddit
  * request posts
  * receive posts
  * fetch posts
  * should fetch posts
  * fetch posts if needed

* Reducers: 
 * 1. returns the selected subreddit
 * 2. posts: listens for invalidate subreddit, request posts, receive posts.
 * 3. posts by subreddit: listen to invalidate subreddit, receive posts, request posts.

* Components:
 * index
 * asyncApp:
   * handles all functions
   * passes data from the props to children
 * picker: 
   * renders data passed through by props
 * posts:
   * renders posts passed through by props.