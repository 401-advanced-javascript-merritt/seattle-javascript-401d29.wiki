Socket + React:
* Useful for making front end app respond to events from the server
* Need to set up a websocket server to start
* Server just listens to and responds to events
* on the client, need to subscribe to the event then export it
* need to emit the event so the server can hear when it happens.
* in react, need to import ./api
* under constructor in react component, call the function that emits the event.
