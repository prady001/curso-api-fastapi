# Aula 3.3: SQLAlchemy Assíncrono

## Objetivos

- Entender diferenças entre sync e async
- Configurar SQLAlchemy assíncrono
- Criar modelos assíncronos
- Fazer queries assíncronas
- Gerenciar sessões assíncronas
- Integrar com FastAPI

---

## 1. Por que SQLAlchemy Assíncrono?

### Vantagens

- **Performance**: Não bloqueia event loop
- **Escalabilidade**: Melhor para I/O-bound operations
- **Consistência**: Mesma abordagem async em toda aplicação
- **FastAPI**: Integração nativa com FastAPI async

### Quando Usar

- ✅ Aplicações FastAPI async
- ✅ Múltiplas operações I/O simultâneas
- ✅ APIs de alta concorrência
- ❌ Operações CPU-bound (use sync)

---

## 2. Configuração

### Instalação

```bash
pip install sqlalchemy[asyncio] asyncpg
```

### Engine Assíncrono

```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker

# Engine assíncrono
engine = create_async_engine(
    "postgresql+asyncpg://usuario:senha@localhost/minha_api",
    echo=True,
    future=True
)

# Session factory
AsyncSessionLocal = async_sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False
)
```

### Base Assíncrona

```python
from sqlalchemy.ext.asyncio import AsyncAttrs
from sqlalchemy.orm import DeclarativeBase

class Base(AsyncAttrs, DeclarativeBase):
    pass
```

### Dependency para FastAPI

```python
from fastapi import Depends
from sqlalchemy.ext.asyncio import AsyncSession

async def get_db() -> AsyncSession:
    async with AsyncSessionLocal() as session:
        try:
            yield session
        finally:
            await session.close()
```

---

## 3. Modelos Assíncronos

### Modelo Básico

```python
from sqlalchemy import Column, Integer, String
from app.database import Base

class Usuario(Base):
    __tablename__ = "usuarios"
    
    id = Column(Integer, primary_key=True, index=True)
    nome = Column(String(100), nullable=False)
    email = Column(String(255), unique=True, nullable=False)
```

### Relacionamentos

```python
from sqlalchemy.orm import relationship

class Usuario(Base):
    __tablename__ = "usuarios"
    
    id = Column(Integer, primary_key=True)
    nome = Column(String(100), nullable=False)
    
    # Relacionamento assíncrono
    pedidos = relationship("Pedido", back_populates="usuario")

class Pedido(Base):
    __tablename__ = "pedidos"
    
    id = Column(Integer, primary_key=True)
    usuario_id = Column(Integer, ForeignKey("usuarios.id"))
    total = Column(Numeric(10, 2), nullable=False)
    
    usuario = relationship("Usuario", back_populates="pedidos")
```

---

## 4. Queries Assíncronas

### SELECT

```python
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

# Buscar todos
async def get_usuarios(db: AsyncSession):
    result = await db.execute(select(Usuario))
    return result.scalars().all()

# Buscar por ID
async def get_usuario(db: AsyncSession, usuario_id: int):
    result = await db.execute(
        select(Usuario).where(Usuario.id == usuario_id)
    )
    return result.scalar_one_or_none()

# Buscar primeiro
async def get_usuario_by_email(db: AsyncSession, email: str):
    result = await db.execute(
        select(Usuario).where(Usuario.email == email)
    )
    return result.scalar_one_or_none()
```

### Filtros

```python
# Filtro simples
async def get_usuarios_ativos(db: AsyncSession):
    result = await db.execute(
        select(Usuario).where(Usuario.ativo == True)
    )
    return result.scalars().all()

# Múltiplos filtros
async def get_usuarios_filtrados(db: AsyncSession, idade_min: int):
    result = await db.execute(
        select(Usuario).where(
            Usuario.idade >= idade_min,
            Usuario.ativo == True
        )
    )
    return result.scalars().all()
```

### JOINs

```python
# JOIN simples
async def get_usuarios_com_pedidos(db: AsyncSession):
    result = await db.execute(
        select(Usuario)
        .join(Pedido)
        .where(Pedido.total > 100)
    )
    return result.scalars().all()

# JOIN com relacionamento
async def get_usuario_com_pedidos(db: AsyncSession, usuario_id: int):
    result = await db.execute(
        select(Usuario)
        .where(Usuario.id == usuario_id)
        .options(selectinload(Usuario.pedidos))
    )
    return result.scalar_one_or_none()
```

---

## 5. CRUD Assíncrono

### Create

```python
async def create_usuario(db: AsyncSession, usuario_data: dict):
    usuario = Usuario(**usuario_data)
    db.add(usuario)
    await db.commit()
    await db.refresh(usuario)
    return usuario

# Múltiplos
async def create_usuarios(db: AsyncSession, usuarios_data: list):
    usuarios = [Usuario(**data) for data in usuarios_data]
    db.add_all(usuarios)
    await db.commit()
    return usuarios
```

### Read

```python
async def get_usuario(db: AsyncSession, usuario_id: int):
    result = await db.execute(
        select(Usuario).where(Usuario.id == usuario_id)
    )
    return result.scalar_one_or_none()

async def get_usuarios(db: AsyncSession, skip: int = 0, limit: int = 10):
    result = await db.execute(
        select(Usuario).offset(skip).limit(limit)
    )
    return result.scalars().all()
```

### Update

```python
async def update_usuario(
    db: AsyncSession,
    usuario_id: int,
    usuario_data: dict
):
    result = await db.execute(
        select(Usuario).where(Usuario.id == usuario_id)
    )
    usuario = result.scalar_one_or_none()
    
    if not usuario:
        return None
    
    for key, value in usuario_data.items():
        setattr(usuario, key, value)
    
    await db.commit()
    await db.refresh(usuario)
    return usuario
```

### Delete

```python
async def delete_usuario(db: AsyncSession, usuario_id: int):
    result = await db.execute(
        select(Usuario).where(Usuario.id == usuario_id)
    )
    usuario = result.scalar_one_or_none()
    
    if not usuario:
        return False
    
    await db.delete(usuario)
    await db.commit()
    return True
```

---

## 6. Sessões Assíncronas

### Context Manager

```python
async def exemplo_context_manager():
    async with AsyncSessionLocal() as session:
        usuario = Usuario(nome="Teste", email="teste@example.com")
        session.add(usuario)
        await session.commit()
        await session.refresh(usuario)
        return usuario
```

### Transações

```python
async def exemplo_transacao():
    async with AsyncSessionLocal() as session:
        async with session.begin():
            usuario = Usuario(nome="Teste", email="teste@example.com")
            session.add(usuario)
            # Commit automático ao sair do context
```

### Rollback

```python
async def exemplo_com_rollback():
    async with AsyncSessionLocal() as session:
        try:
            usuario = Usuario(nome="Teste", email="teste@example.com")
            session.add(usuario)
            await session.commit()
        except Exception:
            await session.rollback()
            raise
```

---

## 7. Integração com FastAPI

### Endpoint com Database

```python
from fastapi import FastAPI, Depends
from sqlalchemy.ext.asyncio import AsyncSession
from app.database import get_db
from app.models import Usuario
from app.schemas import UsuarioCreate, UsuarioResponse

app = FastAPI()

@app.post("/usuarios/", response_model=UsuarioResponse)
async def create_usuario(
    usuario_data: UsuarioCreate,
    db: AsyncSession = Depends(get_db)
):
    usuario = Usuario(**usuario_data.dict())
    db.add(usuario)
    await db.commit()
    await db.refresh(usuario)
    return usuario

@app.get("/usuarios/{usuario_id}", response_model=UsuarioResponse)
async def get_usuario(
    usuario_id: int,
    db: AsyncSession = Depends(get_db)
):
    from sqlalchemy import select
    
    result = await db.execute(
        select(Usuario).where(Usuario.id == usuario_id)
    )
    usuario = result.scalar_one_or_none()
    
    if not usuario:
        from fastapi import HTTPException
        raise HTTPException(status_code=404, detail="Usuário não encontrado")
    
    return usuario
```

### Repository Pattern Assíncrono

```python
from abc import ABC, abstractmethod
from typing import List, Optional
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select

class UsuarioRepository(ABC):
    @abstractmethod
    async def get_by_id(self, usuario_id: int) -> Optional[Usuario]:
        pass
    
    @abstractmethod
    async def get_all(self, skip: int, limit: int) -> List[Usuario]:
        pass
    
    @abstractmethod
    async def create(self, usuario: Usuario) -> Usuario:
        pass

class SQLUsuarioRepository(UsuarioRepository):
    def __init__(self, db: AsyncSession):
        self.db = db
    
    async def get_by_id(self, usuario_id: int) -> Optional[Usuario]:
        result = await self.db.execute(
            select(Usuario).where(Usuario.id == usuario_id)
        )
        return result.scalar_one_or_none()
    
    async def get_all(self, skip: int, limit: int) -> List[Usuario]:
        result = await self.db.execute(
            select(Usuario).offset(skip).limit(limit)
        )
        return result.scalars().all()
    
    async def create(self, usuario: Usuario) -> Usuario:
        self.db.add(usuario)
        await self.db.commit()
        await self.db.refresh(usuario)
        return usuario

# Dependency
def get_repository(db: AsyncSession = Depends(get_db)) -> UsuarioRepository:
    return SQLUsuarioRepository(db)
```

---

## 8. Eager Loading Assíncrono

### selectinload

```python
from sqlalchemy.orm import selectinload

async def get_usuario_com_pedidos(db: AsyncSession, usuario_id: int):
    result = await db.execute(
        select(Usuario)
        .where(Usuario.id == usuario_id)
        .options(selectinload(Usuario.pedidos))
    )
    return result.scalar_one_or_none()
```

### joinedload

```python
from sqlalchemy.orm import joinedload

async def get_usuarios_com_pedidos(db: AsyncSession):
    result = await db.execute(
        select(Usuario)
        .options(joinedload(Usuario.pedidos))
    )
    return result.unique().scalars().all()
```

---

## 9. Migrations Assíncronas

### Configurar Alembic para Async

**alembic/env.py:**
```python
from sqlalchemy.ext.asyncio import AsyncEngine
from sqlalchemy.engine import Connection

def run_migrations_online():
    connectable = AsyncEngine(
        engine_from_config(
            config.get_section(config.config_ini_section),
            prefix="sqlalchemy.",
            poolclass=pool.NullPool,
            future=True,
        )
    )

    async with connectable.connect() as connection:
        await connection.run_sync(do_run_migrations)
    
    await connectable.dispose()
```

### Criar Migration

```bash
alembic revision --autogenerate -m "Criar tabela usuarios"
```

---

## 10. Performance e Boas Práticas

### Connection Pooling

```python
engine = create_async_engine(
    "postgresql+asyncpg://...",
    pool_size=20,
    max_overflow=10,
    pool_pre_ping=True  # Verifica conexões antes de usar
)
```

### Batch Operations

```python
async def create_usuarios_batch(db: AsyncSession, usuarios_data: list):
    usuarios = [Usuario(**data) for data in usuarios_data]
    db.add_all(usuarios)
    await db.commit()
    return usuarios
```

### Evitar N+1 Queries

```python
# ❌ Ruim - N+1 queries
usuarios = await db.execute(select(Usuario))
for usuario in usuarios.scalars():
    pedidos = await db.execute(
        select(Pedido).where(Pedido.usuario_id == usuario.id)
    )

# ✅ Bom - 2 queries
usuarios = await db.execute(
    select(Usuario).options(selectinload(Usuario.pedidos))
)
```

---

## Resumo

Nesta aula você aprendeu:

- ✅ Configurar SQLAlchemy assíncrono
- ✅ Criar modelos assíncronos
- ✅ Fazer queries assíncronas
- ✅ Operações CRUD assíncronas
- ✅ Gerenciar sessões assíncronas
- ✅ Integrar com FastAPI
- ✅ Repository Pattern assíncrono
- ✅ Eager loading
- ✅ Migrations assíncronas
- ✅ Boas práticas de performance

## Próximos Passos

1. Complete os exercícios práticos
2. Implemente o projeto do módulo
3. Revise os conceitos
4. Avance para o Módulo 4: Integração com APIs

