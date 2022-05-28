# Parsers

> Parsers were made so that you would have the ability to deserialize the body of incoming requests. Currently only JSON-parsing is included in the box, but Pipeline makes it easy to extend the parser API with new options.

## Included parser classes

### JSON

```python
@app.post('/users')
def create_user(req):
    user = JSONParser(req.body)
    ...
```

#### Constructor arguments

* `data` (string)
  * Stringified JSON to be deserialized.

#### Properties

None.

#### Methods

None.

## Creating your own parsers

...

Up next:
[Redirects [&#8618;]](Redirects)