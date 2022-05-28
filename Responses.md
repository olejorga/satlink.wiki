# Responses

> All controllers must return a reponse. Pipeline incorporates a series of essential responses for returning different datatypes. In Pipeline all responses are derived from a base response class. This class can be inherited from, in order to create new types of responses.

## Included response classes

### The `Response` class

```python
from pipeline import Response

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

* `body` (string)
  * Response body content.
  * Defaults to empty string.
* `status` (int)
  * HTTP status code - visit [mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) for more info.
  * Defaults to 200.
* `content_type` (string)
  * Response body content type - visit [mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) for more info.
  * Defaults to text/plain.
* `charset` (string)
  * Response body content character encoding - visit [mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) for more info.
  * Defaults to utf-8.

#### Methods

The base class includes methods for creating redirects, setting cookies and removing cookies. These are covered in separate topics. See the pages on [redirects](Redirects) and [cookies](Cookies) for more information on how to use these methods.

### The `JSONResponse` class

```python
from pipeline import JSONResponse

@app.get('/')
def index_view(req):
    return JSONResponse(
        data = {'message': 'Hello World!'}
        status = 200
    )
```

#### Constructor arguments

* `data` (dict or list)
  * The data to be serialized as JSON.
  * Defaults to empty dictionary.
* `status` (int)
  * HTTP status code - visit [mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) for more info.
  * Defaults to 200.

#### Properties

Same as `Response` class.

#### Methods

Same as `Response` class.

### The `HTMLResponse` class

```python
from pipeline import JHTMLResponse

@app.get('/')
def index_view(req):
    return HTMLResponse(
        html = '<h1>Hello World!</h1>'
        status = 200
    )
```

#### Constructor arguments

* `html` (string)
  * The data to be serialized as HTML.
  * Defaults to empty string.
* `status` (int)
  * HTTP status code - visit [mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) for more info.
  * Defaults to 200.

#### Properties

Same as `Response` class.

#### Methods

Same as `Response` class.

### The `TemplateResponse` class

This is a special response. For more information, see the topic on [templating](Templates).

## Creating your own responses

In order to create your own responses, your class must inheriate from the `Response` base class.

```python
from pipeline import Response

class XMLResponse(Response):

    def __init__(self, data: str = '', status: int = 200) -> None:
        ...
        super().__init__(data, status, 'application/xml')
```

Up next:
[Requests [&#8618;]](Requests)