# Exercícios - Python Intermediário-Avançado

## Exercício 1: Type Hints

Crie uma função `calcular_estatisticas` que:
- Recebe uma lista de números (int ou float)
- Retorna um dicionário com: soma, média, máximo, mínimo
- Use type hints completos

**Template:**
```python
from typing import List, Union, Dict

def calcular_estatisticas(numeros: List[Union[int, float]]) -> Dict[str, Union[int, float]]:
    # Seu código aqui
    pass
```

---

## Exercício 2: Decorator

Crie um decorator `validar_positivo` que:
- Valida se todos os argumentos numéricos são positivos
- Levanta `ValueError` se algum for negativo ou zero
- Loga a execução da função

**Template:**
```python
from functools import wraps

def validar_positivo(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        # Seu código aqui
        pass
    return wrapper

@validar_positivo
def dividir(a: float, b: float) -> float:
    return a / b
```

---

## Exercício 3: Context Manager

Crie um context manager `GerenciarConexao` que:
- Simula conexão com banco de dados
- Abre conexão no `__enter__`
- Fecha conexão no `__exit__`
- Trata exceções adequadamente

**Template:**
```python
class GerenciarConexao:
    def __init__(self, host: str, port: int):
        # Seu código aqui
        pass
    
    def __enter__(self):
        # Seu código aqui
        pass
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        # Seu código aqui
        pass
```

---

## Exercício 4: Generator

Crie um generator `ler_arquivo_linha_por_linha` que:
- Recebe nome de arquivo
- Lê arquivo linha por linha (lazy)
- Yields cada linha processada (strip, uppercase)

**Template:**
```python
def ler_arquivo_linha_por_linha(nome_arquivo: str):
    # Seu código aqui
    pass
```

---

## Exercício 5: Pydantic

Crie um modelo Pydantic `Proposta` que:
- Valida dados de uma proposta
- Campos: tipo (str), valor (float > 0), prazo (int entre 1-60)
- Validação customizada: tipo deve ser "FGTS" ou "CREDITO"

**Template:**
```python
from pydantic import BaseModel, Field, validator

class Proposta(BaseModel):
    # Seu código aqui
    pass
```

---

## Exercício 6: Exception Handling

Crie um sistema de tratamento de erros com:
- Exceção customizada `ErroValidacao`
- Exceção customizada `ErroAPI` com status_code
- Função que trata diferentes tipos de erro

**Template:**
```python
class ErroValidacao(Exception):
    pass

class ErroAPI(Exception):
    def __init__(self, mensagem: str, status_code: int):
        # Seu código aqui
        pass

def processar_requisicao(dados):
    # Seu código aqui
    pass
```

---

## Soluções

As soluções estão disponíveis em `./solucoes/`. Tente resolver antes de consultar!

