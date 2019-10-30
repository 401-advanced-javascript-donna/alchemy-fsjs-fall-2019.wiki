* `PropTypes` exports a range of validators to ensure valid data
* For performance reasons, `PropTypes` is only checked in development mode
* When an invalid value is used, a warning will be displayed in the console

Some examples of the JS types that can be used with `PropTypes`:
```
PropTypes.array
PropTypes.bool
PropTypes.func
PropTypes.number
PropTypes.object
PropTypes.string
PropTypes.symbol
PropTypes.element
PropTypes.elementType
```

You can also ensure that a prop is an instance of a class, limited to specific values (like an enum), an object that could be one of many types, an array or object of a certain type, along with many other options:
```
// instance of a class
PropTypes.instanceOf

// limit to specific values
PropTypes.oneOf

// object of many types
PropTypes.oneOfType

// array of type
PropTypes.arrayOf

// object of type
PropTypes.objectOf
```