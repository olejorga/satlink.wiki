# Uplink

> All handlers must take a uplink object as an argument. This object provides all the necessary details that the handler might need to preform its logic. For instance, the request may contain an id, so that the handler can return data about a corresponding user.

## Usage

```python
from satlink import Satellite

@app.get('/users/[uid]')
def user(uplink, downlink):
  uid = uplink.query.uid
  ...
  downlink.json(account)

  return downlink
```

## Properties

### `query`

The query is derived from the parameters in the url (?g=...) as well as any custom variables in the endpoint route. For instance, the example above shows have you can create a parameter called "uid", and get its value via the uplink object.

```python
# Visits /users?name=brian
👉 name = downlink.query.name
```

### `body`

The body of the incoming request, defaults to an empty string if no body was sent.

As a convenience, incoming requests of type "application/json" are de-serialized automaticly into a dictionary or a list of dictionaries.

```python
👉 user = downlink.query.body
```

All the way through!
[Back to start [&#8618;]](Home)
