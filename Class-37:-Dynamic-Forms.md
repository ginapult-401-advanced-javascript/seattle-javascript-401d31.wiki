[building forms in react](https://www.codementor.io/blizzerand/building-forms-using-react-everything-you-need-to-know-iz3eyoq4y)
* creating a form - controlled component vs uncontrolled
  * stateful, reactive approach to building forms in React
![](https://process.filestackapi.com/cache=expiry:max/Qb7pi8kTzenybAUcijaB)
* each input element gets a component of its own - called dumb components
* container maintains the state
* use a callback function to handle form events and use the container's state to store the form data
* callback function triggered on events - change of form values and form submission
* function pushes form values to local state and datea is controlled by the component
* values displayed as this.state.value - because using value attribute
* uncontrolled - for creating input forms - more like traditional HTML  - elements maintain their own state