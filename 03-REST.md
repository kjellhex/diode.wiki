## Code
Let's build a simple REST server that supports GET enquiries and POST updates, and also see how easily request parameters can be accessed.

### Server
We can start with a minimal server:
``` ruby 
# status-server.rb
require 'diode/server'
routing = [
  [%r{^/status$}, "Status"]      # GET and POST
]
settings = {
  "category": "development"
}
load 'status.rb'
diode = Diode::Server.new(3999, routing, settings).start()
```
This will respond to a GET or POST request with a path matching exactly `/status` and that is all. Anything else will return a standard HTML 404 response. 

### Service
The `Status` service maintains the value of the class variable `@@operationalStatus` and either returns the current value in response to a GET request, or updates the status in response to a valid POST request:
``` ruby
class Status
  @@operationalStatus = :online
  @@validStates = [:online, :quiet, :offline]

  def serve(request)
    request.method == "GET" ? get(request) : post(request)
  end

  def get(request)
    h = { "operationalStatus": @@operationalStatus.to_s() }
    h["category"] = request["category"] if request.params["extra"].to_s == "true"
    Diode::Response.new(200, JSON.dump(h), {"Cache-Control" => "no-cache"})
  end

  def post(request)
    return badRequest() unless request.headers["Content-Type"].downcase() == "application/json"
    payload = JSON.parse(request.body)
    newState = payload["state"].to_sym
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
### Running
Start the server:
``` bash
$ ruby status-server.rb
```
and visit http://127.0.0.1:3999/status to see the initial status:
``` json
{ 
  "operationalStatus": "online" 
}
```
and to see more details, add a parameter: http://127.0.0.1:3999/status?extra=true
``` json
{ 
  "operationalStatus": "online" ,
  "category": "development"
}
```

To update the status, POST a request to http://127.0.0.1:3999/status with a body:
``` json
{ "state": "offline" }
```

## How does it work?

### Application state
Common options for maintaining some state in an application include using global variables (which can be accessed in any service), class variables (available only in instances of that service), or an external location such as database or file system.
In this case, we store the status in a class variable for demonstration purposes:
``` ruby
class Status
  @@operationalStatus = "online"
  @@validStates = ["online", "quiet", "offline"]
```

### HTTP Methods
Every service must implement the `serve` method. Since we want to support both GET and POST, let's handle them in separate methods:
``` ruby
  def serve(request)
    request.method == "GET" ? get(request) : post(request)
  end
```
Why does Diode only support GET and POST? Why not PATCH and HEAD and PUT? For two reasons:
1. Most web servers do not allow methods like PATCH and PUT, and Diode is designed to be placed behind a web server like nginx. Although nginx can be configured to allow more methods, it often isn't and you may not be allowed to change the nginx configuration for organisational, legal, or security reasons. On the other hand, GET and POST are (almost) always allowed.
2. The security philosophy of Diode is to keep it secure by keeping it small and simple. Diode has not yet encountered any decent argument why anything more than GET and POST is needed. GET makes sense for an enquiry that does not change the underlying data. POST makes sense to any request that does change the underlying data, whether that change is creating, updating, or deleting a record, or updating just one field in a record.
If however you really need those HTTP methods (for example, you want to build a mock server to test an existing REST client that uses those methods) then feel free to fork Diode and change the Diode::Request to allow more methods.



