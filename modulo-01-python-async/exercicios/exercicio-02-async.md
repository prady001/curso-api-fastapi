# Exercícios - Programação Assíncrona

## Exercício 1: Função Assíncrona Básica

Crie uma função assíncrona `buscar_dados` que:
- Simula busca de dados (await asyncio.sleep)
- Retorna um dicionário com dados
- Use type hints

**Template:**
```python
import asyncio
from typing import Dict

async def buscar_dados(id: int) -> Dict[str, any]:
    # Seu código aqui
    pass
```

---

## Exercício 2: Múltiplas Tarefas

Crie uma função que busca dados de múltiplos usuários em paralelo:
- Recebe lista de IDs
- Busca cada usuário em paralelo
- Retorna lista de resultados

**Template:**
```python
async def buscar_usuarios(ids: List[int]) -> List[Dict]:
    # Seu código aqui
    pass
```

---

## Exercício 3: Context Manager Assíncrono

Crie um context manager assíncrono `GerenciarSessao` que:
- Simula abertura de sessão
- Fecha sessão automaticamente
- Trata exceções

**Template:**
```python
class GerenciarSessao:
    async def __aenter__(self):
        # Seu código aqui
        pass
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        # Seu código aqui
        pass
```

---

## Exercício 4: Semáforo

Crie um sistema que:
- Faz 10 requisições HTTP simuladas
- Limita a 3 requisições concorrentes
- Usa Semaphore

**Template:**
```python
async def fazer_requisicao(semaphore, id):
    # Seu código aqui
    pass

async def main():
    # Seu código aqui
    pass
```

---

## Exercício 5: Async Generator

Crie um async generator que:
- Lê um arquivo linha por linha de forma assíncrona
- Processa cada linha
- Yields resultado processado

**Template:**
```python
async def ler_arquivo_async(nome_arquivo: str):
    # Seu código aqui
    pass
```

---

## Exercício 6: Tratamento de Erros

Crie uma função que:
- Executa múltiplas tarefas
- Trata erros individualmente
- Retorna resultados e erros

**Template:**
```python
async def executar_tarefas_com_erro(tarefas):
    # Seu código aqui
    pass
```

---

## Soluções

As soluções estão disponíveis em `./solucoes/`. Tente resolver antes de consultar!

