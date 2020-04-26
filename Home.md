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

