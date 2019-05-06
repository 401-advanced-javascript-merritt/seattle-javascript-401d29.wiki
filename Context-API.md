Context:
* a way to pass data through the component tree without having to pass props manually.
* context is a way to pass often used values without explicitly saying to.
* Used to share data that can be considered 'global'
* best if data needs to be accessible by many components at different levels.
* ``` const MyContext = React.createContext(defaultValue); ```
* ``` <MyContext.Provider value={/* stuff */}> ```
* You can subscribe to context within a functional component.
