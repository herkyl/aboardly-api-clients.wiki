# aboardly-client-node

Official Aboardly API library client for node.js

## Installation

Make sure you have [npm](https://npmjs.org) installed.

```bash
$ npm install aboardly
```

#### Versions

Works with [ 0.8 / 0.9 / 0.10 / 0.11 ]

## Usage

```js
var aboardly = require('aboardly');

// Then we instantiate a client (as shown below)
```

### Build a client

__Using this api without authentication gives an error__

##### Basic authentication

```js
var client = aboardly.client({
    username: 'api_key',
    password: 'api_secret'
});
```

### Response information

__All the callbacks provided to an api call will recieve the response as shown below__

```js
// You can also omit the 'methodOptions' param below
client.klass().method('args', methodOptions, function (err, response) {
    if (err) console.log(err);

    response.code;
    // >>> 200

    response.headers;
    // >>> {'x-server': 'apache'}
}
```

### Method Options

The following options are available while calling a method of an api:

 * __api_version__: Version of the api (to be used in url)
 * __headers__: Headers for the request
 * __query__: Query parameters for the url
 * __body__: Body of the request
 * __request_type__: Format of the request body
 * __response_type__: Format of the response (to be used in url suffix)

### Customers api

Returns customers api instance

```js
var customers = client.customers();
```

##### Create/Update customer (PUT customers/:customerId)

Updates customer data. If customer does not exist it is created.

The following arguments are required:

 * __customerId__: Customer identifier - an identifier that can 1:1 match to the user in your own systems.

```js
customers.upsert("customer_id", options, callback);
```

### Events api

Returns events api instance

```js
var events = client.events();
```

##### Create event (POST customers/:customerId/events/:eventName)

Creates a new event for a customer

The following arguments are required:

 * __customerId__: Customer identifier - an identifier that can 1:1 match to the user in your own systems.
 * __eventName__: Event name (e.g. logged_in, signed_up, added_funds)

```js
events.create("customer_id", "event_name", options, callback);
```
