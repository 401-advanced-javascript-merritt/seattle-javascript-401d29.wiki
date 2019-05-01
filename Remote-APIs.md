Async Actions:
* important moments are when you start a call and when you receive an answer.
* want to dispatch three actions:
  * request begins
  * finished successfully
  * request failed
* best practice to design state before getting reqs/res

Redux Thunk: 
* lets you communicate async with external api.
* helps dispatch actions that follow lifecycle request to api.
* lets you return a function instead of an object.

React Suspense:
* Use to replace a loading spinner
* deferrs rendering part of the app until some data/resource has been fetched. 
* ex. slack does,t load all chats right away, loads some blank templates in the right shape.