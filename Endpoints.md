# Endpoints

> You can look at endpoints as the addresses (or routes) to the different pages of your website. Some endpoints can render visual pages, such as text or HTML code, and some may only return data, e.g. in the form of JSON. Endpoints have logic in them. Logic that gets executed when a certain address is requested by the end user. The logic of these endpoints are encapsulated in special functions called **_"handlers"_**.

## Methods

You can have multiple endpoints with the same address, as long as they are requested via different HTTP methods. Satlink implements the most essential of these methods: `GET`, `POST`, `PUT`, `PATCH` and `DELETE`. You can specify endpoints with these different methods by using the following syntax:

### GET
```python
@app.get('/users')
```

### POST
```python
@app.post('/users')
```

### PUT
```python
@app.put('/users')
```

### PATCH
```python
@app.patch('/users')
```

### DELETE
```python
@app.delete('/users')
```

## Controllers

The controller is a function that encapsulates all the logic in the endpoint. It is dependent on a endpoint decorator and is therefor always adjacent to the endpoint definition. The controller takes exactly **2** arguments, a [uplink object](Uplink) and a [downlink object](Downlink), where the latter is supposed to be returned from the handler.

```python

@app.get('/users')
def read_users(uplink, downlink):
    return downlink.text('Here are the users!')
```

However, you may also detach the handler from its endpoint. This is useful in more messy and complex applications, where you may want to sepparate endpoint routes from controllers, in order to create different layers of concerns.

```python
def read_users(uplink, downlink):
    return downlink.text('Here are the users!')

app.get('/users')(read_users)
```

The framework contains an array of essential types of responses. To learn more about these, visit the topic on [downlink](Downlink).

Up next:
[Downlink [&#8618;]](Downlink)