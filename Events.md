Events and Node.js
* When an event object emits event, all functions attached are called synchronously.
* All values returned by the called listeners are ignored & discarded.
* All listeners attached to a particular event obj are called by the Event Listener obj in the order they are registered.
* To change the order use setImmediate()
* Click is an example of an event.
* ex. a chat room: want to know when someone joins
* Will want to remove event listeners for perfomence, avoid memory leaks, etc.
* RemoveListener or removeAllListeners methods.
* Keeping things modular makes it easy to remove listeners.
