# Endpoint

> You can look at endpoints as the addresses (or routes) to the different pages of your website. Some endpoints can render visual pages, such as text or HTML code, and some may only return data, e.g. in the form of JSON. Endpoints have logic in them. Logic that gets executed when a certain address is requested by the end user. The logic of these endpoints are encapsulated in special functions called **_"handlers"_**.

## Handlers

The hanlder is a function that encapsulates all the logic of the endpoint. It is dependent on a endpoint decorator and is therefor always adjacent to the endpoint definition. The handler takes exactly **2** arguments, a [uplink object](Uplink) and a [downlink object](Downlink), where the latter is supposed to be returned from the handler.

```python
@app.datalink('/astronauts')
def astronauts(uplink: Uplink, downlink: Downlink):
    return downlink.json([{'name': 'Neil'}, {'name': 'Buzz'}])
```

However, you may also detach the handler from its endpoint. This is useful in more messy and complex applications, where you may want to sepparate endpoint routes from handlers, in order to create different layers of concerns.

```python
def astronauts(uplink: Uplink, downlink: Downlink):
    return downlink.json([{'name': 'Neil'}, {'name': 'Buzz'}])

app.get('/astronauts')(astronauts)
```

The framework contains an array of essential types of responses. To learn more about these, visit the topic on [downlink](Downlink).

Up next:
[Downlink](Downlink)
