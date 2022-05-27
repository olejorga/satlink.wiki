# Responses

> All controllers must return a reponse. Pipeline incorporates a series of essential responses for returning different datatypes. In Pipeline all responses are derived from a base response class. This class can be inherited from, in order to create new types of responses.

## Included response classes

### Base class

```python
@app.get('/')
def index_view(req):
    return Response(
        body = 'Hello World!'
        status = 200
        content_type = 'text/plain'
        charset = 'utf-8'
    )
```

#### Constructor arguments

Same as properties.

#### Properties

* `body` (string) - Response body content.
* `status` (int) - HTTP status code - visit [mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) for more info.
* `content_type` (string) - Response body content type - visit [mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) for more info.
* `charset` (string) - Response body content character encoding - visit [mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) for more info,

#### Methods

The base class includes methods for creating redirects, setting cookies and removing cookies. These are covered in separate topics. See the pages on [redirects](Redirects) and [cookies](Cookies) for more information on how to use these methods.

### JSON

```python
@app.get('/')
def index_view(req):
    return JSONResponse(
        data = {'message': 'Hello World!'}
        status = 200
    )
```

#### Constructor arguments

* `data` (dict or list) - The data to be serialized as JSON.
* `status` (int) - HTTP status code - visit [mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) for more info.

#### Properties

Same as base class.

#### Methods

Same as base class.

### HTML

```python
@app.get('/')
def index_view(req):
    return HTMLResponse(
        html = '<h1>Hello World!</h1>'
        status = 200
    )
```

#### Constructor arguments

* `html` (string) - The data to be serialized as HTML.
* `status` (int) - HTTP status code - visit [mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) for more info.

#### Properties

Same as base class.

#### Methods

Same as base class.

### Template
This is a special response. For more information, see the topic on [templating](Templates).

## Creating your own responses

Up next:
[Requests [&#8618;]](Requests)