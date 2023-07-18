# Diode
Diode is a fast, simple, pure-ruby application server.

**Why Diode?**

While there are several wonderful and complex ruby application servers, sometimes you don't want the complexity.
Rack is simple and it has plugins, but sometimes you want more control and performance.
You might want Diode - especially if you want to start very simply, then not be constrained as you add more features.

**What is Diode?**

Diode is only 4 classes: a fast `Server` built on the awesome async/io, an HTTP `Request` class, an HTTP `Response` class, and a `Static` class to support serving static content. It gives you what you need and gets out of the way.
Your services are yours. The only constraint is the need for a `serve()` method.
It is designed to make it easy to build and deploy an HTTP service quickly - perhaps for a demo or a test.

**Getting started**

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
Diode::Server.new(3999, routing).start
# visit http://localhost:3999/
```