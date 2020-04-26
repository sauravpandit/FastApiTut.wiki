# Fast API features
* Small and quick
* Async IO
* Runs on starlette and Pydant model.
* Based on Open API

FastAPI generates a "schema" with all your API using the OpenAPI standard for defining APIs.
Fast API need an instance of Fast api
```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
async def root():
    return {"message": "Hello World"}
```
Inatance of FastAPI() class is starting point.

`uvicorn main:app --reload`

> FastAPI is a class that inherits directly from Starlette. Starlette is ASGI framework based on uvicorn ASGI python server.

There are many other objects and models that will be automatically converted to JSON (including ORMs, etc). Try using your favorite ones, it's highly probable that they are already supported.

> All the data validation is performed under the hood by Pydantic, so you get all the benefits from it. And you know you are in good hands.

# Order matters
When creating path operations, you can find situations where you have a fixed path.
Like `/users/me`, let's say that it's to get data about the current user.

And then you can also have a path `/users/{user_id}` to get data about a specific user by some user ID.

Because path operations are evaluated in order, you need to make sure that the path for /users/me is declared before the one for `/users/{user_id}`
