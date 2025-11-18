# Projeto do Módulo 3: Sistema de E-commerce

## Objetivo

Criar um sistema completo de e-commerce com banco de dados relacional usando PostgreSQL e SQLAlchemy.

## Especificação

### Requisitos Funcionais

1. **Gestão de Produtos**
   - CRUD de produtos
   - Categorias de produtos
   - Busca e filtros
   - Controle de estoque

2. **Gestão de Clientes**
   - CRUD de clientes
   - Endereços de entrega
   - Histórico de pedidos

3. **Gestão de Pedidos**
   - Criar pedido
   - Adicionar itens ao pedido
   - Calcular total
   - Atualizar estoque

4. **Relatórios**
   - Vendas por período
   - Produtos mais vendidos
   - Clientes mais frequentes

### Modelos

#### Produto
- id, nome, descricao, preco, estoque, categoria_id

#### Categoria
- id, nome, descricao

#### Cliente
- id, nome, email, telefone, cpf

#### Endereco
- id, cliente_id, rua, cidade, estado, cep

#### Pedido
- id, cliente_id, data, total, status

#### PedidoItem
- id, pedido_id, produto_id, quantidade, preco_unitario

### Relacionamentos

- Categoria 1:N Produto
- Cliente 1:N Endereco
- Cliente 1:N Pedido
- Pedido 1:N PedidoItem
- Produto 1:N PedidoItem

## Estrutura do Projeto

```
projeto/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── database.py
│   ├── models/
│   │   ├── produto.py
│   │   ├── categoria.py
│   │   ├── cliente.py
│   │   ├── pedido.py
│   │   └── __init__.py
│   ├── schemas/
│   │   ├── produto.py
│   │   ├── pedido.py
│   │   └── __init__.py
│   ├── repositories/
│   │   ├── produto_repository.py
│   │   └── pedido_repository.py
│   └── api/
│       └── v1/
│           └── endpoints/
│               ├── produtos.py
│               └── pedidos.py
├── alembic/
│   └── versions/
├── alembic.ini
└── requirements.txt
```

## Critérios de Avaliação

- [ ] Modelos SQLAlchemy criados
- [ ] Relacionamentos configurados
- [ ] Migrations com Alembic
- [ ] Repository Pattern implementado
- [ ] Endpoints FastAPI funcionais
- [ ] Queries otimizadas
- [ ] Indexes criados
- [ ] Testes básicos

## Dicas

1. Comece pelos modelos
2. Configure relacionamentos
3. Crie migrations
4. Implemente repositories
5. Crie endpoints
6. Adicione indexes
7. Escreva testes

## Entrega

1. Código completo
2. Schema do banco (diagrama ou SQL)
3. Migrations aplicadas
4. README explicando a solução
5. Testes executando

Boa sorte! 🚀

