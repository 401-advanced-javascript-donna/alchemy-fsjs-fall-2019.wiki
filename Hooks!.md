Hooks are a new addition in React 16.8. They let you use state and other React features without writing a class.

## Rules of Hooks
Hooks are JavaScript functions, but with two ✌️  additional rules:
* Only call Hooks **at the top level**. Don't call Hooks inside loops, conditions, or nested functions.
* Only call Hooks **from React function components**. Don't call Hooks from regular JavaScript functions.

## Built-In Hooks
React has some Built-in Hooks:
### Basic Hooks
* ` useState `
     * Returns a stateful value, and a function to update it. 
     * During the initial render, the returned state (`state`) is the same as the value passed as the first argument (`initialState`).
     * The setState function is used to update the state. It accepts a new state value and enqueues a re-render of the component.

```
const [state, setState] = useState(initialState); 
```
* ` useEffect `
     * Accepts a function that contains imperative, possibly effectful code.
     * Mutations, subscriptions, timers, logging, and other side effects are not allowed inside the main body of a function component (referred to as React’s render phase). Doing so will lead to confusing bugs and inconsistencies in the UI.
     * Instead, use useEffect. The function passed to useEffect will run after the render is committed to the screen. Think of effects as an escape hatch from React’s purely functional world into the imperative world.
     * By default, effects run after every completed render, but you can choose to fire them only when certain values have changed.

``` 
useEffect(didUpdate);
```

* ` useContext `
     * Accepts a context object (the value returned from React.createContext) and returns the current context value for that context. The current context value is determined by the value prop of the nearest `<MyContext.Provider>` above the calling component in the tree.
     * When the nearest `<MyContext.Provider>` above the component updates, this Hook will trigger a rerender with the latest context value passed to that MyContext provider.
     * Don’t forget that the argument to useContext must be the context object itself:
       * Correct: `useContext(MyContext)`
       * Incorrect: `useContext(MyContext.Consumer)`
       * Incorrect: `useContext(MyContext.Provider)`
```
const value = useContext(MyContext);
```