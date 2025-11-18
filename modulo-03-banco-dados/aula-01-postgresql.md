# Aula 3.1: PostgreSQL

## Objetivos

- Entender conceitos de bancos relacionais
- Dominar SQL básico e avançado
- Trabalhar com relacionamentos
- Otimizar queries com indexes
- Entender transações e ACID
- Criar stored procedures e triggers

---

## 1. Introdução ao PostgreSQL

### O que é PostgreSQL?

PostgreSQL é um sistema de gerenciamento de banco de dados relacional (RDBMS) open-source, robusto e com recursos avançados.

### Características

- **ACID Compliance**: Garante consistência de dados
- **Relacionamentos**: Suporta relacionamentos complexos
- **Extensibilidade**: Muitas extensões disponíveis
- **Performance**: Otimizado para grandes volumes
- **Open Source**: Gratuito e com comunidade ativa

### Instalação

**Windows:**
```bash
# Download do site oficial
https://www.postgresql.org/download/windows/
```

**Linux:**
```bash
sudo apt-get install postgresql postgresql-contrib
```

**Mac:**
```bash
brew install postgresql
```

### Conectar ao PostgreSQL

```bash
# Via psql
psql -U postgres -d postgres

# Via Docker
docker run --name postgres -e POSTGRES_PASSWORD=senha -p 5432:5432 -d postgres
```

---

## 2. SQL Fundamentals

### Criar Banco de Dados

```sql
-- Criar banco
CREATE DATABASE minha_api;

-- Conectar ao banco
\c minha_api

-- Listar bancos
\l

-- Deletar banco
DROP DATABASE minha_api;
```

### Criar Tabelas

```sql
-- Tabela simples
CREATE TABLE usuarios (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    idade INTEGER,
    criado_em TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Ver estrutura
\d usuarios

-- Listar tabelas
\dt
```

### Tipos de Dados

```sql
-- Numéricos
INTEGER, BIGINT, SMALLINT
DECIMAL(10, 2), NUMERIC(10, 2)
REAL, DOUBLE PRECISION

-- Texto
VARCHAR(n), CHAR(n), TEXT

-- Data/Hora
DATE, TIME, TIMESTAMP, INTERVAL

-- Boolean
BOOLEAN

-- UUID
UUID

-- JSON
JSON, JSONB
```

### Inserir Dados

```sql
-- Inserção simples
INSERT INTO usuarios (nome, email, idade)
VALUES ('João Silva', 'joao@example.com', 30);

-- Inserção múltipla
INSERT INTO usuarios (nome, email, idade)
VALUES 
    ('Maria Santos', 'maria@example.com', 25),
    ('Pedro Costa', 'pedro@example.com', 35);

-- Inserção com retorno
INSERT INTO usuarios (nome, email, idade)
VALUES ('Ana Lima', 'ana@example.com', 28)
RETURNING *;
```

### Consultar Dados

```sql
-- SELECT básico
SELECT * FROM usuarios;

-- SELECT com filtros
SELECT nome, email FROM usuarios WHERE idade > 25;

-- SELECT com ordenação
SELECT * FROM usuarios ORDER BY idade DESC;

-- SELECT com limite
SELECT * FROM usuarios LIMIT 10 OFFSET 20;

-- SELECT com DISTINCT
SELECT DISTINCT idade FROM usuarios;

-- SELECT com agregação
SELECT 
    COUNT(*) as total,
    AVG(idade) as idade_media,
    MIN(idade) as idade_min,
    MAX(idade) as idade_max
FROM usuarios;
```

### Atualizar Dados

```sql
-- Atualização simples
UPDATE usuarios 
SET idade = 31 
WHERE id = 1;

-- Atualização múltipla
UPDATE usuarios 
SET idade = idade + 1 
WHERE idade < 30;

-- Atualização com retorno
UPDATE usuarios 
SET email = 'novo@example.com'
WHERE id = 1
RETURNING *;
```

### Deletar Dados

```sql
-- Deletar específico
DELETE FROM usuarios WHERE id = 1;

-- Deletar com condições
DELETE FROM usuarios WHERE idade < 18;

-- Deletar todos (cuidado!)
DELETE FROM usuarios;

-- Deletar com retorno
DELETE FROM usuarios 
WHERE id = 1
RETURNING *;
```

---

## 3. Relacionamentos

### Relacionamento 1:N (One-to-Many)

```sql
-- Tabela de pedidos
CREATE TABLE pedidos (
    id SERIAL PRIMARY KEY,
    usuario_id INTEGER NOT NULL,
    total DECIMAL(10, 2) NOT NULL,
    data_pedido TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (usuario_id) REFERENCES usuarios(id)
);

-- Inserir pedido
INSERT INTO pedidos (usuario_id, total)
VALUES (1, 150.00);

-- Consulta com JOIN
SELECT 
    u.nome,
    p.id as pedido_id,
    p.total,
    p.data_pedido
FROM usuarios u
INNER JOIN pedidos p ON u.id = p.usuario_id;
```

### Relacionamento N:N (Many-to-Many)

```sql
-- Tabela de produtos
CREATE TABLE produtos (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    preco DECIMAL(10, 2) NOT NULL
);

-- Tabela intermediária
CREATE TABLE pedido_produtos (
    pedido_id INTEGER REFERENCES pedidos(id),
    produto_id INTEGER REFERENCES produtos(id),
    quantidade INTEGER NOT NULL,
    PRIMARY KEY (pedido_id, produto_id)
);

-- Consulta com múltiplos JOINs
SELECT 
    u.nome as usuario,
    p.id as pedido_id,
    pr.nome as produto,
    pp.quantidade
FROM usuarios u
INNER JOIN pedidos p ON u.id = p.usuario_id
INNER JOIN pedido_produtos pp ON p.id = pp.pedido_id
INNER JOIN produtos pr ON pp.produto_id = pr.id;
```

### Tipos de JOIN

```sql
-- INNER JOIN (apenas correspondências)
SELECT * FROM usuarios u
INNER JOIN pedidos p ON u.id = p.usuario_id;

-- LEFT JOIN (todos da esquerda)
SELECT * FROM usuarios u
LEFT JOIN pedidos p ON u.id = p.usuario_id;

-- RIGHT JOIN (todos da direita)
SELECT * FROM usuarios u
RIGHT JOIN pedidos p ON u.id = p.usuario_id;

-- FULL OUTER JOIN (todos)
SELECT * FROM usuarios u
FULL OUTER JOIN pedidos p ON u.id = p.usuario_id;
```

---

## 4. Indexes e Performance

### Criar Indexes

```sql
-- Index simples
CREATE INDEX idx_usuarios_email ON usuarios(email);

-- Index único
CREATE UNIQUE INDEX idx_usuarios_email_unique ON usuarios(email);

-- Index composto
CREATE INDEX idx_pedidos_usuario_data ON pedidos(usuario_id, data_pedido);

-- Index parcial
CREATE INDEX idx_usuarios_ativos ON usuarios(email) WHERE ativo = true;

-- Ver indexes
\di
```

### EXPLAIN e ANALYZE

```sql
-- Ver plano de execução
EXPLAIN SELECT * FROM usuarios WHERE email = 'joao@example.com';

-- Ver plano com estatísticas
EXPLAIN ANALYZE SELECT * FROM usuarios WHERE email = 'joao@example.com';

-- Ver plano detalhado
EXPLAIN (ANALYZE, BUFFERS, VERBOSE) 
SELECT * FROM usuarios WHERE email = 'joao@example.com';
```

### Otimizações

```sql
-- VACUUM (limpar espaço)
VACUUM usuarios;

-- ANALYZE (atualizar estatísticas)
ANALYZE usuarios;

-- REINDEX (reconstruir indexes)
REINDEX TABLE usuarios;
```

---

## 5. Transações e ACID

### Transações

```sql
-- Iniciar transação
BEGIN;

-- Operações
INSERT INTO usuarios (nome, email) VALUES ('Teste', 'teste@example.com');
UPDATE pedidos SET total = 200.00 WHERE id = 1;

-- Confirmar
COMMIT;

-- Ou cancelar
ROLLBACK;
```

### ACID Properties

- **Atomicity**: Tudo ou nada
- **Consistency**: Dados sempre consistentes
- **Isolation**: Transações isoladas
- **Durability**: Mudanças persistem

### Níveis de Isolamento

```sql
-- Ler uncommitted (menos seguro)
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;

-- Read committed (padrão)
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- Repeatable read
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

-- Serializable (mais seguro)
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

### Savepoints

```sql
BEGIN;

INSERT INTO usuarios (nome, email) VALUES ('Usuario 1', 'u1@example.com');
SAVEPOINT sp1;

INSERT INTO usuarios (nome, email) VALUES ('Usuario 2', 'u2@example.com');
SAVEPOINT sp2;

-- Voltar para savepoint
ROLLBACK TO sp1;

-- Ou confirmar tudo
COMMIT;
```

---

## 6. Constraints

### Primary Key

```sql
CREATE TABLE usuarios (
    id SERIAL PRIMARY KEY,
    -- ou
    id INTEGER,
    PRIMARY KEY (id)
);
```

### Foreign Key

```sql
CREATE TABLE pedidos (
    id SERIAL PRIMARY KEY,
    usuario_id INTEGER NOT NULL,
    FOREIGN KEY (usuario_id) REFERENCES usuarios(id)
    -- Com ações
    FOREIGN KEY (usuario_id) REFERENCES usuarios(id) ON DELETE CASCADE
);
```

### Unique

```sql
CREATE TABLE usuarios (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE,
    -- ou
    CONSTRAINT unique_email UNIQUE (email)
);
```

### Check

```sql
CREATE TABLE produtos (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    preco DECIMAL(10, 2) CHECK (preco > 0),
    estoque INTEGER CHECK (estoque >= 0)
);
```

### Not Null

```sql
CREATE TABLE usuarios (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL
);
```

---

## 7. Views

### Criar View

```sql
-- View simples
CREATE VIEW usuarios_ativos AS
SELECT id, nome, email
FROM usuarios
WHERE ativo = true;

-- Consultar view
SELECT * FROM usuarios_ativos;

-- View com JOIN
CREATE VIEW pedidos_completos AS
SELECT 
    u.nome as usuario,
    p.id as pedido_id,
    p.total,
    p.data_pedido
FROM usuarios u
INNER JOIN pedidos p ON u.id = p.usuario_id;

-- Deletar view
DROP VIEW usuarios_ativos;
```

### Materialized Views

```sql
-- View materializada (armazena dados)
CREATE MATERIALIZED VIEW estatisticas_usuarios AS
SELECT 
    COUNT(*) as total,
    AVG(idade) as idade_media
FROM usuarios;

-- Atualizar view materializada
REFRESH MATERIALIZED VIEW estatisticas_usuarios;

-- Consultar
SELECT * FROM estatisticas_usuarios;
```

---

## 8. Stored Procedures e Functions

### Funções

```sql
-- Função simples
CREATE OR REPLACE FUNCTION calcular_total(pedido_id INTEGER)
RETURNS DECIMAL AS $$
DECLARE
    total DECIMAL;
BEGIN
    SELECT SUM(preco * quantidade)
    INTO total
    FROM pedido_produtos pp
    JOIN produtos p ON pp.produto_id = p.id
    WHERE pp.pedido_id = calcular_total.pedido_id;
    
    RETURN COALESCE(total, 0);
END;
$$ LANGUAGE plpgsql;

-- Usar função
SELECT calcular_total(1);
```

### Stored Procedures

```sql
-- Procedure (PostgreSQL 11+)
CREATE OR REPLACE PROCEDURE atualizar_estoque(
    produto_id INTEGER,
    quantidade INTEGER
)
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE produtos
    SET estoque = estoque - quantidade
    WHERE id = produto_id;
    
    IF NOT FOUND THEN
        RAISE EXCEPTION 'Produto não encontrado';
    END IF;
END;
$$;

-- Chamar procedure
CALL atualizar_estoque(1, 5);
```

---

## 9. Triggers

### Criar Trigger

```sql
-- Função para trigger
CREATE OR REPLACE FUNCTION atualizar_timestamp()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Criar trigger
CREATE TRIGGER atualizar_updated_at
BEFORE UPDATE ON usuarios
FOR EACH ROW
EXECUTE FUNCTION atualizar_timestamp();
```

### Trigger de Auditoria

```sql
-- Tabela de auditoria
CREATE TABLE usuarios_audit (
    id SERIAL PRIMARY KEY,
    usuario_id INTEGER,
    acao VARCHAR(10),
    dados_antigos JSONB,
    dados_novos JSONB,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Função de auditoria
CREATE OR REPLACE FUNCTION auditar_usuarios()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO usuarios_audit (usuario_id, acao, dados_novos)
        VALUES (NEW.id, 'INSERT', row_to_json(NEW));
        RETURN NEW;
    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO usuarios_audit (usuario_id, acao, dados_antigos, dados_novos)
        VALUES (NEW.id, 'UPDATE', row_to_json(OLD), row_to_json(NEW));
        RETURN NEW;
    ELSIF TG_OP = 'DELETE' THEN
        INSERT INTO usuarios_audit (usuario_id, acao, dados_antigos)
        VALUES (OLD.id, 'DELETE', row_to_json(OLD));
        RETURN OLD;
    END IF;
END;
$$ LANGUAGE plpgsql;

-- Criar trigger
CREATE TRIGGER trigger_auditoria_usuarios
AFTER INSERT OR UPDATE OR DELETE ON usuarios
FOR EACH ROW
EXECUTE FUNCTION auditar_usuarios();
```

---

## 10. Backup e Restore

### Backup

```bash
# Backup completo
pg_dump -U postgres minha_api > backup.sql

# Backup apenas schema
pg_dump -U postgres -s minha_api > schema.sql

# Backup apenas dados
pg_dump -U postgres -a minha_api > dados.sql

# Backup customizado
pg_dump -U postgres -Fc minha_api > backup.dump
```

### Restore

```bash
# Restore de SQL
psql -U postgres minha_api < backup.sql

# Restore de dump customizado
pg_restore -U postgres -d minha_api backup.dump
```

---

## Resumo

Nesta aula você aprendeu:

- ✅ Conceitos de PostgreSQL
- ✅ SQL fundamentals (CRUD)
- ✅ Relacionamentos (1:N, N:N)
- ✅ Indexes e otimização
- ✅ Transações e ACID
- ✅ Constraints
- ✅ Views
- ✅ Stored procedures e functions
- ✅ Triggers
- ✅ Backup e restore

## Próximos Passos

1. Complete os exercícios práticos
2. Revise os conceitos
3. Avance para a Aula 3.2: SQLAlchemy

