[setState explained](https://css-tricks.com/understanding-react-setstate/)
* `setState()` - only legit way to update state after initial state setup -e.g. `setState({ searchTerm: event.target.value })`
* Reconciliation: user input > setState() triggered > rerender with new state
* rule of thumb: never mutate state directly - always use setState() - mutating directly no rerender
* pass a function to setState - increment/decrement for example
* Object.assign() - used to copy data from a source object to a target object
* previousState
* n.b. setState only way to update, can pass an object or function through setState(), pass a function when cyou can to update state multiple times, don't depend on this.state immediately after calling setState - make use of updater function intead

***

[functional vs class components](https://medium.com/@Zwenza/functional-vs-class-components-in-react-231e3fbd7108)
* use functional when doesn't have a state or need a lifecycle hook, otherwise stick with class components
* react components
  * either: JS fxn that accepts props and returns a react element: 
```
function Welcome(props {
       return <h1>Hello, {props.name}</h1>;
}
```
  * or: E6 class syntax to write componenets looks like:
```
class Welcome extends React.Component {
  render() {
    return <h1>Hellow, {this.props.name}</h>;
  }
}
```
* n.b. if you need a state in your component, you need to create a class component or lift the state up to the parent component and pass it down the functional component via props
* need to use class if need lifecycle hooks
* why functional components at all?
  * easier to read and test - like plain JS functions
  * less code
  * best practices
  * performance

***

[handling events](https://facebook.github.io/react/docs/handling-events.html)

***
[forms](https://facebook.github.io/react/docs/forms.html)
