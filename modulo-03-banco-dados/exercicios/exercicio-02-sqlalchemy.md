# Exercícios - SQLAlchemy

## Exercício 1: Modelos

Crie modelos SQLAlchemy para:
- `Produto` (id, nome, preco, estoque, categoria_id)
- `Categoria` (id, nome, descricao)
- Relacionamento: Categoria tem muitos Produtos

**Template:**
```python
from sqlalchemy import Column, Integer, String, Numeric, ForeignKey
from sqlalchemy.orm import relationship
from app.database import Base

class Categoria(Base):
    __tablename__ = "categorias"
    
    # Seu código aqui
    pass

class Produto(Base):
    __tablename__ = "produtos"
    
    # Seu código aqui
    pass
```

---

## Exercício 2: Queries

Implemente funções que:
1. Buscam todos os produtos de uma categoria
2. Buscam produtos com estoque baixo (< 10)
3. Calculam total de produtos por categoria
4. Buscam produto mais caro

**Template:**
```python
from sqlalchemy.orm import Session
from sqlalchemy import func

def get_produtos_por_categoria(db: Session, categoria_id: int):
    # Seu código aqui
    pass

def get_produtos_estoque_baixo(db: Session):
    # Seu código aqui
    pass

def get_total_por_categoria(db: Session):
    # Seu código aqui
    pass

def get_produto_mais_caro(db: Session):
    # Seu código aqui
    pass
```

---

## Exercício 3: CRUD

Implemente operações CRUD completas:
- Create: Criar produto
- Read: Buscar produto por ID
- Update: Atualizar produto
- Delete: Deletar produto

**Template:**
```python
from sqlalchemy.orm import Session

def create_produto(db: Session, produto_data: dict):
    # Seu código aqui
    pass

def get_produto(db: Session, produto_id: int):
    # Seu código aqui
    pass

def update_produto(db: Session, produto_id: int, produto_data: dict):
    # Seu código aqui
    pass

def delete_produto(db: Session, produto_id: int):
    # Seu código aqui
    pass
```

---

## Exercício 4: Relacionamentos

Crie modelos com relacionamento N:N:
- `Pedido` e `Produto` através de `PedidoItem`
- Implemente queries que buscam pedidos com produtos

**Template:**
```python
from sqlalchemy import Table, Column, Integer, ForeignKey

# Tabela intermediária
pedido_produtos = Table(
    'pedido_produtos',
    Base.metadata,
    # Seu código aqui
)

class Pedido(Base):
    __tablename__ = "pedidos"
    
    # Seu código aqui
    pass
```

---

## Exercício 5: Migrations

Crie migrations para:
1. Criar tabela produtos
2. Adicionar campo `desconto` à tabela produtos
3. Criar index em `nome` de produtos

**Template:**
```python
# Migration 1
def upgrade():
    # Seu código aqui
    pass

# Migration 2
def upgrade():
    # Seu código aqui
    pass
```

---

## Soluções

As soluções estão disponíveis em `./solucoes/`. Tente resolver antes de consultar!

