
# Problem Statement

@domdom82, @csantanapr and @tuler have observed that our current javascript programming model's 'whisk' object probably makes local debugging of javascript actions more difficult than it need be.

To review, the 'whisk' object currently serves two purposes:

   1. It holds environment bindings such as "auth key" and "action name"
   2. It encapsulates some functions such as whisk.done(), whisk.async(), and whisk.invoke()

For local testing, I think it's probably accurate that it's easier to pass an object to a function than arrange for a global 'whisk' object to be in scope.

Let's discuss possible changes to the programming model here.

Note that whisk.done(), async(), etc. are due to be deprecated with Node 6 shortly.

# Goals

- Allow actions to act synchronous or asynchronously. That is, the action code should not be forced into an asynchronous paradigm if its implementation is entirely synchronous.
- Fit the "style" of the runtime's programming language. Do not introduce concepts or idioms that are foreign to the language being used.
- Local testing/debugging without a running OW backend
- Consistency across different runtimes (nice to have)

# Possible designs

### A.  Add a second parameter to actions, called ```context``` which holds system-like environment bindings.

Pros:
* Similar to the competitors listed below.
* Keeps the action looking like a pure function.

Cons:
* Breaks composition for local testing of actions.   Can no longer test a sequence with ```f(g(x))```

### B. Use a npm module to expose a static object similar to our current ```whisk``` object.

e.g.

```
var whisk = require('openwhiskaction')

fuction a(...) {
    var x = whisk.getAuthKey();
}
```

Pros:
* No change to function signature -- allows composition in local testing

Cons:
* Need to import the module.

Minor points: the current npm openwhisk package is intended for clients and provides whisk.invoke, whisk.createAction, etc.    I'm imagining a separate npm package here 'openwhiskaction' which is intended to run only in an action, but not a client.   So methods list whisk.getAuthKey go in openwhiskaction, but not openwhisk.

### C. Allow actions to return JS Promises directly

In this case a single `context` parameter is passed by the system. This parameter contains environment information like auth. And, I suppose, utilities like `.invoke()` and `.trigger()`?

#### sync case

```javascript
module.exports = function(params, context) {
  // just return the data
  return {'data': 'This is my result.'};
};
```

#### async case

```javascript
module.exports = function(params, context) {
  return new Promise(function(resolve, reject) {
    Do.theThing(function(data, err) {
      if(err) {
        reject(err);
      } else {
        resolve(data);
      }
    });
  });
};
```

This requires the NodeJS runtime to explicitly handle the case where either a value or a JS Promise is returned from the action function. Fortunately this is as easy as using `Promise.resolve()` on whatever is returned from the action function, like so:

```javascript
// this works when actionFunction returns either a value or a Promise
var actionPromise = Promise.resolve(actionFunction(params, context));

actionPromise.done(function(result) {
  // indicate success to the invoker
}, function(err) {
  // indicate an error state to the invoker
});
```

#### Testing Actions Locally

```javascript
describe('MyAction Unit Test', function() {
  it('Does the thing', function(done) {
    // object for simulating the real OpenWhisk context that the system passes in
    var WskContext = require('openwhisk-dev');

    // create context instance with environment properies stored in a .json file
    var context = new WskContext('./whiskproperties.json');

    var params = {'nickname': 'Oompa Loompa'};

    var myAction = require('./myWhiskAction.js'); // the file name here is not by convention

    myAction(params, context).done(function(data) {
        // assert data is as expected
        done();
      },
      function(err) {
        // assert err is as expected
        done();
    });
  });
});
```

Pros: 
- Uses standard/modern JS that developers will expect

Cons:
- Test code will be different for async vs sync actions
  - Maybe this is ok
  - The alternative is to force sync actions to `return Promise.resolve(data)` which is possibly even more awkward
- Not easily replicated in other languages/runtimes

### D. A single context parameter with both `.done()` and `.error()` functions, as well as OW environment information

Action calls are always async in that the developer must call either `context.done()` or `context.error()`

#### sync-ish case

```javascript
module.exports = function(params, context) {
  context.done({'data': 'This is my result.'});
};
```

#### async case

```javascript
module.exports = function(params, context) {
  Do.theThing(function(data, err) {
    if(err) {
      context.error(err);
    } else {
      context.done(data);
    }
  });
};
```

In both cases, the NodeJS runtime waits for either `.done()` or `.error()` to be called by the action, regardless of whether the action does anything asynchronous.

#### Testing Actions Locally

```javascript
describe('MyAction Unit Test', function() {
  it('Does the thing', function(done) {
    // object for simulating the real OpenWhisk context that the system passes in
    var WskContext = require('openwhisk-dev');

    // create context instance with environment properies stored in a .json file
    var context = new WskContext('./whiskproperties.json');

    var params = {'nickname': 'Ooma Loompa'};

    var myAction = require('./myWhiskAction.js'); // the file name here is not by convention

    myAction(params, context);

    // in the openwhisk-dev package, the context object is an EventEmitter
    context.on('done', function(data) {
      // assert data is as expected
      done();
    });

    context.on('error', function(err) {
      // assert err is as expected
      done();
    });
  });
});
```

Pros:
- Familiar and natural using callbacks and EventEmitter
- Can be replicated in other languages/runtimes for consistency

Cons:
- Callbacks are "old school" and to be avoided
- May give the impression that the context object provided by the real OW runtime will also be an EventEmitter that can be utilized in action code.

# Related work

### AWS Lambda
AWS tweaked the programming model in the node 4.3 runtime, as opposed to the 0.10 runtime.
Currently the function prototype is:

`function (event, context, callback)`
http://docs.aws.amazon.com/lambda/latest/dg/nodejs-prog-model-handler.html

The [Context](http://docs.aws.amazon.com/lambda/latest/dg/nodejs-prog-model-context.html) object holds metadata of the function and about the execution environment, including auth.

### Google Cloud Function

Google requires the user to package it's function as a npm module. The function prototype is:
`function (context, data)`
https://cloud.google.com/functions/writing

The `context` provides methods for function termination, `context.done`, much like openwhisk.
`Data` is the event.

### Microsoft Azure Function

Azure's function prototype is event shorter:
`function(context)`
https://azure.microsoft.com/en-us/documentation/articles/functions-reference-node/

You end execution with `context.done`. You get event data also from the `context` object.


