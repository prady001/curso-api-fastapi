# Exercícios - SQLAlchemy Assíncrono

## Exercício 1: Configuração Assíncrona

Configure SQLAlchemy assíncrono:
- Engine assíncrono
- Session factory assíncrona
- Dependency para FastAPI

**Template:**
```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker

# Seu código aqui
```

---

## Exercício 2: Queries Assíncronas

Implemente funções assíncronas:
1. Buscar todos os produtos
2. Buscar produto por ID
3. Buscar produtos por categoria
4. Criar novo produto

**Template:**
```python
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select

async def get_produtos(db: AsyncSession):
    # Seu código aqui
    pass

async def get_produto(db: AsyncSession, produto_id: int):
    # Seu código aqui
    pass

async def create_produto(db: AsyncSession, produto_data: dict):
    # Seu código aqui
    pass
```

---

## Exercício 3: Endpoints FastAPI Assíncronos

Crie endpoints FastAPI que usam SQLAlchemy assíncrono:
- GET `/produtos/` - Lista produtos
- GET `/produtos/{id}` - Busca produto
- POST `/produtos/` - Cria produto

**Template:**
```python
from fastapi import FastAPI, Depends
from sqlalchemy.ext.asyncio import AsyncSession

app = FastAPI()

@app.get("/produtos/")
async def list_produtos(db: AsyncSession = Depends(get_db)):
    # Seu código aqui
    pass
```

---

## Exercício 4: Repository Assíncrono

Implemente Repository Pattern assíncrono:
- Interface `ProdutoRepository`
- Implementação `SQLProdutoRepository`
- Use em endpoints

**Template:**
```python
from abc import ABC, abstractmethod

class ProdutoRepository(ABC):
    @abstractmethod
    async def get_by_id(self, produto_id: int):
        pass
    
    # Adicione outros métodos

class SQLProdutoRepository(ProdutoRepository):
    def __init__(self, db: AsyncSession):
        # Seu código aqui
        pass
```

---

## Exercício 5: Eager Loading

Implemente eager loading para:
- Buscar produto com categoria
- Buscar pedido com itens e produtos
- Evitar N+1 queries

**Template:**
```python
from sqlalchemy.orm import selectinload

async def get_produto_com_categoria(db: AsyncSession, produto_id: int):
    # Seu código aqui
    pass
```

---

## Soluções

As soluções estão disponíveis em `./solucoes/`. Tente resolver antes de consultar!

