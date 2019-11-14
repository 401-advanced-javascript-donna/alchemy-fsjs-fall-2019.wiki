Since within Redux, the object is to never mutate state, `Object.assign` has been the go-to method to create copes of objects with new or updated values. As an example:
```
function someApp(state, action) {
  switch(action.type) {
    case DO_SOMETHING:
      return Object.assign({}, state, {
        doSomething: action.thing
      })
    default:
      return state
  }
}
```
While this is effective, it can make reducers cumbersome due to its verbose syntax.

Alternatively, the object spread syntax can be used to accomplish the same thing, by just using `...`. The object spread operator is conceptually similar to the array spread operator. Here's an example using the object spread operator instead of `Object.assign()`:
```
function someApp(state, action) {
  switch (action.type) {
    case DO_SOMETHING:
      return { ...state, doSomething: action.thing }
    default:
      return state
  }
}
```

Important to note with the Object Spread Operator, it creates a shallow clone of the original object, so for multidimensional source objects, and elements in the copied object at a greater depth than one, are only references to the original object. This means that the Object Spread Operators is reliable to deep cloning objects. 