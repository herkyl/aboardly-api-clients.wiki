# aboardly-client-ruby

Official Aboardly API library client for ruby

## Installation

Make sure you have [rubygems](https://rubygems.org) installed

```bash
$ gem install aboardly
```

#### Versions

Works with [ 1.8.6 / 1.8.7 / 1.9.1 / 1.9.2 / 1.9.3 / 2.0.0 / 2.1.0 / 2.1.1 ]

## Usage

```ruby
require "aboardly"

# Then we instantiate a client (as shown below)
```

### Build a client

__Using this api without authentication gives an error__

##### Basic authentication

```ruby
auth = { :username => 'api_key', :password => 'api_secret' }

client = Aboardly::Client.new(auth)
```

### Response information

__All the callbacks provided to an api call will recieve the response as shown below__

```ruby
response = client.klass().method('args', method_options)

response.code
# >>> 200

response.headers
# >>> {'x-server' => 'apache'}
```

### Customers api

Returns customers api instance

```ruby
customers = client.customers()
```

##### Create/Update customer (PUT customers/:customerId)

Updates customer data. If customer does not exist it is created.

The following arguments are required:

 * __customerId__: Customer identifier - an identifier that can 1:1 match to the user in your own systems.

```ruby
response = customers.upsert("customer_id", options)
```

### Events api

Returns events api instance

```ruby
events = client.events()
```

##### Create event (POST customers/:customerId/events/:eventName)

Creates a new event for a customer

The following arguments are required:

 * __customerId__: Customer identifier - an identifier that can 1:1 match to the user in your own systems.
 * __eventName__: Event name (e.g. logged_in, signed_up, added_funds)

```ruby
response = events.create("customer_id", "event_name", options)
```
