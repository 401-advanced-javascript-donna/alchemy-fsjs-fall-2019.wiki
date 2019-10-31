The simplest way to define a component in React is to write a JavaScript function:
```
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```
It’s just a function which accepts props and returns a React element.
But you can also use the ES6 class syntax to write components.
```
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```
Previously, because a functional component is just a plain JavaScript function, you couldn't use setState() in your component. However, with the React 16.8 Hooks update, you can now use the useState hook to use state in your functional components.