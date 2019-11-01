## Component Lifecycle:
* **Render Phase**: Pure, with no side effects. May be paused, aborted, or re-rendered by React.
* **Pre-Commit Phase**: Can read the DOM
* **Commit Phase**: Can run DOM, run side effects, schedule updates.

## Higher Order Components:
From the React Docs:
> A higher-order component is a function that takes a component and returns a new component.
Example: 
`const hoc = connect(state => state)const WrappedComponent = hoc(SomeComponent)`

## React State and setState():
React uses state and it’s important to understand that when there’s a state change, React will trigger a re-render on that component. The only way you should change state is via the setState method. This method takes an object and merges it into the current state. It's important to note that setState is asynchronous.

