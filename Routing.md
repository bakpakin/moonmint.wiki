The moonmint router is a middleware module that dispatches request based on the incoming url paths and methods. This is the bread and butter of many an HTTP server. A router is just another piece of middleware in the server, 
and so is callable with two parameters, a request and a continuation function, and returns the response. This
allows routers to be nested. 

## Example


```lua
local moonmint = require 'moonmint'
local moonmintRouter = moonmint.router -- or require 'moonmint.router'

local router = moonmintRouter()

router:use(function(req, go)
    print 'this always runs!'
    return go() -- continue with a tail call
end)

-- Create a sub app. The sub app will see all paths
-- without the /subapp prefix.
router:use('/subapp', require('my.sub.app')())

router:get('/', function(req, go)
    return moonmint.response 'Hello!' -- Since this does not call go, subsequent middleware is not called.
end)

-- This will run 
router:use(function(req, go)
    return moonmint.response 'Your request could not be handled.'
end)

-- Set up and start app
moonmint():use(router):start()

```

## Middleware

Middleware can be added to the router with a variety of methods in the Router class. The simplest is the
`:use([path], ...)` method, which can take an arbitrary number of middlewares and optionally only dispatch to a certain
path. This is useful for adding universal middleware like logging, or delegating entire sub apps to different routers.
The other methods in the Router class are named after the HTTP methods, and will only dispatch on those methods. They also all have the same signature as `:use`, except the first argument MUST be a path or pattern to match the path.


Middlewares will execute in the order that they are added. Users of express will be familiar with this behavior.

## Paths and Patterns

TODO
