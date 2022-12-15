# Requests

> All controllers must take a request object as an argument. This object provides all the necessary details that the controller might need to preforms its logic. For instance, the request may contain an id, so that the controller can return data on a corresponding user.

## The request class

The request class is a core component in the framework, and is therefor not supposed to be instantiated by the user. However, a user may access the public properties that the class exposes through controller functions.

### Properties
* `body` (string)
  * The body of the incoming request.
  * Defaults to empty string if no body was sent.
* `method` (string)
  * The HTTP method used.
* `params` (dict)
  * Dictonary based on url parameters.
  * Defaults to empty dictionary if no params were defined.
* `path` (string)
  * Requested route, relative to domain (endpoint).
* `query` (dict)
  * Dictonary based on query parameters.
  * Defaults to empty dictionary if no query was specified.
* `cookies` (dict)
  * Client-side cookies - read the topic on [cookies](Cookies) for more info.
  * Defaults to empty dictionary if no client-side cookies are set.

## Params

Parameters are derived from the url and can be defined when specifying endpoints. For instance, the example below shows have you can create a parameter called id, and get its value via the request object.

```python
@app.get('/users/(id)')
def read_users(req):
    id = req.params['id']
    ...
```

A request to `/users/1` will imply that `id = 1`.

Pipeline also supports using multiple parameters:

```python
@app.get('/users/(id)/age/(age)')
def read_users(req):
    id = req.params['id']
    age = req.params['age']
    ...
```

## Query

The query is derived from the query parameters in the url. If the end user specified any query parameters, then they will show up in this dictionary.

```python
@app.get('/users')
def read_users(req):
    id = req.query['id']
    ...
```

A request to `/users?id=1` will imply that `id = 1`.

Up next:
[Parsers [&#8618;]](Parsers)