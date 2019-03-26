Express JS Router
	mini express application with only the routing
	could apply multiple express routers to groups of routes
	middleware: a way to do something before a request is processed.
		-check if a user is auth
		-log data
	can use to edit route
	can use validation within middleware for parameters
	app.route() -> shortcut for defining multiple requests on a route.
	if using api, you can validate that a user is allowed to access the info.
	
ex. of a login route:
`
app.route('/login')

    // show the form (GET http://localhost:8080/login)
    .get(function(req, res) {
        res.send('this is the login form');
    })

    // process the form (POST http://localhost:8080/login)
    .post(function(req, res) {
        console.log('processing');
        res.send('processing the login form!');
    }); `


Middleware:
	has access to the req and res, and next middleware function in apps req-res cycle.
	use to restrict routes
		provide that route as first arg of app.use()
	order of middleware:
first function first, then middleware, then end function.