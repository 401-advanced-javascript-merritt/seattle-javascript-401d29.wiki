Forms:
* Container is a component that has state and functions,
* components are 'dumb'. inoput, select, checkbox.
* Use a callback function to handle the state data.
* CB is triggered on events, use to set the state.
* uncontrolled components: unput form data is stored inside DOM. 
  * some elements maintain their own state. 
* updates when input values change

Redux forms:
* input component calls a function that creates an action.
* the action calls a dispatcher that triggers a reducer function
* reducer function sets the state, which flows into the components.