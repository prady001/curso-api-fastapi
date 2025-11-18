# Checkpoint - Módulo 2: FastAPI e APIs REST

## Avaliação de Conhecimento

Responda as seguintes questões para avaliar seu progresso:

### 1. FastAPI Básico (20 pontos)

**Questão:** Crie um endpoint GET `/items/{item_id}` que retorna um item. Se não existir, retorne 404.

```python
# Seu código aqui
```

---

### 2. Request Body (20 pontos)

**Questão:** Crie um modelo Pydantic e endpoint POST que valida dados de um produto (nome, preço > 0, categoria).

```python
# Seu código aqui
```

---

### 3. Dependency Injection (20 pontos)

**Questão:** Crie uma dependência que valida um header `X-API-Key` e protege um endpoint.

```python
# Seu código aqui
```

---

### 4. APIRouter (20 pontos)

**Questão:** Organize endpoints em um router e inclua no app principal.

```python
# Seu código aqui
```

---

### 5. Testing (20 pontos)

**Questão:** Escreva um teste para o endpoint POST `/items/`.

```python
# Seu código aqui
```

---

## Auto-avaliação

Marque o que você consegue fazer:

- [ ] Crio endpoints FastAPI
- [ ] Uso Pydantic para validação
- [ ] Aplico Dependency Injection
- [ ] Organizo código com APIRouter
- [ ] Escrevo testes com TestClient
- [ ] Implemento Repository Pattern
- [ ] Crio Service Layer
- [ ] Aplico Clean Architecture

## Próximos Passos

Se você marcou **6 ou mais** itens:
- ✅ Você está pronto para o Módulo 3!
- Avance para Banco de Dados

Se você marcou **menos de 6** itens:
- ⚠️ Revise os conceitos que faltam
- Complete os exercícios pendentes
- Consulte as soluções se necessário

## Recursos para Revisão

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/)
- [Pydantic Documentation](https://docs.pydantic.dev/)

