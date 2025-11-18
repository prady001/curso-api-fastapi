# Exercícios - httpx

## Exercício 1: Requisições Assíncronas

Implemente funções assíncronas que:
1. Buscam múltiplos usuários em paralelo
2. Criam recursos
3. Fazem requisições com timeout

**Template:**
```python
import httpx
import asyncio

async def buscar_usuarios(user_ids: list[int]):
    # Seu código aqui
    pass

async def criar_usuario(user_data: dict):
    # Seu código aqui
    pass
```

---

## Exercício 2: Cliente Reutilizável

Crie uma classe `APIClient` que:
- Gerencia conexão httpx
- Tem métodos para GET, POST, PUT, DELETE
- Trata erros automaticamente
- Suporta context manager

**Template:**
```python
import httpx

class APIClient:
    def __init__(self, base_url: str, token: str):
        # Seu código aqui
        pass
    
    async def get(self, endpoint: str):
        # Seu código aqui
        pass
    
    async def __aenter__(self):
        # Seu código aqui
        pass
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        # Seu código aqui
        pass
```

---

## Exercício 3: Retry Assíncrono

Implemente retry logic assíncrono:
- Retry com exponential backoff
- Trata diferentes tipos de erro
- Limita número de tentativas

**Template:**
```python
import asyncio
import httpx

async def fazer_requisicao_com_retry(
    url: str,
    max_tentativas: int = 3
):
    # Seu código aqui
    pass
```

---

## Exercício 4: Requisições Concorrentes

Implemente função que:
- Faz múltiplas requisições em paralelo
- Limita concorrência (semáforo)
- Trata erros individuais

**Template:**
```python
import asyncio
from asyncio import Semaphore
import httpx

async def buscar_multiplos_com_limite(
    urls: list[str],
    max_concurrent: int = 5
):
    # Seu código aqui
    pass
```

---

## Exercício 5: Streaming

Implemente função que:
- Baixa arquivo grande via stream
- Mostra progresso
- Salva em chunks

**Template:**
```python
import httpx

async def baixar_arquivo(url: str, destino: str):
    # Seu código aqui
    pass
```

---

## Soluções

As soluções estão disponíveis em `./solucoes/`. Tente resolver antes de consultar!

