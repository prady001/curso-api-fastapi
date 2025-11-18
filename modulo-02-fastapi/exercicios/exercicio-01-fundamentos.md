# Exercícios - FastAPI Fundamentos

## Exercício 1: Primeira API

Crie uma API FastAPI com:
- Endpoint GET `/` que retorna `{"message": "Hello FastAPI"}`
- Endpoint GET `/health` que retorna status da API
- Execute e teste no navegador

**Template:**
```python
from fastapi import FastAPI

app = FastAPI()

# Seu código aqui
```

---

## Exercício 2: Path e Query Parameters

Crie endpoints que:
- GET `/users/{user_id}` - Retorna dados do usuário
- GET `/users/` - Lista usuários com paginação (skip, limit)
- GET `/users/{user_id}/posts` - Lista posts do usuário

**Template:**
```python
from fastapi import FastAPI
from typing import Optional

app = FastAPI()

# Seu código aqui
```

---

## Exercício 3: Request Body

Crie um modelo Pydantic `Usuario` e endpoint:
- POST `/users/` - Cria novo usuário
- Validação: email válido, idade >= 18

**Template:**
```python
from fastapi import FastAPI
from pydantic import BaseModel, EmailStr, Field

app = FastAPI()

class Usuario(BaseModel):
    # Seu código aqui
    pass

@app.post("/users/")
async def create_user(usuario: Usuario):
    # Seu código aqui
    pass
```

---

## Exercício 4: Dependency Injection

Crie uma dependência que:
- Valida um token de autenticação
- Retorna dados do usuário se válido
- Levanta HTTPException se inválido

**Template:**
```python
from fastapi import FastAPI, Depends, HTTPException, status

app = FastAPI()

def verificar_token(token: str):
    # Seu código aqui
    pass

@app.get("/protected/")
async def protected_route(user: dict = Depends(verificar_token)):
    # Seu código aqui
    pass
```

---

## Exercício 5: Response Models

Crie:
- Modelo `UsuarioCreate` (input)
- Modelo `UsuarioResponse` (output com campos adicionais)
- Endpoint que retorna resposta formatada

**Template:**
```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class UsuarioCreate(BaseModel):
    # Seu código aqui
    pass

class UsuarioResponse(BaseModel):
    # Seu código aqui
    pass

@app.post("/users/", response_model=UsuarioResponse)
async def create_user(usuario: UsuarioCreate):
    # Seu código aqui
    pass
```

---

## Exercício 6: Error Handling

Crie:
- Exceção customizada `ItemNotFoundError`
- Handler global para essa exceção
- Endpoint que usa a exceção

**Template:**
```python
from fastapi import FastAPI, HTTPException
from fastapi.responses import JSONResponse

app = FastAPI()

# Seu código aqui
```

---

## Soluções

As soluções estão disponíveis em `./solucoes/`. Tente resolver antes de consultar!

