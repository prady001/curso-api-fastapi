# Exercícios - PostgreSQL

## Exercício 1: Criar Schema

Crie um schema completo para um sistema de e-commerce:
- Tabela `produtos` (id, nome, preco, estoque)
- Tabela `clientes` (id, nome, email, telefone)
- Tabela `pedidos` (id, cliente_id, data, total)
- Tabela `pedido_itens` (pedido_id, produto_id, quantidade, preco)

**Template:**
```sql
-- Seu código SQL aqui
```

---

## Exercício 2: Queries

Escreva queries para:
1. Listar todos os produtos com estoque > 0
2. Buscar pedidos de um cliente específico
3. Calcular total de vendas por cliente
4. Listar produtos mais vendidos (top 10)

**Template:**
```sql
-- Query 1
-- Seu código aqui

-- Query 2
-- Seu código aqui

-- Query 3
-- Seu código aqui

-- Query 4
-- Seu código aqui
```

---

## Exercício 3: Relacionamentos

Crie relacionamentos:
1. Cliente tem muitos Pedidos (1:N)
2. Pedido tem muitos Itens (1:N)
3. Produto aparece em muitos Itens (1:N)
4. Adicione foreign keys apropriadas

**Template:**
```sql
-- Seu código aqui
```

---

## Exercício 4: Indexes

Crie indexes para otimizar:
1. Busca por email de cliente
2. Busca por data de pedido
3. Busca por produto em pedidos

**Template:**
```sql
-- Seu código aqui
```

---

## Exercício 5: Transações

Crie uma transação que:
1. Cria um pedido
2. Adiciona itens ao pedido
3. Atualiza estoque dos produtos
4. Tudo ou nada (rollback se falhar)

**Template:**
```sql
BEGIN;

-- Seu código aqui

COMMIT;
-- ou ROLLBACK em caso de erro
```

---

## Exercício 6: Views

Crie views para:
1. `pedidos_completos`: Pedidos com dados do cliente
2. `produtos_estoque_baixo`: Produtos com estoque < 10
3. `vendas_por_mes`: Total de vendas agrupado por mês

**Template:**
```sql
-- View 1
-- Seu código aqui

-- View 2
-- Seu código aqui

-- View 3
-- Seu código aqui
```

---

## Soluções

As soluções estão disponíveis em `./solucoes/`. Tente resolver antes de consultar!

