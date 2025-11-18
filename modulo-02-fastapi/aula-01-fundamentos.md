# Aula 2.1: FastAPI Fundamentos

## Objetivos

- Entender o que é FastAPI e suas vantagens
- Criar sua primeira aplicação FastAPI
- Trabalhar com routing e parâmetros
- Validar dados com Pydantic
- Usar Dependency Injection
- Criar respostas customizadas

---

## 1. Introdução ao FastAPI

### O que é FastAPI?

FastAPI é um framework web moderno e rápido para construir APIs com Python, baseado em type hints padrão do Python.

### Vantagens

- **Performance**: Uma das frameworks mais rápidas (comparable a Node.js e Go)
- **Type Hints**: Validação automática de tipos
- **Documentação Automática**: Swagger/OpenAPI gerado automaticamente
- **Async/Await**: Suporte nativo para código assíncrono
- **Padrões Modernos**: Baseado em padrões abertos (OpenAPI, JSON Schema)

### Instalação

```bash
pip install fastapi uvicorn
```

### Primeira Aplicação

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
async def root():
    return {"message": "Hello World"}

@app.get("/items/{item_id}")
async def read_item(item_id: int):
    return {"item_id": item_id}
```

### Executar a Aplicação

```bash
uvicorn main:app --reload
```

Acesse:
- API: http://localhost:8000
- Docs: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

---

## 2. Routing e Path Parameters

### Path Parameters

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/items/{item_id}")
async def read_item(item_id: int):
    return {"item_id": item_id}

# Múltiplos parâmetros
@app.get("/users/{user_id}/items/{item_id}")
async def read_user_item(user_id: int, item_id: int):
    return {"user_id": user_id, "item_id": item_id}
```

### Path Parameters com Tipos

```python
from fastapi import FastAPI
from uuid import UUID

app = FastAPI()

@app.get("/items/{item_id}")
async def read_item(item_id: UUID):
    return {"item_id": item_id}
```

### Path Parameters Opcionais

```python
from typing import Optional

@app.get("/items/{item_id}")
async def read_item(item_id: int, q: Optional[str] = None):
    result = {"item_id": item_id}
    if q:
        result.update({"q": q})
    return result
```

---

## 3. Query Parameters

### Query Parameters Básicos

```python
from fastapi import FastAPI
from typing import Optional

app = FastAPI()

@app.get("/items/")
async def read_items(skip: int = 0, limit: int = 10):
    return {"skip": skip, "limit": limit}
```

### Query Parameters Opcionais

```python
@app.get("/items/")
async def read_items(
    skip: int = 0,
    limit: int = 10,
    q: Optional[str] = None
):
    return {"skip": skip, "limit": limit, "q": q}
```

### Query Parameters com Validação

```python
from fastapi import Query

@app.get("/items/")
async def read_items(
    q: Optional[str] = Query(None, min_length=3, max_length=50),
    skip: int = Query(0, ge=0),
    limit: int = Query(10, ge=1, le=100)
):
    return {"q": q, "skip": skip, "limit": limit}
```

---

## 4. Request Body

### Body com Pydantic

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    name: str
    description: Optional[str] = None
    price: float
    tax: Optional[float] = None

@app.post("/items/")
async def create_item(item: Item):
    return item
```

### Body + Path + Query Parameters

```python
@app.put("/items/{item_id}")
async def update_item(
    item_id: int,
    item: Item,
    q: Optional[str] = None
):
    result = {"item_id": item_id, **item.dict()}
    if q:
        result.update({"q": q})
    return result
```

### Múltiplos Body Parameters

```python
class User(BaseModel):
    username: str
    email: str

class Item(BaseModel):
    name: str
    price: float

@app.post("/items/{item_id}")
async def create_item(
    item_id: int,
    item: Item,
    user: User
):
    return {"item_id": item_id, "item": item, "user": user}
```

---

## 5. Response Models

### Response Model Básico

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    name: str
    price: float

class ItemResponse(BaseModel):
    name: str
    price: float
    tax: float

@app.post("/items/", response_model=ItemResponse)
async def create_item(item: Item):
    return {
        "name": item.name,
        "price": item.price,
        "tax": item.price * 0.1
    }
```

### Response Status Codes

```python
from fastapi import FastAPI, status

@app.post("/items/", status_code=status.HTTP_201_CREATED)
async def create_item(item: Item):
    return item
```

### Response Headers

```python
from fastapi import FastAPI, Response

@app.get("/items/")
async def read_items(response: Response):
    response.headers["X-Custom-Header"] = "custom-value"
    return {"message": "Hello"}
```

---

## 6. Dependency Injection

### Dependências Simples

```python
from fastapi import FastAPI, Depends

app = FastAPI()

def common_parameters(q: Optional[str] = None, skip: int = 0, limit: int = 10):
    return {"q": q, "skip": skip, "limit": limit}

@app.get("/items/")
async def read_items(commons: dict = Depends(common_parameters)):
    return commons
```

### Dependências com Classes

```python
from fastapi import FastAPI, Depends

app = FastAPI()

class CommonQueryParams:
    def __init__(self, q: Optional[str] = None, skip: int = 0, limit: int = 10):
        self.q = q
        self.skip = skip
        self.limit = limit

@app.get("/items/")
async def read_items(commons: CommonQueryParams = Depends()):
    return commons
```

### Dependências Aninhadas

```python
def query_extractor(q: Optional[str] = None):
    return q

def query_or_cookie_extractor(
    q: str = Depends(query_extractor),
    last_query: Optional[str] = None
):
    if not q:
        return last_query
    return q

@app.get("/items/")
async def read_query(query_or_default: str = Depends(query_or_cookie_extractor)):
    return {"q_or_cookie": query_or_default}
```

### Dependências para Autenticação

```python
from fastapi import FastAPI, Depends, HTTPException, status
from fastapi.security import HTTPBearer

app = FastAPI()
security = HTTPBearer()

async def verificar_token(token: str = Depends(security)):
    if token.credentials != "secret-token":
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Token inválido"
        )
    return token.credentials

@app.get("/protected/")
async def protected_route(token: str = Depends(verificar_token)):
    return {"message": "Acesso autorizado", "token": token}
```

---

## 7. Validação de Dados

### Validação com Pydantic

```python
from pydantic import BaseModel, Field, validator

class Item(BaseModel):
    name: str = Field(..., min_length=1, max_length=100)
    price: float = Field(..., gt=0)
    description: Optional[str] = Field(None, max_length=500)
    
    @validator('name')
    def name_must_not_be_empty(cls, v):
        if not v.strip():
            raise ValueError('Nome não pode ser vazio')
        return v.strip()
    
    @validator('price')
    def price_must_be_positive(cls, v):
        if v <= 0:
            raise ValueError('Preço deve ser positivo')
        return v
```

### Validação de Listas

```python
from typing import List

class Item(BaseModel):
    name: str
    price: float

@app.post("/items/")
async def create_items(items: List[Item]):
    return {"items": items, "count": len(items)}
```

### Validação Customizada

```python
from pydantic import BaseModel, validator
from datetime import datetime

class Event(BaseModel):
    name: str
    date: datetime
    
    @validator('date')
    def date_must_be_future(cls, v):
        if v < datetime.now():
            raise ValueError('Data deve ser no futuro')
        return v
```

---

## 8. Error Handling

### HTTPException

```python
from fastapi import FastAPI, HTTPException

app = FastAPI()

items = {"foo": "The Foo Wrestlers"}

@app.get("/items/{item_id}")
async def read_item(item_id: str):
    if item_id not in items:
        raise HTTPException(
            status_code=404,
            detail="Item não encontrado",
            headers={"X-Error": "Item não existe"}
        )
    return {"item": items[item_id]}
```

### Exception Handlers Customizados

```python
from fastapi import FastAPI, Request, status
from fastapi.responses import JSONResponse
from fastapi.exceptions import RequestValidationError

app = FastAPI()

@app.exception_handler(RequestValidationError)
async def validation_exception_handler(request: Request, exc: RequestValidationError):
    return JSONResponse(
        status_code=status.HTTP_422_UNPROCESSABLE_ENTITY,
        content={"detail": exc.errors(), "body": exc.body}
    )

class ItemNotFoundError(Exception):
    pass

@app.exception_handler(ItemNotFoundError)
async def item_not_found_handler(request: Request, exc: ItemNotFoundError):
    return JSONResponse(
        status_code=404,
        content={"message": "Item não encontrado"}
    )
```

---

## 9. Middleware

### Middleware Básico

```python
from fastapi import FastAPI, Request
import time

app = FastAPI()

@app.middleware("http")
async def add_process_time_header(request: Request, call_next):
    start_time = time.time()
    response = await call_next(request)
    process_time = time.time() - start_time
    response.headers["X-Process-Time"] = str(process_time)
    return response
```

### CORS Middleware

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # Em produção, especifique domínios
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

---

## 10. Estrutura de Projeto

### Organização Recomendada

```
projeto/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── api/
│   │   ├── __init__.py
│   │   └── routes.py
│   ├── models/
│   │   ├── __init__.py
│   │   └── item.py
│   └── schemas/
│       ├── __init__.py
│       └── item.py
├── requirements.txt
└── README.md
```

### Exemplo de Estrutura

**app/main.py:**
```python
from fastapi import FastAPI
from app.api import routes

app = FastAPI(title="Minha API")
app.include_router(routes.router)
```

**app/api/routes.py:**
```python
from fastapi import APIRouter
from app.schemas.item import Item

router = APIRouter(prefix="/api/v1", tags=["items"])

@router.get("/items/")
async def read_items():
    return {"items": []}

@router.post("/items/")
async def create_item(item: Item):
    return item
```

---

## Resumo

Nesta aula você aprendeu:

- ✅ Criar aplicações FastAPI
- ✅ Trabalhar com routing e parâmetros
- ✅ Validar dados com Pydantic
- ✅ Usar Dependency Injection
- ✅ Criar respostas customizadas
- ✅ Tratar erros
- ✅ Usar middleware
- ✅ Organizar projetos

## Próximos Passos

1. Complete os exercícios práticos
2. Revise os conceitos
3. Avance para a Aula 2.2: FastAPI Avançado

