[react basics recap](https://medium.freecodecamp.org/these-are-the-concepts-you-should-know-in-react-js-after-you-learn-the-basics-ee1d2f4b8030)
## 1. component lifecycle
![](https://cdn-media-1.freecodecamp.org/images/1*U13Mlxz_ktcajaeJCyYkwg.png)
* mounting - birthing the component
  * constructor initializes the component state
  * getDerivedStateFromProps (not used much)
  * render - returns JSX - React "mounts" onto the DOM
  * componentDidMount method runs - where you do async calls to DBs or to directly manipulate the DOM
* updating - triggered every time state or props change
  * getDerivedStateFromProps called (no constructor)
  * shouldComponentUpdate - runs - compares old props/state with the new set of props/state - re-render by returning true or false - if it returns false, the update cycle ends, otherwise, re-renders and getSnapshotBeforeUpdate runs after (limited use)
  * componentDidUpdate runs - you can use it to make asyn calls or manipulate the DOM
* unmounting - removing a component from the DOM
  * React runs componentWillUnmount right before it's removed - cleans up connects such as websockets or intervals
* other lifecycle methods
  * forceUpdate - directly causes a re-render - should be avoided
  * getDerivedStateFromError - runs when error in a component, can update state to reflect that an error occurred - use copiously!
![](https://cdn-media-1.freecodecamp.org/images/1*f6eAmkAEw-wFCNkkICOVXA.png)

## 2. Higher-Order Components (HOCs)
* HOCs are functions that take a component and return a new component
* HOCs allow us to abstract shared logic between components into a single overarching component
* use case: authorization
  * AuthWrapper component - takes a prop called isLoggedIn and returns WrappedComponent or p tag based on whether prop is true or false

## 3. React State and setState()
* n.b. when there's a state change, React will triger a re-render on that component (unless shouldComponentUPdate to say otherwise)
* changing state
  * the only way is through setState method - takes an object and merges it into the current state
    * setState is async - won't update exactly after you call setState - to help with this, it can take a callback function

***
props.children
browser router tutorial