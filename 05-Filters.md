Diode supports Filters which can pre-process a request before it arrives at the service, and then post-process the response before it is returned to the client. A common use of filters is for Authentication, whereby the request is rejected if the user is not authenticated, or else the verified userid is securely added to the request for use by the service. 

## Code
### Without authentication
Let's start with a simple server that has no authentication. Place this code into the `auth-server.rb`:
```ruby
class Hello
  def serve(request)
    body = JSON.dump({ "message": "Hello World!" })
    Diode::Response.new(200, body)
  end
end

require 'diode/server'
routing = [
  [%r{^/}, "Hello"]
]
server = Diode::Server.new(3999, routing)
server.start()
```
Start the server and visit http://127.0.0.1:3999/ to see the welcome message.

## Authentication filter
For normal processing, a filter:
- can optionally perform pre-processing on the request
- must invoke the next filter
- can optionally perform post-processing on the response
In the event of an error or rejection of the request, a response can be returned instead of passing on control to the next filter in the chain.

Add this code to `auth-filter.rb`:
```ruby
class AuthFilter

  def serve(request)
    # do pre-processing with the request
    unless request.headers["Authorization"] == "Bearer token-123="  # pretend we verified the token properly
      redirect = Diode::Response.new(402, JSON.dump({"status": "not authenticated"}))
      remoteIP = request.remote.ip_address # the source of the request is available
      puts("[.] intercepting an unauthenticated request from ip=#{remoteIP}")  # pretend we logged the failed access attempt
      return redirect
    end

    # invoke the next filter
    response = (request.filters.shift).serve(request)
    # Warning!! if the parentheses around the shift are omitted, the next filter will NOT be removed from the list beforehand

    # do post-processing with the response
    response.headers["Cache-Control"] = "no-store"
    return response
  end

end
```

Now let's modify the last part of the server to add the filter:
```ruby
server = Diode::Server.new(3999, routing)
load 'auth-filter.rb'
authFilter = AuthFilter.new()
server.filters.unshift(authFilter)
server.start()
```

