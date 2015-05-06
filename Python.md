# aboardly-client-python

Official Aboardly API library client for python

## Installation

Make sure you have [pip](https://pypi.python.org/pypi/pip) installed

```bash
$ pip install aboardly
```

#### Versions

Works with [ 2.6 / 2.7 / 3.2 / 3.3 ]

## Usage

```python
import aboardly

# Then we instantiate a client (as shown below)
```

### Build a client

__Using this api without authentication gives an error__

##### Basic authentication

```python
auth = { 'username': 'api_key', 'password': 'api_secret' }

client = aboardly.Client(auth)
```

### Response information

__All the callbacks provided to an api call will recieve the response as shown below__

```python
response = client.klass().method('args', method_options)

response.code
# >>> 200

response.headers
# >>> {'x-server': 'apache'}
```

### Customers api

Returns customers api instance

```python
customers = client.customers()
```

##### Create/Update customer (PUT customers/:customerId)

Updates customer data. If customer does not exist it is created.

The following arguments are required:

 * __customerId__: Customer identifier - an identifier that can 1:1 match to the user in your own systems.

```python
response = customers.upsert("customer_id", options)
```

### Events api

Returns events api instance

```python
events = client.events()
```

##### Create event (POST customers/:customerId/events/:eventName)

Creates a new event for a customer

The following arguments are required:

 * __customerId__: Customer identifier - an identifier that can 1:1 match to the user in your own systems.
 * __eventName__: Event name (e.g. logged_in, signed_up, added_funds)

```python
response = events.create("customer_id", "event_name", options)
```
