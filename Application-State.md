Redux: 
 * Can be complex, has lots of other tools needed to understand
 * 'Redux is a predictable state container for JavaScript apps'
 * has principles: 
   * 1. One application state object managed by one store.
   * 2. State is read only. The only way to change the state is to emit an action, an object describing what happened.
   * 3. to specifiy how the state tree is transformed by actions, you write pure reducers.
 * Replace this.state with redux: 
`import { createStore } from "redux";  
 const store = createStore(reducer);`
