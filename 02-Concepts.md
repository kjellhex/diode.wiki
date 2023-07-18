Only two concepts are necessary.

**Routing**

When you have more than one service, you want to designate which paths or endpoints will be served by which service. Routing is defined by a list of arrays. Most of these arrays have two items: a regular expression which matches the desired paths, and the name of the fully-qualified name of the class of the service. When the incoming request has a URL path that matches the pattern, then an instance of that class is created and the request is passed as an argument to that instance's serve() method.
The first match in the list wins, so you may want to put the most specific patterns first and more generic patterns later in the list.

Any third or more arguments after the class name are passed to the constructor of the class so they can serve as configuration settings for that service. That means you can create a parametric or generic service, and use several different instances of it. For example, a translation service that is used several times, each time configured to translate a different language. 

**Structure of a service**

A service has a serve() method that is given a request as an argument, and must return a response.
A response can be created from an HTTP status code and the response body and an optional hash of headers.
```
class SomeService
  def serve(request)
    # do something
    return Diode::Response.new(200, "Hello", {})
  end
end
```
