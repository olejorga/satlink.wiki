# Downlink

> All handlers must return a reponse. Satlink calls these "downlinks", get it? Satlink incorporates a series of essential responses for returning different datatypes. In Satlink these responses are organized in methods on the `Downlink` class. These methods returns a reference to the instance of the class -- meaning you have the ability to chain methods.

## Usage

```python
from satlink import Satellite, Uplink, Downlink

@app.datalink('/')
def index(uplink: Uplink, downlink: Downlink):
  return downlink.status(202).text('Hello, Earth!')
```

## Methods

### `status(code: int)`

Sets the HTTP status code of the response. Takes the status code as its only argument, visit [mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) for more information.

The code is set to 200 (ok) by default.

```python
downlink.status(202)
```

### `header(name: str, value: str)`

Lets you specify custom HTTP headers. The example below shows how you would set the content type without the previous method.

```python
downlink.header('Content-Type', 'application/json')
```

### `text(message: str)`

Lets you set a body of type text. Under the hood it sets the content type to "text/plain", so that you don't have to.

```python
downlink.text('Hello, Earth!')
```

### `json(data: Dict | List)`

Takes a dict or a list and serializes it for you. Under the hood it sets the content type to "application/json", so that you don't have to.

```python
downlink.json({'name': 'Neil'})
```

### `html(document: str)`

Lets you send a html document. Under the hood it sets the content type to "text/html", so that you don't have to. 

```python
downlink.html('<h1>Hello, Earth!</h1>')
```

### `redirect(url: str)`

Satlink can also handle redirecting a user from one endpoint to another, or to any other site on the world wide web.

Under the hood, the status code changes to 301 (redirect), visit [mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) for more information.

```python
downlink.redirect('/mars')
```

### `remember(name: str, value: str, expires: datetime)`

Need to unload some information client-side? No problem! Satlink gives users the ability to set client-side cookies.

By default the expiration date is set to 42 days from present time, because the answer to everthing is 42, duh.

```python
downlink.remember('id', '1')
```

### `forget(name: str)`

Satlink also gives users the ability to remove client-side cookies. All you need to know is the name of the cookie.

```python
downlink.forget('id')
```

Up next:
[Uplink](Uplink)
