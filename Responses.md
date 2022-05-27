# Responses

> All controllers must return a reponse. Pipeline incorporates a series of essential responses for returning different datatypes. In Pipeline all responses are derived from a single response class. This class can be inherited from, in order to create new types of responses.

## Included response classes

### Base

```python
@app.get('/users')
def read_users(req):
    return Response('Here are the users!')
```

#### Properties
* sssss

### JSON

```python
@app.get('/hello')
def greeting(req):
    return JSONResponse({'message': 'Hello!'})
```

### HTML

```python
@app.get('/hello')
def greeting(req):
    return HTMLResponse('<h1>Hello!</h1>')
```

### Template
This is a special response. For more information, see the topic on [templating](Templates).

## Creating your own responses

Up next:
[Requests [&#8618;]](Requests)