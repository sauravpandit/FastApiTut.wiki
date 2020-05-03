When you need to send data from a client (let's say, a browser) to your API, you send it as a request body.
A request body is data sent by the client to your API. A response body is the data your API sends to the client. Use pydantic to mode your data.

> * You cannot send a request body using a GET operation (HTTP method).
> * To send data, you have to use one of: POST (the more common), PUT, DELETE or PATCH.

# Parameter Resolution
> * If the parameter is also declared in the path, it will be used as a path parameter.
> * If the parameter is of a singular type (like int, float, str, bool, etc) it will be interpreted as a query parameter.
> * If the parameter is declared to be of the type of a Pydantic model, it will be interpreted as a request body.

# Request body + path parameters
FastAPI will recognize that the function parameters that match path parameters should be taken from the path, and that function parameters that are declared to be Pydantic models should be taken from the request body.

# Query Parameters and String Validations
FastAPI allows you to declare additional information and validation for your parameters. We are going to enforce that even though q is optional, whenever it is provided, it doesn't exceed a length of 50 characters.
So, when you need to declare a value as required while using Query, you can use **...** as the first argument to the Query callable.
```python
from fastapi import FastAPI, Query

app = FastAPI()

@app.get("/items/")
async def read_items(q: str = Query(None, max_length=50)):
    results = {"items": [{"item_id": "Foo"}, {"item_id": "Bar"}]}
    if q:
        results.update({"q": q})
    return results
```

## Query parameter list / multiple values
When you define a query parameter explicitly with Query you can also declare it to receive a list of values, or said in other way, to receive multiple values.

```python
from typing import List

from fastapi import FastAPI, Query

app = FastAPI()

@app.get("/items/")
async def read_items(q: List[str] = Query(None)):
    query_items = {"q": q}
    return query_items
```