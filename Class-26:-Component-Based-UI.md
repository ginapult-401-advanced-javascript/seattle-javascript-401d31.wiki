[react hello world](https://facebook.github.io/react/docs/hello-world.html)
* js library, example:

```
ReactDOM.render(
  <h1>Hello, world!</h1>,
  document.getElementById('root'));
```

* new JS reminders:
  * let, const
  * class - no commas (unlike objects); this depends on how it's called
  * arrow functions
```
x => x*2 vs function(x) { return x*2;}
```

[introducing JSX](https://reactjs.org/docs/introducing-jsx.html)
* variable declaration: 

```
const element = <h1>Hello, world!</h1>;
```

* JSX is a syntax extension in JS - used with React to describe what the UI should look like - like template but with full power of JS
* JSX => React "elements"
* Basics:
  * event handling, state changes, data prep for display
  * React - loosely coupled units called "components" that contain both markeup and logic
  * React doesn't require JSX but it's helpful as a visual aid when working with UI inside JS - also allows for more useful error and warning messages
* embedding expressions in JSX
  
```
const name = 'Joe';
  const element = <h1>Hello, {name}</h1>;
  ReactDOM.render( element, document.getByElementID('root'));
```
* any valid JS expression can go inside curlies - {2+2, user.firstName, formatName(user)}
* can use if statements and for loops - e.g. 

```
if(user) { return <h1>Hello, {formatName(user)}!</h1>; } return <h1>Hello, stranger</h1>;}
```
* attributes: use quotes(strings) or curlies(expressions) to specify string literals as attributes - e.g. 

```
<div tabIndex=0> or <img src={user.avatarUrl}>
```

* use camelCase property naming convention instead of HTML attribute names - e.g. class = className and tabindex = tabIndex - in JSX
* children: JSX tags can contain children; e.g. 

```
const element = (<div><h1>Hello!</h1><h2>Nice to see you.</h2><div>);
```

* JSX prevents injection attacks - React DOM escapes aby values embedded in JSX before rendering them - nothing can be rendered not explicitly written in your app - all is converted to string first - helps prevent XSS (cross-site-scripting) attacks
* JSX represents objects - Babel compiles JSX to 

```
React.createElement() calls; e.g. const element = React.createElement('h1',{className: 'greeting'}, 'Hello, world!');
``` 

CREATES AN OBJECT called "React element"(think of them as descriptions of what you want to see on the screen: 

```
const element = {type:'h1', props: {className: 'greeting', children:'Hello, world'}};
```

[rendering elements](https://reactjs.org/docs/rendering-elements.html)
* element = what you want to see on the screen
* plain objects and cheaper to create (unlike browser DOM elements) - React DOM updated the DOM to match the React elements
* elements are what components are made of
* rendering an element into the DOM
  * root DOM node - everything inside is managed by React DOM - usually a single root DOM node
  * pass both React element and root into ReactDOM.render(): 

```
const element = <h1>Hello, world,/h1>; ReactDOM.render(element, document.getElementById('root'));
```
* React elements are immutable - once you create it, you can't change its children or attributes - like a single frame in a movie
* React only updates what's necessary, e.g. only updates the clock tick, not the entire page: 

``` 
function tick() {
const element = (
    <div>
      <h1>Hello, world!</h1>
      <h2>It is {new Date().toLocaleTimeString()}.</h2>
    </div>
  );
  ReactDOM.render(element, document.getElementById('root'));
}
setInterval(tick, 1000);
```