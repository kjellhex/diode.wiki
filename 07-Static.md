## Motivation
Diode makes it easy to build data-driven REST services, but often those services are consumed by a web application. Demonstrating the services then might involve a web page fetching the data, populating a form, and posting the changes back to the server. While Diode is designed to operate behind a web server that can serve static content, leaving the diode-powered server to handle rest services only, there may be times (such as a quick demo) when it would be convenient for the server to serve up some limited static content as well.

For example, if you want to provide some demonstration code to someone who does not have the ability or time to install and configure a web server and deploy the static content needed to connect with the diode services, just have the diode serve also provide the HTML, CSS, and JavaScript directly.

## Code

### Server
Copy the files in the [examples/07-static](https://github.com/kjellhex/diode/tree/master/examples/07-static) folder into a working directory and run the server from there:
```ruby
require 'diode/server'
routing = [
  [%r{^/curr$}, "CurrencyService"],
  [%r{^/img/},  "Diode::Static", "images"],
  [%r{^/},      "Diode::Static"]
]
load './currency-service.rb'
Diode::Server.new(3999, routing).start()
```
and start the server:
```bash
$ ruby static-server.rb
```
then visit http://127.0.0.1:3999/ to see the demonstration page. Edit the data and save your changes.



## How does it work?

### Routing for static content


### Diode::Static

```ruby
# lib/diode/static.rb
require 'pathname'
class Static

  def initialize(docRoot=".")
    @root = Pathname.new(Pathname.new(docRoot).cleanpath()).realpath()
    raise("Cannot serve static files from path #{@root}") unless @root.directory? and @root.readable?
  end

  def serve(request)
    return Diode::Response.new(405, "Method not allowed", {"Content-type" => "text/plain"}) unless request.method == "GET"
    path = Pathname.new(request.path).cleanpath.sub(request.pattern, "")  # remove the leading portion matching the mount pattern
    filepath = Pathname.new(File.expand_path(path, @root))
    return Diode::Response.new(404, "<html><body>File not found</body></html>", {"Content-type" => "text/html"}) unless filepath.exist?
    mimetype = @@mimetypes[filepath.extname[1..-1]] || "application/octet-stream"
    return Diode::Response.new(200, IO.read(filepath.to_s).b, {"Content-Type"=>mimetype, "Cache-Control" => "no-cache"})
  end

  @@mimetypes = {
    # over 30 common mimetypes
    # "jpg"   => "image/jpeg",
    ...
  }

  def self.mimetypes
    @@mimetypes
  end

end
