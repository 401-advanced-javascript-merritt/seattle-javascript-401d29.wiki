State:
* State: the current or initial value of a component.
* change current state with setState
* pass through functions with Object.assign( {}, {objects...}

Functional vs Class-Components:
* Syntax difference
* Functional is plain JS, so can't use setState();
* Class components can use lifecycle hooks & modify state.
* Functional components are easier to read and test,
  * Less code
  * 'might be a performance boost'

Handling Events:
* pass through functions with {functionName}
* functions need to be bound to 'this' (unless arrow functions;)

Forms:
* Keep some initial state
* Form needs to edit the state of the component (set state).
* give a name attribute to multiple inputs to differentiate them.