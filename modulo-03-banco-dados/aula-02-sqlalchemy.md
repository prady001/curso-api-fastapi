# Aula 3.2: SQLAlchemy

## Objetivos

- Entender o conceito de ORM
- Criar modelos SQLAlchemy
- Trabalhar com relacionamentos
- Fazer queries eficientes
- Gerenciar sessões e transações
- Criar migrations com Alembic

---

## 1. Introdução ao SQLAlchemy

### O que é SQLAlchemy?

SQLAlchemy é um ORM (Object-Relational Mapping) para Python que abstrai o acesso ao banco de dados.

### Vantagens

- **Abstração**: Não precisa escrever SQL manualmente
- **Type Safety**: Validação de tipos
- **Relacionamentos**: Fácil trabalhar com relacionamentos
- **Portabilidade**: Funciona com múltiplos bancos
- **Migrations**: Alembic para versionamento de schema

### Instalação

```bash
pip install sqlalchemy psycopg2-binary
# ou para async
pip install sqlalchemy asyncpg
```

---

## 2. Configuração Básica

### Engine e Session

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, declarative_base

# Criar engine
engine = create_engine(
    "postgresql://usuario:senha@localhost/minha_api",
    echo=True  # Log SQL
)

# Criar session factory
SessionLocal = sessionmaker(
    autocommit=False,
    autoflush=False,
    bind=engine
)

# Base para modelos
Base = declarative_base()

# Obter sessão
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

### Configuração com Async

```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker

# Engine assíncrono
engine = create_async_engine(
    "postgresql+asyncpg://usuario:senha@localhost/minha_api",
    echo=True
)

# Session factory assíncrono
AsyncSessionLocal = async_sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False
)

# Obter sessão assíncrona
async def get_db():
    async with AsyncSessionLocal() as session:
        yield session
```

---

## 3. Modelos (Models)

### Modelo Básico

```python
from sqlalchemy import Column, Integer, String, DateTime
from sqlalchemy.sql import func
from app.database import Base

class Usuario(Base):
    __tablename__ = "usuarios"
    
    id = Column(Integer, primary_key=True, index=True)
    nome = Column(String(100), nullable=False)
    email = Column(String(255), unique=True, nullable=False, index=True)
    idade = Column(Integer)
    criado_em = Column(DateTime(timezone=True), server_default=func.now())
    atualizado_em = Column(DateTime(timezone=True), onupdate=func.now())
```

### Tipos de Colunas

```python
from sqlalchemy import (
    Integer, BigInteger, SmallInteger,
    String, Text, Unicode,
    Float, Numeric, Decimal,
    Boolean,
    Date, DateTime, Time,
    JSON, JSONB
)

class Produto(Base):
    __tablename__ = "produtos"
    
    id = Column(Integer, primary_key=True)
    nome = Column(String(100), nullable=False)
    descricao = Column(Text)
    preco = Column(Numeric(10, 2), nullable=False)
    ativo = Column(Boolean, default=True)
    dados_extras = Column(JSON)
```

### Constraints

```python
from sqlalchemy import Column, Integer, String, CheckConstraint, UniqueConstraint

class Produto(Base):
    __tablename__ = "produtos"
    
    id = Column(Integer, primary_key=True)
    nome = Column(String(100), nullable=False)
    preco = Column(Numeric(10, 2), nullable=False)
    estoque = Column(Integer, default=0)
    
    __table_args__ = (
        CheckConstraint('preco > 0', name='check_preco_positivo'),
        CheckConstraint('estoque >= 0', name='check_estoque_positivo'),
        UniqueConstraint('nome', name='unique_nome_produto')
    )
```

---

## 4. Relacionamentos

### Relacionamento 1:N

```python
from sqlalchemy import Column, Integer, String, ForeignKey
from sqlalchemy.orm import relationship

class Usuario(Base):
    __tablename__ = "usuarios"
    
    id = Column(Integer, primary_key=True)
    nome = Column(String(100), nullable=False)
    
    # Relacionamento
    pedidos = relationship("Pedido", back_populates="usuario")

class Pedido(Base):
    __tablename__ = "pedidos"
    
    id = Column(Integer, primary_key=True)
    usuario_id = Column(Integer, ForeignKey("usuarios.id"), nullable=False)
    total = Column(Numeric(10, 2), nullable=False)
    
    # Relacionamento
    usuario = relationship("Usuario", back_populates="pedidos")
```

### Relacionamento N:N

```python
from sqlalchemy import Table, Column, Integer, ForeignKey

# Tabela intermediária
pedido_produtos = Table(
    'pedido_produtos',
    Base.metadata,
    Column('pedido_id', Integer, ForeignKey('pedidos.id'), primary_key=True),
    Column('produto_id', Integer, ForeignKey('produtos.id'), primary_key=True),
    Column('quantidade', Integer, nullable=False)
)

class Pedido(Base):
    __tablename__ = "pedidos"
    
    id = Column(Integer, primary_key=True)
    
    # Relacionamento N:N
    produtos = relationship(
        "Produto",
        secondary=pedido_produtos,
        back_populates="pedidos"
    )

class Produto(Base):
    __tablename__ = "produtos"
    
    id = Column(Integer, primary_key=True)
    
    # Relacionamento N:N
    pedidos = relationship(
        "Pedido",
        secondary=pedido_produtos,
        back_populates="produtos"
    )
```

### Relacionamento 1:1

```python
class Usuario(Base):
    __tablename__ = "usuarios"
    
    id = Column(Integer, primary_key=True)
    nome = Column(String(100), nullable=False)
    
    # Relacionamento 1:1
    perfil = relationship("Perfil", back_populates="usuario", uselist=False)

class Perfil(Base):
    __tablename__ = "perfis"
    
    id = Column(Integer, primary_key=True)
    usuario_id = Column(Integer, ForeignKey("usuarios.id"), unique=True)
    bio = Column(Text)
    
    usuario = relationship("Usuario", back_populates="perfil")
```

---

## 5. Queries

### SELECT Básico

```python
from sqlalchemy.orm import Session

# Buscar todos
usuarios = db.query(Usuario).all()

# Buscar por ID
usuario = db.query(Usuario).filter(Usuario.id == 1).first()

# Buscar um ou None
usuario = db.query(Usuario).filter(Usuario.email == "joao@example.com").first()

# Buscar ou 404
from sqlalchemy.orm import Session
from fastapi import HTTPException

usuario = db.query(Usuario).filter(Usuario.id == 1).first()
if not usuario:
    raise HTTPException(status_code=404, detail="Usuário não encontrado")
```

### Filtros

```python
# Filtro simples
usuarios = db.query(Usuario).filter(Usuario.idade > 25).all()

# Múltiplos filtros (AND)
usuarios = db.query(Usuario).filter(
    Usuario.idade > 25,
    Usuario.ativo == True
).all()

# OR
from sqlalchemy import or_

usuarios = db.query(Usuario).filter(
    or_(Usuario.idade < 18, Usuario.idade > 65)
).all()

# LIKE
usuarios = db.query(Usuario).filter(
    Usuario.nome.like("%Silva%")
).all()

# IN
usuarios = db.query(Usuario).filter(
    Usuario.id.in_([1, 2, 3])
).all()
```

### Ordenação e Paginação

```python
# Ordenação
usuarios = db.query(Usuario).order_by(Usuario.nome).all()
usuarios = db.query(Usuario).order_by(Usuario.idade.desc()).all()

# Paginação
usuarios = db.query(Usuario).offset(10).limit(20).all()

# Count
total = db.query(Usuario).count()
```

### Agregações

```python
from sqlalchemy import func

# Count
total = db.query(func.count(Usuario.id)).scalar()

# Sum, Avg, Min, Max
resultado = db.query(
    func.count(Usuario.id).label('total'),
    func.avg(Usuario.idade).label('idade_media'),
    func.min(Usuario.idade).label('idade_min'),
    func.max(Usuario.idade).label('idade_max')
).first()
```

### JOINs

```python
# INNER JOIN
resultados = db.query(Usuario, Pedido).join(Pedido).all()

# LEFT JOIN
resultados = db.query(Usuario).outerjoin(Pedido).all()

# JOIN com relacionamento
usuarios_com_pedidos = db.query(Usuario).join(Usuario.pedidos).all()

# JOIN com filtros
resultados = db.query(Usuario, Pedido).join(Pedido).filter(
    Pedido.total > 100
).all()
```

---

## 6. CRUD Operations

### Create

```python
# Criar simples
novo_usuario = Usuario(
    nome="João Silva",
    email="joao@example.com",
    idade=30
)
db.add(novo_usuario)
db.commit()
db.refresh(novo_usuario)

# Criar múltiplos
usuarios = [
    Usuario(nome="Maria", email="maria@example.com"),
    Usuario(nome="Pedro", email="pedro@example.com")
]
db.add_all(usuarios)
db.commit()
```

### Read

```python
# Buscar todos
usuarios = db.query(Usuario).all()

# Buscar por ID
usuario = db.query(Usuario).get(1)

# Buscar com filtro
usuario = db.query(Usuario).filter(Usuario.email == "joao@example.com").first()
```

### Update

```python
# Atualizar
usuario = db.query(Usuario).filter(Usuario.id == 1).first()
usuario.idade = 31
db.commit()

# Atualizar múltiplos campos
usuario = db.query(Usuario).filter(Usuario.id == 1).first()
usuario.nome = "João Santos"
usuario.email = "joao.santos@example.com"
db.commit()

# Atualizar com update()
db.query(Usuario).filter(Usuario.id == 1).update({"idade": 31})
db.commit()
```

### Delete

```python
# Deletar
usuario = db.query(Usuario).filter(Usuario.id == 1).first()
db.delete(usuario)
db.commit()

# Deletar direto
db.query(Usuario).filter(Usuario.id == 1).delete()
db.commit()
```

---

## 7. Sessões e Transações

### Gerenciamento de Sessão

```python
from sqlalchemy.orm import Session

# Context manager
with Session(engine) as session:
    usuario = Usuario(nome="Teste", email="teste@example.com")
    session.add(usuario)
    session.commit()

# Try/Finally
session = Session(engine)
try:
    usuario = Usuario(nome="Teste", email="teste@example.com")
    session.add(usuario)
    session.commit()
except Exception:
    session.rollback()
    raise
finally:
    session.close()
```

### Transações

```python
# Transação manual
session.begin()
try:
    usuario = Usuario(nome="Teste", email="teste@example.com")
    session.add(usuario)
    session.commit()
except Exception:
    session.rollback()
    raise

# Savepoints
session.begin_nested()  # Savepoint
try:
    # Operações
    session.commit()  # Confirma savepoint
except Exception:
    session.rollback()  # Volta para savepoint
```

---

## 8. Alembic (Migrations)

### Instalação

```bash
pip install alembic
```

### Inicializar Alembic

```bash
alembic init alembic
```

### Configurar alembic.ini

```ini
sqlalchemy.url = postgresql://usuario:senha@localhost/minha_api
```

### Criar Migration

```bash
# Auto-generate
alembic revision --autogenerate -m "Criar tabela usuarios"

# Manual
alembic revision -m "Adicionar campo telefone"
```

### Aplicar Migrations

```bash
# Aplicar todas
alembic upgrade head

# Aplicar próxima
alembic upgrade +1

# Reverter
alembic downgrade -1

# Ver histórico
alembic history
```

### Exemplo de Migration

```python
"""Criar tabela usuarios

Revision ID: 001
Revises: 
Create Date: 2024-01-01
"""
from alembic import op
import sqlalchemy as sa

def upgrade():
    op.create_table(
        'usuarios',
        sa.Column('id', sa.Integer(), nullable=False),
        sa.Column('nome', sa.String(100), nullable=False),
        sa.Column('email', sa.String(255), nullable=False),
        sa.PrimaryKeyConstraint('id')
    )
    op.create_index('ix_usuarios_email', 'usuarios', ['email'], unique=True)

def downgrade():
    op.drop_index('ix_usuarios_email', table_name='usuarios')
    op.drop_table('usuarios')
```

---

## 9. Queries Avançadas

### Subqueries

```python
from sqlalchemy import select

# Subquery
subquery = select(func.count(Pedido.id)).where(
    Pedido.usuario_id == Usuario.id
).label('total_pedidos')

resultados = db.query(Usuario, subquery).all()
```

### Group By

```python
resultados = db.query(
    Usuario.id,
    Usuario.nome,
    func.count(Pedido.id).label('total_pedidos'),
    func.sum(Pedido.total).label('total_gasto')
).join(Pedido).group_by(Usuario.id, Usuario.nome).all()
```

### Having

```python
resultados = db.query(
    Usuario.id,
    func.count(Pedido.id).label('total_pedidos')
).join(Pedido).group_by(Usuario.id).having(
    func.count(Pedido.id) > 5
).all()
```

### Union

```python
from sqlalchemy import union

query1 = db.query(Usuario.nome).filter(Usuario.idade < 30)
query2 = db.query(Usuario.nome).filter(Usuario.idade > 60)

resultados = db.execute(union(query1, query2)).all()
```

---

## 10. Performance

### Eager Loading

```python
from sqlalchemy.orm import joinedload, selectinload

# joinedload (JOIN)
usuarios = db.query(Usuario).options(
    joinedload(Usuario.pedidos)
).all()

# selectinload (SELECT IN)
usuarios = db.query(Usuario).options(
    selectinload(Usuario.pedidos)
).all()
```

### Lazy Loading vs Eager Loading

```python
# Lazy (padrão) - carrega quando acessa
usuario = db.query(Usuario).first()
pedidos = usuario.pedidos  # Query executada aqui

# Eager - carrega junto
usuario = db.query(Usuario).options(
    joinedload(Usuario.pedidos)
).first()
pedidos = usuario.pedidos  # Já carregado
```

### Bulk Operations

```python
# Bulk insert
db.bulk_insert_mappings(Usuario, [
    {"nome": "João", "email": "joao@example.com"},
    {"nome": "Maria", "email": "maria@example.com"}
])
db.commit()

# Bulk update
db.bulk_update_mappings(Usuario, [
    {"id": 1, "idade": 31},
    {"id": 2, "idade": 32}
])
db.commit()
```

---

## Resumo

Nesta aula você aprendeu:

- ✅ Configurar SQLAlchemy
- ✅ Criar modelos
- ✅ Trabalhar com relacionamentos
- ✅ Fazer queries
- ✅ Operações CRUD
- ✅ Gerenciar sessões e transações
- ✅ Criar migrations com Alembic
- ✅ Queries avançadas
- ✅ Otimizar performance

## Próximos Passos

1. Complete os exercícios práticos
2. Revise os conceitos
3. Avance para a Aula 3.3: SQLAlchemy Assíncrono

