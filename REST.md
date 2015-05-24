# Aboardly REST API docs

### Customers api
##### Create/Update customer (PUT customers/:customerId)

Updates customer data. If customer does not exist it is created.

The following arguments are required:

 * __customer_id__: Customer identifier - an identifier that can 1:1 match to the user in your own systems.
 * __api_key__: API key from Aboardly's panel
 * __api_secret__: API secret from Aboardly's panel
 * __data.email__: Customer email - required
 * __data.email__: Data about customer like first_name, last_name, email (required)

```bash
$ curl http://beta.aboardly.com/api/v1/customers/:customer_id -X PUT -u api_key:api_secret -d email=bar@bar.com -d name=John
```

### Events api
##### Create event (POST customers/:customerId/events/:eventName)

Creates a new event for a customer

The following arguments are required:

 * __customer_id__: Customer identifier - an identifier that can 1:1 match to the user in your own systems.
 * __event_name__: Event name (e.g. logged_in, signed_up, added_funds)
 * __api_key__: API key from Aboardly's panel
 * __api_secret__: API secret from Aboardly's panel


```bash
$ curl http://www.aboardly.com/api/v1/customers/:customer_id/events/:event_name -X POST -u api_key:api_secret
```
