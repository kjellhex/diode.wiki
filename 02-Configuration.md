Diode supports two types of configuration: application-wide properties and settings that are specific to an instance of a service. That means you may deploy the same service multiple times on different paths, each with different settings. All services have access to the application-level settings.

## Code

Let's define a service that can be configured to behave differently based on some settings:
``` ruby
# time-service.rb
class TimeService

  def initialize(timezone, city)
    @tz = timezone
    @city = city
  end

  def serve(request)
    p request  # useful to see what is coming in the request during development and early testing
    h = { "name": "Simple Example", "location": @city } # use the servlet-specific property version
    h["time"] = DateTime.now.new_offset(@tz).to_time.rfc2822
    h["stage"] = request[:environment] # use an application-wide property - shortcut to request.env[:environment]
    body = JSON.dump(h)
    Diode::Response.new(200, body)
  end

end
```
Now let's use that service multiple times, each with different configuration settings:
``` ruby
# time-server.rb
require 'diode/server'
port=3999
routing = [
  [%r{^/cet}, "TimeService", "CET", "Stockholm"],
  [%r{^/kst}, "TimeService", "KST", "Seoul"],
  [%r{^/},    "TimeService", "UTC", "London"]  # catch any other path
]
load 'time-service.rb'

# configure some application-wide properties that are available to all services
settings = {
  "environment": "development",
  "dbconnect": "postgresql://localhost:5432/work"
}
diode = Diode::Server.new(port, routing, settings)

puts("[+] listening on port #{port}")
diode.start()
puts("\r[.] stopped")
```
Start the server:
``` bash
$ ruby time-server.rb
[+] listening on port 3999
```
And visit http://localhost:3999/cet and http://localhost:3999/kst and http://localhost:3999/ to see the difference.


## How does it work?



