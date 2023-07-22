Diode supports Filters which can pre-process a request before it arrives at the service, and then post-process the response before it is returned to the client. A common use of filters is for Authentication, whereby the request is rejected if the user is not authenticated, or else the verified userid is securely added to the request for use by the service. 

## Code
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

## Authentication Filter

