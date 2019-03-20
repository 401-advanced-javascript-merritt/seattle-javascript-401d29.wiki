	Inheritance:
		Objects could be created without classes or class inheritence
		Delegation: object serves as a base for another object. The new object get a reference to the prototype.
			When you try to access a prop, check the obj's own properties first, then back up the prototype chain until it get to root.
			Can preserve memory because you only need one copy of each method to be shared by all instances.
			Not recommended
		Concatenative inheritance:
			process of copying props from one obj to another. Doesn’t retain reference between objects.
			cloning.
		Functional inheritance
			Uses factory function, then adds new props using concatenative inheritance.
			functions made for extending existing objs referered to as functional mixins. 
			allows you to use the function closure to encapsulate private data -> aka can enforce private state.
		Composition over inheritance
			simpler, more expressive, more flexible
	Objects:
		2 forms: 
			declarative/literal,
			`var myObj = {key: value};`
			constructed
				var myObj = new Object();
				myObj.key = value;
		One of the 6 primary data types
		Copy is not as simplpe as '.copy()'
		Can specify immutabile/not
	Functional Programming:
		'The programmer is always looking for ways to keep the complexity of his programs as low as possible. An important way to do this is to try and make code more abstract."
		Functor, Apply, Monad.
