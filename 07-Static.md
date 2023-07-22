## Code

### Server
Place the server code in `static-server.rb`:
```ruby
require 'diode/server'
require 'diode/static'
routing = [
	[%r{^/stat7/},  "Diode::Static"],
	[%r{^/eg/},     "Diode::Static", ".."]
]
load './hello-service.rb'
Diode::Server.new(3999, routing).start()
```
and start the server:
```bash
$ ruby static-server.rb
```
then visit http://127.0.0.1:3999/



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
