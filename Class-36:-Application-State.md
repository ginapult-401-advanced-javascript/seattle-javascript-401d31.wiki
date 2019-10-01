[world's easiest guide to redux](https://medium.freecodecamp.org/understanding-redux-the-worlds-easiest-guide-to-beginning-redux-c695f45546f6)
Redux:
* helps you write apps that behave consistently
* takes away some of the hassles of state management in large apps
* ensures testability
* solves the problems of keeping all state in top-level and having a lot of data changing in app over time
* in large apps with many moving pieces, state management is huge concern
* logging, hot reloading, time travel, universal apps, record and replay
* over 60% of React apps use redux
* maintain larger production codebases built in React and Redux
* learn new ways of doing common things
Explained to a 5 year old
* intention/action: withdraw money...
  * make request to cashier
  * cashier follows due process to withdraw money from vault
  * cashier gives you money
* VAULT = redux store, which keeps your money or state intact/safe - the SINGLE SOURCE OF TRUTH
* MONEY = state of your application
Redux principles
* CASHIER = the reducer
1. One application state object managed by one store
2. State is read-only, the only way to change is to emit an action, an object describing what happened - action always has a type that describes the action 
3. Convey your action to the reducer - process called dispatching an action - sending off the action to the reducers, which know what to do like the cashiers - it always returns your new state - to specify how the state tree is transformed by actions, you write pure reducers

Structure of the App
* index.js - renders an <App /> component to the DOM
* App component - comprised of a <HelloWorld /> component
* HelloWorld component takes in a tech prop, which is responsible for the tech displayed to the user

State object
* state = { tech:"react" } 
* <HelloWorld tech={this.state.tech} />

Refactor App to use Redux - take away the state object and have it managed in Redux (the state manager for our app)

Redux
* state manager
* predictable state container for JS apps
* has a store (like bank vault) to manage your state
* remove current state object from App
* create Redux store:
```
import { createStore } from 'redux';
const store = createStore(reducer);
```
* store and reducer are always in sync (like vault and cashier); reducer is always "talking" to the store
* reducers are the most important concept in redux
* reducers take in two parameters - state of the app and the action
* reducers called with state and action
* reducers always returns something - for redux reducers it is the new state of the application
* initialState - can set initial deposit - 2nd argument of createStore function call: const store = createStore(reducer, initialState);
* createStore has three exposed methods: getState - returns current state


