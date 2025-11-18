# Exercícios - Segurança de APIs

## Exercício 1: CORS

Configure CORS para:
1. Permitir apenas domínios específicos
2. Permitir métodos necessários
3. Configurar headers permitidos

**Template:**
```python
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    # Seu código aqui
)
```

---

## Exercício 2: Rate Limiting

Implemente rate limiting que:
1. Limita requisições por IP
2. Diferencia usuários autenticados
3. Retorna 429 quando excedido

**Template:**
```python
from collections import defaultdict
from datetime import datetime, timedelta

class RateLimiter:
    def __init__(self, max_requests: int, window: int):
        # Seu código aqui
        pass
    
    def check_limit(self, identifier: str) -> bool:
        # Seu código aqui
        pass
```

---

## Exercício 3: Validação de Inputs

Crie validações que:
1. Validam formato de email
2. Validam força de senha
3. Sanitizam inputs

**Template:**
```python
from pydantic import BaseModel, validator
import re

class UsuarioCreate(BaseModel):
    email: str
    password: str
    
    @validator('email')
    def validate_email(cls, v):
        # Seu código aqui
        pass
    
    @validator('password')
    def validate_password(cls, v):
        # Seu código aqui
        pass
```

---

## Exercício 4: Security Headers

Adicione middleware que:
1. Adiciona security headers
2. Configura CSP
3. Adiciona HSTS

**Template:**
```python
@app.middleware("http")
async def add_security_headers(request: Request, call_next):
    # Seu código aqui
    pass
```

---

## Exercício 5: CSRF Protection

Implemente:
1. Geração de CSRF token
2. Validação em formulários
3. Double submit cookie

**Template:**
```python
import secrets

def generate_csrf_token() -> str:
    # Seu código aqui
    pass

@app.post("/submit")
async def submit_form(csrf_token: str = Form(...)):
    # Seu código aqui
    pass
```

---

## Soluções

As soluções estão disponíveis em `./solucoes/`. Tente resolver antes de consultar!

