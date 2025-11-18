# Exercícios - HTTP e REST APIs

## Exercício 1: Requisições HTTP

Implemente funções que fazem:
1. GET para buscar dados
2. POST para criar recurso
3. PUT para atualizar
4. DELETE para deletar

Use a biblioteca `requests`.

**Template:**
```python
import requests

def buscar_dados(url: str, token: str):
    # Seu código aqui
    pass

def criar_recurso(url: str, dados: dict, token: str):
    # Seu código aqui
    pass
```

---

## Exercício 2: Retry Logic

Implemente uma função com retry logic que:
- Tenta até 3 vezes
- Usa exponential backoff
- Retry apenas para erros 5xx e 429

**Template:**
```python
import requests
import time

def fazer_requisicao_com_retry(url: str, max_tentativas: int = 3):
    # Seu código aqui
    pass
```

---

## Exercício 3: Error Handling

Crie um sistema de tratamento de erros que:
- Trata diferentes tipos de erro HTTP
- Retorna mensagens apropriadas
- Loga erros

**Template:**
```python
import requests
import logging

logger = logging.getLogger(__name__)

def fazer_requisicao_segura(url: str):
    # Seu código aqui
    pass
```

---

## Exercício 4: Rate Limiting

Implemente um rate limiter que:
- Limita a X requisições por minuto
- Espera automaticamente quando necessário
- Respeita headers de rate limit do servidor

**Template:**
```python
import time
from collections import deque

class RateLimiter:
    def __init__(self, max_requests: int, time_window: int):
        # Seu código aqui
        pass
    
    def wait_if_needed(self):
        # Seu código aqui
        pass
```

---

## Exercício 5: Autenticação

Implemente funções de autenticação:
1. Basic Auth
2. Bearer Token
3. API Key (header e query param)

**Template:**
```python
import base64

def criar_basic_auth(username: str, password: str) -> str:
    # Seu código aqui
    pass

def fazer_requisicao_com_token(url: str, token: str):
    # Seu código aqui
    pass
```

---

## Soluções

As soluções estão disponíveis em `./solucoes/`. Tente resolver antes de consultar!

