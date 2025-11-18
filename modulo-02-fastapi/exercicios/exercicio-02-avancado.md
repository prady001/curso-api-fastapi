# Exercícios - FastAPI Avançado

## Exercício 1: Background Tasks

Crie um endpoint que:
- Recebe dados de um formulário
- Salva em background em um arquivo
- Retorna resposta imediata

**Template:**
```python
from fastapi import FastAPI, BackgroundTasks

app = FastAPI()

def salvar_em_arquivo(dados: str):
    # Seu código aqui
    pass

@app.post("/form/")
async def submit_form(
    nome: str,
    email: str,
    background_tasks: BackgroundTasks
):
    # Seu código aqui
    pass
```

---

## Exercício 2: WebSocket

Crie um chat simples com WebSocket:
- Cliente envia mensagem
- Servidor retorna echo
- Suporta múltiplos clientes

**Template:**
```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()

@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    # Seu código aqui
    pass
```

---

## Exercício 3: Testing

Escreva testes para:
- GET `/items/`
- POST `/items/`
- GET `/items/{item_id}` (casos de sucesso e erro)

**Template:**
```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_read_items():
    # Seu código aqui
    pass

def test_create_item():
    # Seu código aqui
    pass

def test_get_item_not_found():
    # Seu código aqui
    pass
```

---

## Exercício 4: APIRouter

Organize endpoints em routers:
- Router para `/api/v1/items`
- Router para `/api/v1/users`
- Inclua ambos no app principal

**Template:**
```python
from fastapi import FastAPI, APIRouter

app = FastAPI()

items_router = APIRouter(prefix="/items", tags=["items"])
users_router = APIRouter(prefix="/users", tags=["users"])

# Seu código aqui
```

---

## Exercício 5: File Upload

Crie endpoint que:
- Recebe upload de imagem
- Valida tipo (apenas jpg, png)
- Valida tamanho (máx 5MB)
- Retorna informações do arquivo

**Template:**
```python
from fastapi import FastAPI, File, UploadFile, HTTPException

app = FastAPI()

@app.post("/upload/")
async def upload_image(file: UploadFile = File(...)):
    # Seu código aqui
    pass
```

---

## Soluções

As soluções estão disponíveis em `./solucoes/`. Tente resolver antes de consultar!

