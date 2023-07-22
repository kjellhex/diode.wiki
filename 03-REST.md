## Code
Let's build a simple REST server that supports GET enquiries and POST updates.

### Server
We can start with a minimal server:
``` ruby 
# status-server.rb
require 'diode/server'
routing = [
  [%r{^/status$}, "Status"]      # GET and POST
]
load 'status.rb'
diode = Diode::Server.new(3999, routing).start()
```
This will respond to a GET or POST request with a path matching exactly `/status` and that is all. Anything else will return a standard HTML 404 response. 

### Service
The `Status` service maintains the value of the class variable `@@operationalStatus` and either returns the current value in response to a GET request, or updates the status in response to a valid POST request:
``` ruby
class Status
  @@operationalStatus = :online
  @@validStates = ["online", "quiet", "offline"]

  def serve(request)
    request.method == "GET" ? get(request) : post(request)
  end

  def get(request)
    h = { "operationalStatus": @@operationalStatus.to_s() }
    Diode::Response.new(200, JSON.dump(h), {"Cache-Control" => "no-cache"})
  end

  def post(request)
    return badRequest() unless request.headers["Content-Type"].downcase() == "application/json"
    payload = JSON.parse(request.body)
    newState = payload["state"]
    unless @@validStates.include?(newState)
      p :badstate, payload, request # so we can see what the payload contains
      return badRequest()
    end
    @@operationalStatus = newState
    Diode::Response.new(200, JSON.dump({"status": "updated"}))
  end

  def badRequest()
    Diode::Response.new(400, JSON.dump({"status": "bad request"}))
  end

end
```

## How does it work?

