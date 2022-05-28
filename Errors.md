# Errors

> Lastly, Pipeline provides an abstraction for returning standard error messages. As a bonus, this class can also be thrown as an exception.

## The `Error` class

The instantiated object is in nature a python exception. However, it includes a property `response`, which is a response object with dynamic body content. This content is automatically set to an error message, based on what status code is passed to the `Error` class constructor.

```python
from pipeline import Error

@app.get('/account')
def account_view(req):
    if not logged_in:
        return Error(401).response # <-- body will be "401 Unauthorized"
    else:
        return Response('My account')
```

Alternatively, you can raise the Error class as an exception, with a custom error message. This could be useful if you need to log errors.

```python
from pipeline import Error

@app.get('/account')
def account_view(req):
    try:
        raise Error(401, 'Account not permitted!')
    except Error as err:
        print(err)
        return err.response # <-- body will be "401 Unauthorized"
```

### Constructor arguments

* `status` (int)
  * HTTP status code - visit [mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) for more info.
  * Defaults to 200.
* `message` (string)
  * A custom exception message.
  * Defaults to empty string.

### Properties

* `response` (Response)
  * A response with the body set to the status code.
  * ddd

### Methods

None.

All the way through!
[Back to start [&#8618;]](Home)