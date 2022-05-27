# Requests

> All controllers must take a request object as an argument. This object provides all the necessary details that the controller might need to preforms its logic. For instance, the request may contain an id, so that the controller can return a corresponding user.

## The request class

The request class is a core component in the framework, and is therefor not supposed to be instantiated by the user. However, a user may access the public properties that the class exposes through controller functions.

### Properties
* `body` (string)
  * The body of the incoming request.
* `method` (string)
  * The HTTP method used.
* `params` (dict)
  * Dictonary based on url parameters.
* `path` (string)
  * Requested route, relative to domain (endpoint).
* `query` (dict)
  * Dictonary based on query parameters.
* `cookies` (dict)
  * Client side cookies.

## Params

dddd

```python
@app.get('/users/(id)')
def read_users(req):
    id = req.params['id']
    ...
```

Pipeline also supports using multiple parameters.

```python
@app.get('/users/(id)/age/(age)')
def read_users(req):
    id = req.params['id']
    age = req.params['age']
    ...
```

## Query

```python
@app.get('/users')
def read_users(req):
    id = req.query['id']
    ...
```