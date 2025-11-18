# Aula 2.3: Padrões de Design para APIs

## Objetivos

- Entender o padrão Facade
- Implementar Repository Pattern
- Criar Service Layer
- Aplicar Dependency Injection avançado
- Organizar código com Clean Architecture

---

## 1. API Facade Pattern

### Conceito

O padrão Facade fornece uma interface simplificada para um subsistema complexo.

### Exemplo: Facade para Múltiplas APIs

```python
from fastapi import FastAPI, Depends
from typing import List

app = FastAPI()

# APIs externas (simuladas)
class APICliente:
    async def buscar_cliente(self, id: int):
        # Simula chamada a API externa
        return {"id": id, "nome": "João"}

class APIPedido:
    async def buscar_pedidos(self, cliente_id: int):
        # Simula chamada a API externa
        return [{"id": 1, "total": 100.0}]

# Facade
class ClienteFacade:
    def __init__(self):
        self.api_cliente = APICliente()
        self.api_pedido = APIPedido()
    
    async def obter_dados_completos(self, cliente_id: int):
        cliente = await self.api_cliente.buscar_cliente(cliente_id)
        pedidos = await self.api_pedido.buscar_pedidos(cliente_id)
        
        return {
            "cliente": cliente,
            "pedidos": pedidos,
            "total_pedidos": len(pedidos)
        }

# Dependency
def get_facade() -> ClienteFacade:
    return ClienteFacade()

# Endpoint
@app.get("/clientes/{cliente_id}/completo")
async def get_cliente_completo(
    cliente_id: int,
    facade: ClienteFacade = Depends(get_facade)
):
    return await facade.obter_dados_completos(cliente_id)
```

---

## 2. Repository Pattern

### Conceito

O Repository Pattern abstrai a camada de acesso a dados.

### Implementação

```python
from abc import ABC, abstractmethod
from typing import List, Optional
from app.models.item import Item

# Interface
class ItemRepository(ABC):
    @abstractmethod
    async def get_by_id(self, item_id: int) -> Optional[Item]:
        pass
    
    @abstractmethod
    async def get_all(self, skip: int = 0, limit: int = 10) -> List[Item]:
        pass
    
    @abstractmethod
    async def create(self, item: Item) -> Item:
        pass
    
    @abstractmethod
    async def update(self, item_id: int, item: Item) -> Optional[Item]:
        pass
    
    @abstractmethod
    async def delete(self, item_id: int) -> bool:
        pass

# Implementação
class SQLItemRepository(ItemRepository):
    def __init__(self, db):
        self.db = db
    
    async def get_by_id(self, item_id: int) -> Optional[Item]:
        # Implementação com SQLAlchemy
        return self.db.query(Item).filter(Item.id == item_id).first()
    
    async def get_all(self, skip: int = 0, limit: int = 10) -> List[Item]:
        return self.db.query(Item).offset(skip).limit(limit).all()
    
    async def create(self, item: Item) -> Item:
        self.db.add(item)
        self.db.commit()
        self.db.refresh(item)
        return item
    
    async def update(self, item_id: int, item: Item) -> Optional[Item]:
        db_item = await self.get_by_id(item_id)
        if not db_item:
            return None
        
        for key, value in item.dict().items():
            setattr(db_item, key, value)
        
        self.db.commit()
        self.db.refresh(db_item)
        return db_item
    
    async def delete(self, item_id: int) -> bool:
        db_item = await self.get_by_id(item_id)
        if not db_item:
            return False
        
        self.db.delete(db_item)
        self.db.commit()
        return True

# Dependency
def get_repository(db = Depends(get_db)) -> ItemRepository:
    return SQLItemRepository(db)

# Uso no endpoint
@app.get("/items/{item_id}")
async def get_item(
    item_id: int,
    repository: ItemRepository = Depends(get_repository)
):
    item = await repository.get_by_id(item_id)
    if not item:
        raise HTTPException(status_code=404, detail="Item não encontrado")
    return item
```

---

## 3. Service Layer Pattern

### Conceito

A Service Layer contém a lógica de negócio da aplicação.

### Implementação

```python
from typing import List, Optional
from app.repositories.item_repository import ItemRepository
from app.schemas.item import ItemCreate, ItemUpdate

class ItemService:
    def __init__(self, repository: ItemRepository):
        self.repository = repository
    
    async def criar_item(self, item_data: ItemCreate) -> Item:
        # Lógica de negócio
        if item_data.price < 0:
            raise ValueError("Preço não pode ser negativo")
        
        # Validações adicionais
        if len(item_data.name) < 3:
            raise ValueError("Nome deve ter pelo menos 3 caracteres")
        
        # Criar item
        item = Item(**item_data.dict())
        return await self.repository.create(item)
    
    async def atualizar_item(
        self,
        item_id: int,
        item_data: ItemUpdate
    ) -> Optional[Item]:
        # Verificar se existe
        item = await self.repository.get_by_id(item_id)
        if not item:
            return None
        
        # Aplicar atualizações
        update_data = item_data.dict(exclude_unset=True)
        for field, value in update_data.items():
            setattr(item, field, value)
        
        return await self.repository.update(item_id, item)
    
    async def listar_itens(
        self,
        skip: int = 0,
        limit: int = 10,
        min_price: Optional[float] = None
    ) -> List[Item]:
        items = await self.repository.get_all(skip, limit)
        
        # Filtro de negócio
        if min_price:
            items = [item for item in items if item.price >= min_price]
        
        return items

# Dependency
def get_item_service(
    repository: ItemRepository = Depends(get_repository)
) -> ItemService:
    return ItemService(repository)

# Uso no endpoint
@app.post("/items/")
async def create_item(
    item_data: ItemCreate,
    service: ItemService = Depends(get_item_service)
):
    try:
        item = await service.criar_item(item_data)
        return item
    except ValueError as e:
        raise HTTPException(status_code=400, detail=str(e))
```

---

## 4. Dependency Injection Avançado

### Factory Pattern com DI

```python
from fastapi import FastAPI, Depends
from typing import Protocol

app = FastAPI()

# Protocol (interface)
class EmailService(Protocol):
    async def send_email(self, to: str, subject: str, body: str):
        ...

# Implementações
class SMTPEmailService:
    async def send_email(self, to: str, subject: str, body: str):
        print(f"Enviando email via SMTP para {to}")

class SendGridEmailService:
    async def send_email(self, to: str, subject: str, body: str):
        print(f"Enviando email via SendGrid para {to}")

# Factory
def get_email_service() -> EmailService:
    # Pode ler de config
    email_provider = "smtp"  # ou "sendgrid"
    
    if email_provider == "smtp":
        return SMTPEmailService()
    else:
        return SendGridEmailService()

# Uso
@app.post("/send-email/")
async def send_email(
    to: str,
    subject: str,
    body: str,
    email_service: EmailService = Depends(get_email_service)
):
    await email_service.send_email(to, subject, body)
    return {"message": "Email enviado"}
```

### Singleton com DI

```python
from fastapi import FastAPI, Depends

app = FastAPI()

class DatabaseConnection:
    _instance = None
    
    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            cls._instance.connected = False
        return cls._instance
    
    def connect(self):
        self.connected = True
        print("Conectado ao banco")
    
    def disconnect(self):
        self.connected = False
        print("Desconectado do banco")

def get_db() -> DatabaseConnection:
    db = DatabaseConnection()
    if not db.connected:
        db.connect()
    return db

@app.get("/")
async def root(db: DatabaseConnection = Depends(get_db)):
    return {"connected": db.connected}
```

---

## 5. Clean Architecture

### Estrutura de Pastas

```
app/
├── __init__.py
├── main.py                 # Configuração FastAPI
├── api/                    # Camada de apresentação
│   ├── __init__.py
│   ├── v1/
│   │   ├── __init__.py
│   │   └── endpoints/
│   │       ├── items.py
│   │       └── users.py
│   └── dependencies.py
├── core/                   # Configurações core
│   ├── config.py
│   └── security.py
├── models/                 # Modelos de domínio
│   ├── item.py
│   └── user.py
├── schemas/                # Schemas Pydantic
│   ├── item.py
│   └── user.py
├── repositories/           # Camada de dados
│   ├── item_repository.py
│   └── user_repository.py
├── services/               # Lógica de negócio
│   ├── item_service.py
│   └── user_service.py
└── utils/                  # Utilitários
    ├── logging.py
    └── errors.py
```

### Exemplo Completo

**app/api/v1/endpoints/items.py:**
```python
from fastapi import APIRouter, Depends, HTTPException
from app.schemas.item import ItemCreate, ItemResponse
from app.services.item_service import ItemService
from app.api.dependencies import get_item_service

router = APIRouter(prefix="/items", tags=["items"])

@router.post("/", response_model=ItemResponse)
async def create_item(
    item_data: ItemCreate,
    service: ItemService = Depends(get_item_service)
):
    return await service.criar_item(item_data)
```

**app/services/item_service.py:**
```python
from app.repositories.item_repository import ItemRepository
from app.schemas.item import ItemCreate

class ItemService:
    def __init__(self, repository: ItemRepository):
        self.repository = repository
    
    async def criar_item(self, item_data: ItemCreate):
        # Lógica de negócio aqui
        return await self.repository.create(item_data)
```

**app/repositories/item_repository.py:**
```python
from app.models.item import Item
from sqlalchemy.orm import Session

class ItemRepository:
    def __init__(self, db: Session):
        self.db = db
    
    async def create(self, item: Item):
        self.db.add(item)
        self.db.commit()
        return item
```

---

## 6. Error Handling Centralizado

### Custom Exceptions

```python
# app/utils/exceptions.py
class AppException(Exception):
    def __init__(self, message: str, status_code: int = 500):
        self.message = message
        self.status_code = status_code
        super().__init__(self.message)

class ItemNotFoundError(AppException):
    def __init__(self, item_id: int):
        super().__init__(f"Item {item_id} não encontrado", 404)

class ValidationError(AppException):
    def __init__(self, message: str):
        super().__init__(message, 400)
```

### Global Exception Handler

```python
# app/main.py
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse
from app.utils.exceptions import AppException

app = FastAPI()

@app.exception_handler(AppException)
async def app_exception_handler(request: Request, exc: AppException):
    return JSONResponse(
        status_code=exc.status_code,
        content={"detail": exc.message}
    )
```

---

## Resumo

Nesta aula você aprendeu:

- ✅ API Facade Pattern
- ✅ Repository Pattern
- ✅ Service Layer Pattern
- ✅ Dependency Injection avançado
- ✅ Clean Architecture
- ✅ Error handling centralizado

## Próximos Passos

1. Complete os exercícios práticos
2. Implemente o projeto do módulo
3. Revise os conceitos
4. Avance para o Módulo 3: Banco de Dados

