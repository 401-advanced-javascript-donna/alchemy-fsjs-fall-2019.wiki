### Application-level middleware
Bind application-level middleware to an instance of the app object by using the `app.use()` and `app.METHOD()` functions, where `METHOD` is the HTTP method of the request that the middleware function handles (such as GET, PUT, or POST) in lowercase.

Example where middleware with no mount path. The function executes every time app receives are request.
```
const app = express()

app.use(function (req, res, next) {
  console.log('Time:', Date.now())
  next()
})
```

### Router-level middleware
Router-level middleware works in the same way as application-level middleware, except it is bound to an instance of `express.Router()`.

```
const router = express.Router()
```
Router-level middleware is loaded by using the `router.use()` and `router.METHOD()` functions.

The following example code replicates the middleware system that is shown above for application-level middleware, by using router-level middleware:

```
const app = express()
const router = express.Router()

// a middleware function with no mount path. This code is executed for every request to the router
router.use(function (req, res, next) {
  console.log('Time:', Date.now())
  next()
})
```
### Error-handling middleware
Define error-handling middleware functions in the same way as other middleware functions, except with four arguments instead of three, specifically with the signature `(err, req, res, next)`). Error-handling middleware always takes _**four**_ arguments, even if you don’t need to use the `next` object, you must specify it to maintain the signature

```
app.use(function (err, req, res, next) {
  console.error(err.stack)
  res.status(500).send('Something broke!')
})
```

### Built-in middleware
Express has the following built-in middleware functions:

* express.static serves static assets such as HTML files, images, and so on.
* express.json parses incoming requests with JSON payloads.
* express.urlencoded parses incoming requests with URL-encoded payloads.

### Third-party middleware
Use third-party middleware to add functionality to Express apps.

Install the Node.js module for the required functionality, then load it in your app at the application level or at the router level.

The following example illustrates installing and loading the cookie-parsing middleware function `cookie-parser`.
```
$ npm install cookie-parser
```

```
const express = require('express')
const app = express()
const cookieParser = require('cookie-parser')

// load the cookie-parsing middleware
app.use(cookieParser())
```
