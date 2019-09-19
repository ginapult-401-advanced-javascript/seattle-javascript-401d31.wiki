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
* n.b. when there's a state change, React will trigger a re-render on that component (unless shouldComponentUPdate to say otherwise)
* changing state
  * the only way is through setState method - takes an object and merges it into the current state
    * setState is async - won't update exactly after you call setState - to help with this, it can take a callback function
      * the function allows for a static copy of the state that will never change on its own & it queues the setState calls so they run in order
![](https://cdn-media-1.freecodecamp.org/images/1*UaRuXtcBpVGrHHNknBAKTw.png)

## 4. React Context
* this is a global state for components
* allows you to share data without having to pass props down all the way through the DOM tree
* how to do it... so our child component has access to global context - can then change the "name" attribute in state to "id"
  * take initial context state - the object we passed to React.createContext() - and set it as our wrapper component's state
  * define methods using to change state
  * wrap component in Context.Provider component

## 5. Stay up to date with React

***
[props.children](https://codeburst.io/a-quick-intro-to-reacts-props-children-cb3d2fce4891)
* this.props.children for state functions, props.children for stateless functions
* it is used to display whatever you include between the opening and closing tags when INVOKING a component e.g.
```
const Picture = (props) => {
  return (
    <div>
      <img src={props.src}/>
      {props.children}
    </div>
  )
}
```
^^^ stateless, therefore no "this" keyword
* when this component is invoked, the children will be rendered - props.children is just a reference to what is between the openign and closing tags
* invoke with <Picture /> or <Picture> </Picture> and place more code in between


***
[browser router tutorial](https://blog.pshrmn.com/simple-react-router-v4-tutorial/)
* choose router, create routes, navigate between routes using links
* npm install --save react-router-dom
* the Router - BrowserRouter (dynamic websites), HashRouter (static websites)
* rendering a <Router>
`import { BrowserRouter } from 'react-router-dom';`
`ReactDOM.render((<BrowserRouter><App /></BrowserRouter>), document.getElementById('root'));`
* the <App> - application defined within the App component
  * simplify - split to Header and Main
    * Main - Render our routes here
### Routes
* Route component - main building block of React Router - use a <Route> element anywhere you want to only render content based on location's pathname
#### Path
* A route expects a path prop - string that describes pathname that the route matches - e.g. `<Route path='/roster'/>
* matching paths - React Router uses path-to-regexp package to match route elements path prop to current location (path === pathname) - path must be absolute currently
#### Creating our routes
* makes sense to render the routes in the sam eplace - can use the <Switch> component to group Routes - it iterates over its children elements(the routes) and only renders the first one that matches the current pathname
```
<Switch>
  <Route exact path='/' component={Home}/>
  {/* both /roster and /roster/:number begin with /roster */}
  <Route path='/roster' component={Roster}/>
  <Route path='/schedule' component={Schedule}/>
</Switch>
```
What the Route renders...
* three props, only one to be provided to the Route element:
  * component - returns a new element with component type - typical
  * function - function that returns a react element; useful for inline rendering and passing extra props to the element - typical
  * children - function that returns a react element; will always be rendered regardless of whether the route's path matches current location (unlike prior two) - ocassional
```
<Route path='/page' component={Page} />
const extraProps = { color: 'red' }
<Route path='/page' render={(props) => (
  <Page {...props} data={extraProps}/>
)}/>
<Route path='/page' children={(props) => (
  props.match
    ? <Page {...props}/>
    : <EmptyPage {...props}/>
)}/>
```
#### Main - root structure complete, let's actually render our routes
* render <Switch> and <Routes> inside Main - will place the HTML generated by a matched route inside of a <main> DOM node
```
import { Switch, Route } from 'react-router-dom'
function Main() {
  return (
    <main>
      <Switch>
        <Route exact path='/' component={Home}/>
        <Route path='/roster' component={Roster}/>
        <Route path='/schedule' component={Schedule}/>
      </Switch>
    </main>
  );
}
```
n.b. `exact` prop - used to state that the route should only match when absolute match

##### Nested Routes
* within <Roster> component, two paths:
  * /roster
  * /roster/:number
```
function Roster() {
  return (
    <Switch>
      <Route exact path='/roster' component={FullRoster}/>
      <Route path='/roster/:number' component={Player}/>
    </Switch>
  );
}
```
```
function Roster() {
  return (
    <div>
      <h2>This is a roster page!</h2>
      <Switch>
        <Route exact path='/roster' component={FullRoster}/>
        <Route path='/roster/:number' component={Player}/>
      </Switch>
    </div>
  );
}
```
#### Path Params
* add path params to our route's path string

### Links
* navigate between pages
```
import { Link } from 'react-router-dom'
function Header() {
  return (
    <header>
      <nav>
        <ul>
          <li><Link to='/'>Home</Link></li>
          <li><Link to='/roster'>Roster</Link></li>
          <li><Link to='/schedule'>Schedule</Link></li>
        </ul>
      </nav>
    </header>
  );
}
```
* <Link>s use the prop to describe the location they should navigate to - can be a string or a location object (with pathname, search, hash, and state properties) - when string, converted into location object
### Other stuff
* locations are object with properties to describe different parts of a url: `{ pathname: '/', search: '', hash: '', key: 'abc123' state: {} }`
* you can render a pathless Route which matches every location - useful for accessing methods and variables
* if use the children prop, the route will render even when its path does not match the current location
* route and switch components both can take a location prop - allows for matching using location that is different than the current URL
* route and switch components also are passed a staticContext prop - but only when doing server-side rendering