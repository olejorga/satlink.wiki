# Redirects

> Pipeline can also handle redirecting a user from one endpoint to another. This is done by a method included with all responses.

## The `redirect` method

```python
from pipeline import Response

@app.post('/pay')
def create_payment(req):
    ...
    res = Response()
    res.redirect('/reciept')
    return res
```

### Arguments

* `url` (string)
  * The route of the endpoint.

## Changing the status code

Since response objects can be customized after instantiation, you may change any part of the response after the fact. This could prove useful if need to change the status code (default is 301) to a different redirect code, of which there are many - visit [mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) for more information on these status codes.

```python
from pipeline import Response

@app.post('/pay')
def create_payment(req):
    ...
    res = Response()
    res.redirect('/reciept')
    res.status = 307 # <-- Change to "Temporary Redirect" code.
    return res
```

Up next:
[Cookies [&#8618;]](Cookies)