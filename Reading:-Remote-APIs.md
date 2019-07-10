Async Actions
* Crucial moments in time:
     * the moment you start the call
     * the moment when you receive an answer (or a timeout)
* For API requests you will want to dispatch at least three different actions
     * An action informing the reducers that the request began
     * An action informing the reducers that the request finished successfully
     * An action informing the reducers that the request failed 
     * Can use dedicated status fields
```
{ type: 'FETCH_POSTS' }
{ type: 'FETCH_POSTS', status: 'error', error: 'Oops' }
{ type: 'FETCH_POSTS', status: 'success', response: { ... } }
```

   or separate them by types
```
{ type: 'FETCH_POSTS_REQUEST' }
{ type: 'FETCH_POSTS_FAILURE', error: 'Oops' }
{ type: 'FETCH_POSTS_SUCCESS', response: { ... } }
```

Redux Thunk
* Is a middleware that lets you call action creators that return functions rather than an action object
     * That function receives the store’s dispatch method, which is then used to dispatch regular synchronous actions inside the body of the function

React Suspense
* Helps with handling async operations in respects to regard to CPU power and data fetching
* Allows us to defer rendering part of your application tree until some condition is met 