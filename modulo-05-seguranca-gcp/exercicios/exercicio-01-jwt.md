# Exercícios - Autenticação JWT

## Exercício 1: Password Hashing

Implemente funções de:
1. Hash de senha
2. Verificação de senha
3. Integração com modelo de usuário

**Template:**
```python
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def hash_password(password: str) -> str:
    # Seu código aqui
    pass

def verify_password(plain_password: str, hashed_password: str) -> bool:
    # Seu código aqui
    pass
```

---

## Exercício 2: Criar e Validar JWT

Implemente:
1. Função para criar token JWT
2. Função para validar token
3. Tratamento de erros

**Template:**
```python
from jose import jwt, JWTError
from datetime import datetime, timedelta

SECRET_KEY = "sua-chave-secreta"
ALGORITHM = "HS256"

def create_access_token(data: dict, expires_delta: timedelta = None) -> str:
    # Seu código aqui
    pass

def decode_token(token: str) -> dict:
    # Seu código aqui
    pass
```

---

## Exercício 3: OAuth2 com FastAPI

Crie:
1. Endpoint de login
2. Dependency para validar token
3. Endpoint protegido

**Template:**
```python
from fastapi import FastAPI, Depends, HTTPException
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm

app = FastAPI()
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="auth/token")

@app.post("/auth/token")
async def login(form_data: OAuth2PasswordRequestForm = Depends()):
    # Seu código aqui
    pass

async def get_current_user(token: str = Depends(oauth2_scheme)):
    # Seu código aqui
    pass
```

---

## Exercício 4: Token Refresh

Implemente:
1. Criar refresh token
2. Endpoint de refresh
3. Rotação de tokens

**Template:**
```python
def create_refresh_token(data: dict) -> str:
    # Seu código aqui
    pass

@app.post("/auth/refresh")
async def refresh_token(refresh_token: str):
    # Seu código aqui
    pass
```

---

## Exercício 5: Roles e Permissões

Implemente:
1. Sistema de roles
2. Dependency para verificar roles
3. Endpoints com diferentes níveis de acesso

**Template:**
```python
from enum import Enum

class Role(str, Enum):
    ADMIN = "admin"
    USER = "user"

def require_role(*required_roles: Role):
    # Seu código aqui
    pass
```

---

## Soluções

As soluções estão disponíveis em `./solucoes/`. Tente resolver antes de consultar!

