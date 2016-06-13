
# Problem Statement

@domdom82, @csantanapr and @tuler have observed that our current javascript programming model's 'whisk' object probably makes local debugging of javascript actions more difficult than it need be.

To review, the 'whisk' object currently serves two purposes:

   1. It holds environment bindings such as "auth key" and "action name"
   2. It encapsulates some functions such as whisk.done(), whisk.async(), and whisk.invoke()

For local testing, I think it's probably accurate that it's easier to pass an object to a function than arrange for a global 'whisk' object to be in scope.

Let's discuss possible changes to the programming model here.

Note that whisk.done(), async(), etc. are due to be deprecated with Node 6 shortly.

# Possible designs

### A.  Add a second parameter to actions, called ```context``` which holds system-like environment bindings.

Pros:
* Similar to the competitors listed below.
* Keeps the action looking like a pure function.

Cons:
* Breaks composition for local testing of actions.   Can no longer test a sequence with ```f(g(x))```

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



