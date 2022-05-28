# Cookies

> Pipeline also gives the user the ability to set or remove client-side cookies. This is done by methods included with all responses.

## The `set_cookie` method

```python
from pipeline import Response

@app.get('/product')
def product_view(req):
    ...
    res = Response()
    res.set_cookie('product', 'visited')
    return res
```

### Arguments
* `token` (string)
  * The name of the cookie.
* `value` (string)
  * The content of the cookie.
* `expires` (datetime)
  * The expiry date for the cookie.
  * Defaults to 42 days from present time - _because the answer to everthing is 42_.

## The `remove_cookie` method

```python
from pipeline import Response

@app.delete('/cookies')
def delete_cookies(req):
    ...
    res = Response()
    res.remove_cookie('product')
    return res
```

### Arguments
* `token` (string)
  * The name of the cookie.

Up next:
[Templates [&#8618;]](Templates)