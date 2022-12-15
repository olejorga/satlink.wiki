# Downlink

> All handlers must return a reponse. Satlink calls these "downlinks", get it? Satlink incorporates a series of essential responses for returning different datatypes. In Satlink these responses are organized in methods on the `Downlink` class.

## Usage

```python
from satlink import Satellite

@app.get('/')
def index(uplink, downlink):
  downlink.code(202)
  downlink.text("Hello, World!")

  return downlink
```

The API uses the builder pattern to allow users to tailor the downlink to their liking.

## Methods

### `code(code: int)`

Sets the HTTP status code of the response. Takes the status code as its only argument, visit [mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) for more information.

The code is set to 200 ("Ok") by default.

```python
👉 downlink.code(202)
```

### `content(type: str)`

Sets the value of the HTTP content type header. Takes the type as its only argument, visit visit [mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) for more information.

```python
👉 downlink.content("application/json")
```

### `header(name: str, value: str)`

Lets you specify custom HTTP headers. The example below shows how you would set the content type without the previous method.

```python
👉 downlink.header("Content-Type" "application/json")
```

### `text(data: str)`

Lets you set a body of type text. Under the hood it sets the content type to "text/plain", so that you don't have to.

```python
👉 downlink.text("Hello, World!")
```

### `json(data: dict | list)`

Lets you set a body of type text. Under the hood it sets the content type to "application/json", so that you don't have to. 

In addition, it takes a dictionary or a list of dictionaries and serializes it for you.

```python
👉 downlink.json({ "msg": "Hello, World!" })
```

### `redirect(url: str)`

Satlink can also handle redirecting a user from one endpoint to another, or to any other site on the world wide web.

Under the hood, the status code changes to 301 ("Redirect"), visit [mdn](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) for more information.

```python
👉 downlink.redirect("/mars")
```

### `cookie(name: str, value: str, expires: datetime)`

Need to unload some information client-side? No problem! Satlink gives users the ability to set client-side cookies.

By default the expiration date is set to 42 days from present time, because the answer to everthing is 42, duh.

```python
👉 downlink.cookie("id", "1")
```

### `eat(name: str)`

Satlink also gives users the ability to remove client-side cookies. All you need to know is the name of the cookie.

```python
👉 downlink.eat("id")
```

Up next:
[Uplink [&#8618;]](Uplink)
