Express:
* router.param(name, callback)
* takes parameters req, res, next, value of name, name of param.
* can use to automatically provides routes given param
* callback functions are local on the router where they were defined.
* Only called one in the request-response cycle.

Mongoose:
* pre and post hooks
* 4 types: document, model, aggregate, query.
* in query, this refers to query.
* Pre middleware functions are one after another, when they call next.
* useful for validation, removing dependent docs, async.
* Post middleware is after hooked method
