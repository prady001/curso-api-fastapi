# Exercícios - Testes com pytest

## Exercício 1: Testes Básicos

Escreva testes para:
1. Função que soma dois números
2. Função que valida email
3. Função que divide (trata divisão por zero)

**Template:**
```python
import pytest

def soma(a, b):
    return a + b

def validar_email(email):
    # Seu código aqui
    pass

def dividir(a, b):
    # Seu código aqui
    pass

# Testes
def test_soma():
    # Seu código aqui
    pass

def test_validar_email():
    # Seu código aqui
    pass

def test_dividir():
    # Seu código aqui
    pass
```

---

## Exercício 2: Fixtures

Crie fixtures para:
1. Dados de teste (usuário)
2. Cliente de teste (FastAPI)
3. Banco de dados de teste

**Template:**
```python
import pytest
from fastapi.testclient import TestClient
from app.main import app

@pytest.fixture
def sample_user():
    # Seu código aqui
    pass

@pytest.fixture
def client():
    # Seu código aqui
    pass

@pytest.fixture
def db():
    # Seu código aqui
    pass
```

---

## Exercício 3: Testes FastAPI

Escreva testes para:
1. Endpoint GET
2. Endpoint POST
3. Endpoint com autenticação

**Template:**
```python
def test_get_endpoint(client):
    # Seu código aqui
    pass

def test_post_endpoint(client):
    # Seu código aqui
    pass

def test_protected_endpoint(client):
    # Seu código aqui
    pass
```

---

## Exercício 4: Mocks

Use mocks para:
1. Mockar chamada de API externa
2. Mockar banco de dados
3. Mockar função assíncrona

**Template:**
```python
from unittest.mock import Mock, patch

@patch('app.services.external_api.call')
def test_with_mock(mock_call):
    # Seu código aqui
    pass
```

---

## Exercício 5: Parametrização

Use parametrize para:
1. Testar múltiplos valores
2. Testar casos de erro
3. Testar diferentes tipos de input

**Template:**
```python
import pytest

@pytest.mark.parametrize("input,expected", [
    # Seu código aqui
])
def test_multiple_cases(input, expected):
    # Seu código aqui
    pass
```

---

## Soluções

As soluções estão disponíveis em `./solucoes/`. Tente resolver antes de consultar!

