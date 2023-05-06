# Uplink

> All handlers must take a uplink object as an argument. This object provides all the necessary details that the handler might need to preform its logic. For instance, the request may contain an id, so that the handler can return data about a corresponding user.

## Usage

```python
from satlink import Satellite, Uplink, Downlink

@app.datalink('/astronauts')
def astronauts(uplink: Uplink, downlink: Downlink):
  name = uplink.query['name'][0]
  # ... gets astronaut from database by name
  return downlink.json(astronaut)

# Visiting: http://localhost:3000/astronauts?name=Neil
# Returns: {'name': 'Neil', 'age': 38}
```

## Properties

### `query: Dict[str, List[str]]`

The query is derived from the parameters in the url (?g=...).

```python
# Visiting: http://localhost:3000/astronauts?name=Neil
# Makes: uplink.query['name'][0] equal to 'Neil'
```

### `method: Literal[GET, POST, PUT, PATCH or DELETE]`

An endpoint can have different uses based on the request method. Satlink implements a the most common methods: `GET`, `POST`, `PUT`, `PATCH`, and `DELETE`.

```python
method = uplink.method # Equals GET, POST, PUT, PATCH or DELETE
```

### `body: str | Dict | List`

The body of the incoming request, defaults to an empty string if no body was sent.

As a convenience, incoming requests of type "application/json" are de-serialized automaticly into a dict or a list.

```python
astronaut = uplink.body
```

All the way through!
[Back to start](Home)
