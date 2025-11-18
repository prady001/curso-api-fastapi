# Aula 2.2: FastAPI Avançado

## Objetivos

- Trabalhar com background tasks
- Implementar WebSockets
- Testar aplicações FastAPI
- Customizar OpenAPI/Swagger
- Usar APIRouter para organização
- Implementar versionamento de API

---

## 1. Background Tasks

### Tasks Simples

```python
from fastapi import FastAPI, BackgroundTasks

app = FastAPI()

def escrever_log(message: str):
    with open("log.txt", "a") as f:
        f.write(f"{message}\n")

@app.post("/send-notification/{email}")
async def send_notification(
    email: str,
    background_tasks: BackgroundTasks
):
    background_tasks.add_task(escrever_log, f"Email enviado para {email}")
    return {"message": "Notificação enviada"}
```

### Tasks com Dependências

```python
from fastapi import FastAPI, BackgroundTasks, Depends

app = FastAPI()

def get_db():
    # Simula conexão com banco
    return "database_connection"

def escrever_no_banco(db, message: str):
    print(f"Escrevendo no banco: {message}")

@app.post("/items/")
async def create_item(
    background_tasks: BackgroundTasks,
    db: str = Depends(get_db)
):
    background_tasks.add_task(escrever_no_banco, db, "Item criado")
    return {"message": "Item criado"}
```

---

## 2. WebSockets

### WebSocket Básico

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()

@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    await websocket.accept()
    try:
        while True:
            data = await websocket.receive_text()
            await websocket.send_text(f"Message text was: {data}")
    except WebSocketDisconnect:
        print("Cliente desconectado")
```

### WebSocket com Gerenciamento de Conexões

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect
from typing import List

app = FastAPI()

class ConnectionManager:
    def __init__(self):
        self.active_connections: List[WebSocket] = []
    
    async def connect(self, websocket: WebSocket):
        await websocket.accept()
        self.active_connections.append(websocket)
    
    def disconnect(self, websocket: WebSocket):
        self.active_connections.remove(websocket)
    
    async def send_personal_message(self, message: str, websocket: WebSocket):
        await websocket.send_text(message)
    
    async def broadcast(self, message: str):
        for connection in self.active_connections:
            await connection.send_text(message)

manager = ConnectionManager()

@app.websocket("/ws/{client_id}")
async def websocket_endpoint(websocket: WebSocket, client_id: int):
    await manager.connect(websocket)
    try:
        while True:
            data = await websocket.receive_text()
            await manager.send_personal_message(f"Você escreveu: {data}", websocket)
            await manager.broadcast(f"Cliente #{client_id} diz: {data}")
    except WebSocketDisconnect:
        manager.disconnect(websocket)
        await manager.broadcast(f"Cliente #{client_id} saiu")

@app.get("/")
async def get():
    return {"message": "WebSocket server"}
```

---

## 3. Testing

### TestClient

```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_read_main():
    response = client.get("/")
    assert response.status_code == 200
    assert response.json() == {"message": "Hello World"}

def test_create_item():
    response = client.post(
        "/items/",
        json={"name": "Foo", "price": 10.5}
    )
    assert response.status_code == 200
    assert response.json()["name"] == "Foo"
```

### Testes com Dependências

```python
from fastapi.testclient import TestClient
from app.main import app, get_db

def override_get_db():
    return "test_db"

app.dependency_overrides[get_db] = override_get_db

client = TestClient(app)

def test_with_override():
    response = client.get("/items/")
    assert response.status_code == 200
```

### Testes Assíncronos

```python
import pytest
from httpx import AsyncClient
from app.main import app

@pytest.mark.asyncio
async def test_read_item():
    async with AsyncClient(app=app, base_url="http://test") as ac:
        response = await ac.get("/items/1")
    assert response.status_code == 200
```

---

## 4. Customizando OpenAPI

### Metadata da API

```python
from fastapi import FastAPI

app = FastAPI(
    title="Minha API",
    description="API para gerenciar itens",
    version="1.0.0",
    terms_of_service="http://example.com/terms/",
    contact={
        "name": "Suporte",
        "url": "http://example.com/contact/",
        "email": "support@example.com",
    },
    license_info={
        "name": "MIT",
        "url": "https://opensource.org/licenses/MIT",
    },
)
```

### Tags Customizadas

```python
from fastapi import FastAPI

app = FastAPI(
    title="Minha API",
    openapi_tags=[
        {
            "name": "items",
            "description": "Operações com itens",
        },
        {
            "name": "users",
            "description": "Operações com usuários",
        },
    ]
)

@app.get("/items/", tags=["items"])
async def read_items():
    return []

@app.get("/users/", tags=["users"])
async def read_users():
    return []
```

### Esquemas Customizados

```python
from fastapi.openapi.utils import get_openapi

def custom_openapi():
    if app.openapi_schema:
        return app.openapi_schema
    openapi_schema = get_openapi(
        title="Minha API Customizada",
        version="2.0.0",
        description="API customizada",
        routes=app.routes,
    )
    app.openapi_schema = openapi_schema
    return app.openapi_schema

app.openapi = custom_openapi
```

---

## 5. APIRouter

### Organização com Routers

```python
from fastapi import APIRouter

router = APIRouter(prefix="/api/v1", tags=["items"])

@router.get("/items/")
async def read_items():
    return []

@router.post("/items/")
async def create_item(item: Item):
    return item
```

### Incluir Routers

```python
from fastapi import FastAPI
from app.api import items, users

app = FastAPI()

app.include_router(items.router, prefix="/api/v1")
app.include_router(users.router, prefix="/api/v1")
```

### Routers com Dependências

```python
from fastapi import APIRouter, Depends

router = APIRouter(
    prefix="/items",
    tags=["items"],
    dependencies=[Depends(verificar_token)]
)

@router.get("/")
async def read_items():
    return []
```

---

## 6. Versionamento de API

### Versionamento por Path

```python
from fastapi import FastAPI, APIRouter

app = FastAPI()

v1_router = APIRouter(prefix="/api/v1", tags=["v1"])
v2_router = APIRouter(prefix="/api/v2", tags=["v2"])

@v1_router.get("/items/")
async def read_items_v1():
    return {"version": "v1", "items": []}

@v2_router.get("/items/")
async def read_items_v2():
    return {"version": "v2", "items": []}

app.include_router(v1_router)
app.include_router(v2_router)
```

### Versionamento por Header

```python
from fastapi import FastAPI, Header

app = FastAPI()

@app.get("/items/")
async def read_items(api_version: str = Header(None)):
    if api_version == "v2":
        return {"version": "v2", "items": []}
    return {"version": "v1", "items": []}
```

---

## 7. File Upload

### Upload Simples

```python
from fastapi import FastAPI, File, UploadFile

app = FastAPI()

@app.post("/upload/")
async def upload_file(file: UploadFile = File(...)):
    contents = await file.read()
    return {
        "filename": file.filename,
        "content_type": file.content_type,
        "size": len(contents)
    }
```

### Múltiplos Arquivos

```python
from fastapi import FastAPI, File, UploadFile
from typing import List

app = FastAPI()

@app.post("/upload/")
async def upload_files(files: List[UploadFile] = File(...)):
    return {
        "filenames": [file.filename for file in files],
        "count": len(files)
    }
```

### Upload com Validação

```python
from fastapi import FastAPI, File, UploadFile, HTTPException

app = FastAPI()

ALLOWED_TYPES = ["image/jpeg", "image/png"]

@app.post("/upload/")
async def upload_image(file: UploadFile = File(...)):
    if file.content_type not in ALLOWED_TYPES:
        raise HTTPException(
            status_code=400,
            detail="Tipo de arquivo não permitido"
        )
    
    contents = await file.read()
    if len(contents) > 5 * 1024 * 1024:  # 5MB
        raise HTTPException(
            status_code=400,
            detail="Arquivo muito grande"
        )
    
    return {"filename": file.filename, "size": len(contents)}
```

---

## 8. Form Data

### Form Data Básico

```python
from fastapi import FastAPI, Form

app = FastAPI()

@app.post("/login/")
async def login(username: str = Form(...), password: str = Form(...)):
    return {"username": username}
```

### Form + File

```python
from fastapi import FastAPI, File, UploadFile, Form

app = FastAPI()

@app.post("/items/")
async def create_item(
    name: str = Form(...),
    price: float = Form(...),
    file: UploadFile = File(...)
):
    return {
        "name": name,
        "price": price,
        "filename": file.filename
    }
```

---

## 9. Cookies e Headers

### Cookies

```python
from fastapi import FastAPI, Cookie

app = FastAPI()

@app.get("/items/")
async def read_items(ads_id: Optional[str] = Cookie(None)):
    return {"ads_id": ads_id}
```

### Headers

```python
from fastapi import FastAPI, Header

app = FastAPI()

@app.get("/items/")
async def read_items(
    user_agent: Optional[str] = Header(None),
    x_token: Optional[str] = Header(None)
):
    return {
        "User-Agent": user_agent,
        "X-Token": x_token
    }
```

---

## 10. Lifespan Events

### Startup e Shutdown

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    print("Iniciando aplicação...")
    # Código de inicialização
    yield
    # Shutdown
    print("Encerrando aplicação...")
    # Código de limpeza

app = FastAPI(lifespan=lifespan)
```

---

## Resumo

Nesta aula você aprendeu:

- ✅ Background tasks
- ✅ WebSockets
- ✅ Testing com TestClient
- ✅ Customizar OpenAPI
- ✅ APIRouter para organização
- ✅ Versionamento de API
- ✅ File upload
- ✅ Cookies e headers
- ✅ Lifespan events

## Próximos Passos

1. Complete os exercícios práticos
2. Revise os conceitos
3. Avance para a Aula 2.3: Padrões de Design

