Javascript:

	Call stack -> one thing at a time.

	single threaded
	Call stack basically records where we are.
	as you reach the function, add it to the stack. 
	When you hit return, pop it off the stack.
	Continue until the stack is empty.
	Blocking: 'code that is slow'
		network requests
	blocking is a problem because of browsers
	when you make a request, you can't interact with the site until the request is done.
	Async solves this
	JS is event driven language
	Call stack:
	    Last in first out
	    Async
	    Blocker stops website from continuing
	    Async goes from the stack into the callback queue
	    the event loop
	    Promise.all
	
	Callback: 
	    a function passed to another function as an argument.
	    do not return
	promise: 
	    do work then resolve or reject
	    return data back.
	
FS:
	Use to interact with files. Read/write
	Files can be read 
	stored as buffer (bits?)
	need to manipulate buffer
	Can make into a promise 
use argv to interact with command line