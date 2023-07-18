## Code

Let's build a simple Hello World server.
Put the following into a file named `hello-server.rb`:
```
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

Run the server:
```
$ ruby hello-server.rb
```
and visit the page at http://localhost:3999/ to see the JSON message.
Note that it has `Content-Type: application/json` by default.

## How does it work?


