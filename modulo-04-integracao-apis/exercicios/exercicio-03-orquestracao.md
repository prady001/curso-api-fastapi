# Exercícios - Orquestração

## Exercício 1: Orquestrador Básico

Implemente um orquestrador que:
- Executa 3 etapas sequenciais
- Passa resultado de uma etapa para a próxima
- Trata erros básicos

**Template:**
```python
import httpx

class OrquestradorBasico:
    def __init__(self, base_url: str, token: str):
        # Seu código aqui
        pass
    
    async def executar_fluxo(self, dados: dict):
        # Seu código aqui
        pass
```

---

## Exercício 2: Gerenciamento de Estado

Implemente orquestrador que:
- Salva estado após cada etapa
- Permite retomar execução
- Persiste no banco de dados

**Template:**
```python
from dataclasses import dataclass
from sqlalchemy.ext.asyncio import AsyncSession

@dataclass
class EstadoOrquestracao:
    id: str
    id_etapa1: str = None
    id_etapa2: str = None
    # Adicione outros campos

class OrquestradorComEstado:
    def __init__(self, db: AsyncSession):
        # Seu código aqui
        pass
    
    async def salvar_estado(self, estado: EstadoOrquestracao):
        # Seu código aqui
        pass
```

---

## Exercício 3: Retry e Rollback

Implemente orquestrador que:
- Faz retry em cada etapa
- Implementa rollback se falhar
- Cancela etapas anteriores em caso de erro

**Template:**
```python
class OrquestradorComRollback:
    async def executar_fluxo(self, dados: dict):
        # Seu código aqui
        pass
    
    async def rollback(self, estado: EstadoOrquestracao):
        # Seu código aqui
        pass
```

---

## Exercício 4: Idempotência

Implemente sistema de idempotência:
- Gera chave de idempotência
- Verifica se já foi executado
- Retorna resultado anterior se existir

**Template:**
```python
import hashlib
import json

class OrquestradorIdempotente:
    def gerar_idempotency_key(self, dados: dict) -> str:
        # Seu código aqui
        pass
    
    async def executar_fluxo(self, dados: dict):
        # Seu código aqui
        pass
```

---

## Exercício 5: Circuit Breaker

Implemente circuit breaker que:
- Abre após N falhas
- Fecha após timeout
- Testa em half-open

**Template:**
```python
from enum import Enum
from datetime import datetime, timedelta

class CircuitBreaker:
    def __init__(self, failure_threshold: int = 5, timeout: int = 60):
        # Seu código aqui
        pass
    
    def call(self, func, *args, **kwargs):
        # Seu código aqui
        pass
```

---

## Soluções

As soluções estão disponíveis em `./solucoes/`. Tente resolver antes de consultar!

