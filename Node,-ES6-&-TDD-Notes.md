## Outline of the readings:

	• Node.js:
		○ async programming is helpful- allows you to send & receive data from and to multiple devices at once.
		○ original purpose of node was to make async easier.
		○ adding props to exports adds them to interface of module.
		○ NPM - online repository of JS modules
		○ main use is downloading packages.
		○ package json tells what dependencies to install.
		○ fs stands for file system. use to read files, etc.
		○ HTTP module- functionality for running http servers.
		○ starts request response cycle.
		○ request signifies client
		○ response -> server
		○ Writeable steams- can be passed a string or buffer obj to write something to the stream.
			§ can be given a callback
		○ Can use http methods to read write or delete files using file server.
		○ all input & output is done asynchronously.

	• ES6:
		○ Some key features:
			§ arrow functions:
				□ let x = () => 'hi';
			§ let/var/const
				□ variable scope
			§ destructuring
				□ save time declaring vars
			§ maps
				□ key value pair (hash map)
			§ promises
				□ wait until promise is resolved to move on
			§ rest parameters
				□ 'remove need of dealing with arguments obj'

	• TDD: Test driven development
		○ aka writing tests before application code
		○ 'red, green, refactor'
		○ useful for refactoring- know if everything still works.
		○ start simple- useful to start moving codebase forward.
			§ ie just check if exists.
		○ "What is the simplest possible code I could write to make this test pass?"
		○ Keep in mind different data types, inputs, etc.
keep thinking forward to refactoring code.