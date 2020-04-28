# Predefined values
If you have a path operation that receives a path parameter, but you want the possible valid path parameter values to be predefined, you can use a standard Python Enum.

```python
from enum import Enum

from fastapi import FastAPI


class ModelName(str, Enum):
    alexnet = "alexnet"
    resnet = "resnet"
    lenet = "lenet"


app = FastAPI()


@app.get("/model/{model_name}")
async def get_model(model_name: ModelName):
    print(type(model_name))
    print(model_name)
    if model_name == ModelName.alexnet:
        return {"model_name": model_name, "message": "Deep Learning FTW!"}
    if model_name.value == "lenet":
        return {"model_name": model_name, "message": "LeCNN all the images"}
    return {"model_name": model_name, "message": "Have some residuals"}
```
Here model_name is path parameter and we have used an enum to represent that. This will help us to use the parameter type enum directly with code. The path parameter is being converted to Enum before ready to be use inside function.

`
<enum 'ModelName'>
ModelName.lenet
`

## Return enumeration members
You can return enum members from your path operation, even nested in a JSON body (e.g. a dict).

```python
from enum import Enum

from fastapi import FastAPI


class ModelName(str, Enum):
    alexnet = "alexnet"
    resnet = "resnet"
    lenet = "lenet"


app = FastAPI()


@app.get("/model/{model_name}")
async def get_model(model_name: ModelName):
    if model_name == ModelName.alexnet:
        return {"model_name": model_name, "message": "Deep Learning FTW!"}
    if model_name.value == "lenet":
        return {"model_name": model_name, "message": "LeCNN all the images"}
    return {"model_name": model_name, "message": "Have some residuals"}
```

When we are return enum is getting converted to value automatically.

## Path parameters containing paths
Passing path parameter in path variable is not a standard approach. But we can still achieve it in Fast API by using Starlette's internal tool.
`/files/{file_path:path}`

## Query Parameters
When you declare other function parameters that are not part of the path parameters, they are automatically interpreted as "query" parameters.

```python
from fastapi import FastAPI

app = FastAPI()

fake_items_db = [{"item_name": "Foo"}, {"item_name": "Bar"}, {"item_name": "Baz"}]
#As we have not defined skip and limit in path so they will automatically appeared in query parameters
@app.get("/items/")
async def read_item(skip: int = 0, limit: int = 10):
    return fake_items_db[skip : skip + limit]
```
## Optional parameters
The same way, you can declare optional query parameters, by setting their default to None

```python
from fastapi import FastAPI

app = FastAPI()
# The parameter q in path will be optional
@app.get("/items/{item_id}")
async def read_item(item_id: str, q: str = None):
    if q:
        return {"item_id": item_id, "q": q}
    return {"item_id": item_id}
```