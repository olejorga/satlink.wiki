# Redirects

> Pipeline can also handle redirecting a user from one endpoint to another. This is done by a method included on all responses.

## The redirect method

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

Up next:
[Cookies [&#8618;]](Cookies)