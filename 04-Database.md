A database-driven service is probably the first idea that comes to mind when thinking about a rest service, so let's get to it.

## Code
We need one script to set up a database to work on - let's use SQLite3 to keep things simple. A simple server and a service that can fetch a record or update a record will be enough to demonstrate how Diode can be used to quickly build a data-driven service.

### Database
Let's create a simple library database with a `books` table:
```ruby
# create-db.rb
require 'sqlite3'
db = SQLite3::Database.new "library.db"
db.execute("DROP TABLE IF EXISTS books;")
db.execute("CREATE TABLE IF NOT EXISTS books ( id int primary key, title text, author text );")
db.execute("INSERT INTO books (id, title, author) VALUES (?,?,?)", [3, "War and Peace", "Leo Tolstoy"])
db.execute("INSERT INTO books (id, title, author) VALUES (?,?,?)", [7, "Disintegration", "Andrei Martyanov"])
puts("[+] sample database created")
```
and execute it:
```bash
$ ruby create-db.rb
[+] sample database created
```

### Server
The server stores a reference to the database in the global `$db` variable so that it can be accessed by any service. The `Book` service is mounted on `/book` and the server started:
```ruby
# db-server.rb
require 'diode/server'
require 'sqlite3'
$db = SQLite3::Database.new "library.db"
routing = [
  [%r{^/book$}, "Book"]
]
load 'book.rb'
Diode::Server.new(3999, routing).start()
```

### Service



## How does it work?