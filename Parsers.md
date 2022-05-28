# Parsers

> Parsers were made so that you would have the ability to deserialize the body of incoming requests. Currently only JSON-parsing is included in the box, but Pipeline makes it easy to extend the parser API with new options.

## Included parser classes

### JSON

```python
from pipeline import JSONParser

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

In order to create your own parsers, your class must inheriate from the abstract `Parser` base class and implement the `_deserialize` method. This method encapsulates the parsing logic, and whatever is returned from this method is the return value of the parser.

```python
from pipeline import Parser

class XMLParser(Parser):
    # OVERRIDE
    @classmethod
    def _deserialize(cls, data: str) -> dict | list:
        ...
        return parsed_data
```

Up next:
[Redirects [&#8618;]](Redirects)