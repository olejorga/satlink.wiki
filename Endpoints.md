# Endpoints

> You can look at endpoints as the addresses (or routes) to the different pages of your website. Some endpoints can render visual pages, such as text or HTML code, and some may only return raw data, in the form of JSON. Endpoints have logic in them. Logic that gets executed when a certain address is requested by the end user. The logic of these endpoints are encapsulated in special functions called **_"controllers"_**.

## Methods

You can have multiple endpoints with the same address, as long as they are requested via different HTTP methods. Pipeline implements the most essential of these methods: `GET`, `POST`, `PUT` and `DELETE`. You can specify endpoints with these different methods by using the following syntax:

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

### DELETE
```python
@app.delete('/users')
```

## Controllers

The controller is a function that encapsulates all the logic in the endpoint. It is dependend on a endpoint decorator and is therefor always adjacent to the endpoint definition. The controller takes exactly **1** argument, a [request object](https://github.com/olejorga/pipeline/wiki/Requests), and always returns a [response object](https://github.com/olejorga/pipeline/wiki/Responses).

```python
@app.get('/users')
def read_users(req):
    return Response('Here are the users!')
```

However, you may also detach a controller from its endpoint. This is useful in more messy and complex applications, where you may want to sepparate endpoint routes from controllers, in order to create different layers of concerns.

```python
def read_users(req):
    return Response('Here are the users!')

app.get('/users')(read_users)
```

The framework contains an array of essential types of responses. To learn more about these, visit the topic on [responses](https://github.com/olejorga/pipeline/wiki/Responses).

Up next:
[Responses [&#8618;]](https://github.com/olejorga/pipeline/wiki/Responses)