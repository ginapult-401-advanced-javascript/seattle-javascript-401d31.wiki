[async options](https://redux.js.org/advanced/async-actions)
* start the call to API, receive and answer from API (or time out)
* usually these require a change in the application state - done by dispatching normal actions that will be processed by reducers synchronously
* usually for any API request, you'll want to dispatch at least three different kinds of actions:
  * action: inform reducers that request began - isFetching
  * action: inform reducers that request finished successfully - merge new data and reset isFetching
  * action: inform reducers that request failed - resetting isFetching and store error message
* async action creators - through redux thunk middleware

***

[redux thunk](https://alligator.io/redux/redux-thunk/)
* By default actions in Redux are dispatched synchronously, which is a problem for any non-trivial app that needs to communicate with an external API or perform side effects.
* Redux allows for middleware that sits between an action being dispatched and the action reaching the reducers. 
* There are two very popular middleware libraries that allow for side effects and asynchronous actions: Redux Thunk and Redux Saga.
* Redux Thunk is a middleware that lets you call action creators that return a function instead of an action object. That function receives the store’s dispatch method, which is then used to dispatch regular synchronous actions inside the body of the function once the asynchronous operations have completed.
* n.b. A thunk is a concept in programming where a function is used to delay the evaluation/calculation of an operation.

***

[react suspense](https://blog.logrocket.com/async-rendering-in-react-with-suspense-5d0eaac886c8/)
* What is React Suspense? Suspense is a React feature that aims to help with handling async operations respectively in regard to CPU power and data fetching.
* Suspense allows you to defer rendering part of your application tree until some condition is met (for example, data from an endpoint or a resource is loaded).
* Why React Suspense? SPAs that make use of a loading icon as an indicator that data is being fetched. This is a common method used to ensure good UX for apps that are fetching data from external sources. All you have to do is check if the data has been successfully fetched, and if not, show a spinner.
* The key module that makes Suspense work is the createFetcher function. 
* With Suspense, you have the ability to suspend component rendering while async data is being loaded. You can pause any state update until the data is ready, and you can add async loading to any component deep in the tree without plumbing all the props and state through your app and hoisting the logic.