# Templates

> Futhermore, you may also return rendered HTML files to the end user. Pipeline does this is by returning a special `TemplateResponse` object from an endpoint.

## The `TemplateResponse` class

A template response follows the same API guidlines as other responses. However, it takes two special arguments in its constructor: a `path` to a HTML file and a `context` dictionary.

The code:
```python
from pipeline import TemplateResponse

@app.get('/')
def index_view(req):
    vars = {'name': 'Armin'}
    return TemplateResponse('index.html', vars)
```

The template (index.html):
```html
<h1>Hello {name}!</h1>
```

The `context` is a dictionary of variables that will be inserted into the template. In the example above, the name "Armin" is inserted into where `{name}` is defined in the template. 

#### Constructor arguments

* `path` (string)
  * Filepath to HTML template file.
* `context` (dict)
  * Variables to be inserted into the template.
  * Defaults to empty dictionary.
* `status` (int)
  * HTTP status code - visit [mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) for more info.
  * Defaults to 200.

#### Properties

Same as [`Response`](Responses#the-response-class) class.

#### Methods

Same as [`Response`](Responses#the-response-class) class.

Up next:
[Errors [&#8618;]](Errors)