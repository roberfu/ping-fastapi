# ping-fastapi
Ping project in FastAPI

## Create the project
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install "fastapi[standard]"
```

## Write the server
In `main.py`:
```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/ping")
def read_ping():
    return {"message": "pong"}
```

## Run the project
```bash
fastapi dev
```

## Test it
```bash
curl http://127.0.0.1:8000/ping
# Response: {"message":"pong"}
```
