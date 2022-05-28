# Errors

> ...

## The `Error` class

...

```python
from pipeline import Error

@app.get('/user/')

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