# Aula 6.1: Testes com pytest

## Objetivos

- Entender tipos de testes
- Escrever testes unitários
- Escrever testes de integração
- Testar APIs FastAPI
- Usar fixtures e mocks
- Medir cobertura de código

---

## 1. Introdução a Testes

### Por que Testar?

- **Confiança**: Garante que código funciona
- **Documentação**: Testes servem como documentação
- **Refatoração**: Permite refatorar com segurança
- **Regressão**: Detecta bugs antes de produção

### Tipos de Testes

1. **Unitários**: Testam funções isoladas
2. **Integração**: Testam interação entre componentes
3. **E2E**: Testam fluxo completo
4. **Performance**: Testam performance

### Pirâmide de Testes

```
        /\
       /E2E\      (Poucos)
      /------\
     /Integração\  (Alguns)
    /------------\
   /  Unitários   \  (Muitos)
  /----------------\
```

---

## 2. pytest Básico

### Instalação

```bash
pip install pytest pytest-asyncio pytest-cov
```

### Teste Simples

```python
# test_example.py
def test_soma():
    assert 1 + 1 == 2

def test_string():
    assert "hello".upper() == "HELLO"
```

### Executar Testes

```bash
# Todos os testes
pytest

# Arquivo específico
pytest test_example.py

# Função específica
pytest test_example.py::test_soma

# Com verbose
pytest -v

# Com output
pytest -s
```

### Assertions

```python
def test_assertions():
    # Igualdade
    assert 1 == 1
    
    # Desigualdade
    assert 1 != 2
    
    # Maior/Menor
    assert 2 > 1
    assert 1 < 2
    
    # In
    assert "a" in "abc"
    
    # Not
    assert "x" not in "abc"
    
    # Exceções
    with pytest.raises(ValueError):
        int("abc")
```

---

## 3. Fixtures

### Fixture Básica

```python
import pytest

@pytest.fixture
def sample_data():
    return {"name": "João", "age": 30}

def test_data(sample_data):
    assert sample_data["name"] == "João"
    assert sample_data["age"] == 30
```

### Fixture com Setup/Teardown

```python
@pytest.fixture
def database():
    # Setup
    db = create_database()
    yield db
    # Teardown
    db.close()

def test_query(database):
    result = database.query("SELECT 1")
    assert result == 1
```

### Fixture com Escopo

```python
@pytest.fixture(scope="module")
def shared_resource():
    # Criado uma vez por módulo
    resource = create_resource()
    yield resource
    resource.cleanup()

@pytest.fixture(scope="session")
def global_setup():
    # Criado uma vez por sessão
    setup()
    yield
    teardown()
```

### Fixture Autouse

```python
@pytest.fixture(autouse=True)
def setup_test():
    # Executado automaticamente em todos os testes
    print("Setup")
    yield
    print("Teardown")
```

### Fixture Parametrizada

```python
@pytest.fixture(params=[1, 2, 3])
def number(request):
    return request.param

def test_number(number):
    assert number > 0
```

---

## 4. Testes Assíncronos

### Teste Async Básico

```python
import pytest
import asyncio

@pytest.mark.asyncio
async def test_async_function():
    result = await async_function()
    assert result == expected
```

### Fixture Async

```python
@pytest.fixture
async def async_client():
    client = AsyncClient()
    yield client
    await client.close()

@pytest.mark.asyncio
async def test_with_client(async_client):
    result = await async_client.get("/")
    assert result.status_code == 200
```

### Múltiplos Async

```python
@pytest.mark.asyncio
async def test_multiple_async():
    results = await asyncio.gather(
        async_function1(),
        async_function2(),
        async_function3()
    )
    assert all(results)
```

---

## 5. Testes FastAPI

### TestClient

```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_read_main():
    response = client.get("/")
    assert response.status_code == 200
    assert response.json() == {"message": "Hello World"}
```

### Teste de Endpoint

```python
def test_create_user():
    response = client.post(
        "/users/",
        json={"name": "João", "email": "joao@example.com"}
    )
    assert response.status_code == 201
    data = response.json()
    assert data["name"] == "João"
    assert "id" in data
```

### Teste com Autenticação

```python
def test_protected_endpoint():
    # Login
    login_response = client.post(
        "/auth/token",
        data={"username": "user", "password": "pass"}
    )
    token = login_response.json()["access_token"]
    
    # Requisição autenticada
    response = client.get(
        "/protected/",
        headers={"Authorization": f"Bearer {token}"}
    )
    assert response.status_code == 200
```

### Teste Async com TestClient

```python
from httpx import AsyncClient
import pytest

@pytest.mark.asyncio
async def test_async_endpoint():
    async with AsyncClient(app=app, base_url="http://test") as ac:
        response = await ac.get("/")
        assert response.status_code == 200
```

---

## 6. Mocks e Stubs

### Mock Básico

```python
from unittest.mock import Mock, patch

def test_with_mock():
    # Criar mock
    mock_function = Mock(return_value=42)
    
    # Usar mock
    result = mock_function()
    assert result == 42
    
    # Verificar chamadas
    mock_function.assert_called_once()
```

### Patch

```python
from unittest.mock import patch

@patch('app.services.external_api.call')
def test_with_patch(mock_call):
    mock_call.return_value = {"status": "ok"}
    
    result = my_function()
    assert result["status"] == "ok"
    mock_call.assert_called_once()
```

### Mock de Banco de Dados

```python
@pytest.fixture
def mock_db():
    db = Mock()
    db.query.return_value.filter.return_value.first.return_value = User(id=1)
    return db

def test_get_user(mock_db):
    user = get_user(mock_db, 1)
    assert user.id == 1
```

---

## 7. Testes de Banco de Dados

### Database de Teste

```python
import pytest
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from app.database import Base, get_db
from app.main import app

SQLALCHEMY_DATABASE_URL = "sqlite:///./test.db"

engine = create_engine(
    SQLALCHEMY_DATABASE_URL, connect_args={"check_same_thread": False}
)
TestingSessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

@pytest.fixture
def db():
    Base.metadata.create_all(bind=engine)
    db = TestingSessionLocal()
    try:
        yield db
    finally:
        db.close()
    Base.metadata.drop_all(bind=engine)

@pytest.fixture
def client(db):
    def override_get_db():
        try:
            yield db
        finally:
            db.close()
    
    app.dependency_overrides[get_db] = override_get_db
    yield TestClient(app)
    app.dependency_overrides.clear()
```

### Teste CRUD

```python
def test_create_user(client):
    response = client.post(
        "/users/",
        json={"name": "João", "email": "joao@example.com"}
    )
    assert response.status_code == 201
    data = response.json()
    assert data["name"] == "João"

def test_get_user(client, db):
    # Criar usuário
    user = User(name="João", email="joao@example.com")
    db.add(user)
    db.commit()
    
    # Buscar
    response = client.get(f"/users/{user.id}")
    assert response.status_code == 200
    assert response.json()["name"] == "João"
```

---

## 8. Testes de Integração

### Teste de Fluxo Completo

```python
def test_user_flow(client):
    # 1. Criar usuário
    create_response = client.post(
        "/users/",
        json={"name": "João", "email": "joao@example.com"}
    )
    user_id = create_response.json()["id"]
    
    # 2. Buscar usuário
    get_response = client.get(f"/users/{user_id}")
    assert get_response.status_code == 200
    
    # 3. Atualizar usuário
    update_response = client.put(
        f"/users/{user_id}",
        json={"name": "João Silva"}
    )
    assert update_response.status_code == 200
    
    # 4. Deletar usuário
    delete_response = client.delete(f"/users/{user_id}")
    assert delete_response.status_code == 204
```

### Teste de API Externa

```python
from unittest.mock import patch, AsyncMock

@pytest.mark.asyncio
async def test_external_api_integration():
    with patch('httpx.AsyncClient') as mock_client:
        mock_response = AsyncMock()
        mock_response.json.return_value = {"status": "ok"}
        mock_response.status_code = 200
        
        mock_client.return_value.__aenter__.return_value.get.return_value = mock_response
        
        result = await call_external_api()
        assert result["status"] == "ok"
```

---

## 9. Parametrização

### Parametrize Básico

```python
import pytest

@pytest.mark.parametrize("input,expected", [
    (1, 2),
    (2, 4),
    (3, 6),
])
def test_multiply_by_two(input, expected):
    assert input * 2 == expected
```

### Parametrize Múltiplos

```python
@pytest.mark.parametrize("a,b,expected", [
    (1, 2, 3),
    (2, 3, 5),
    (3, 4, 7),
])
def test_add(a, b, expected):
    assert a + b == expected
```

### Parametrize com Fixtures

```python
@pytest.fixture
def numbers():
    return [1, 2, 3, 4, 5]

@pytest.mark.parametrize("number", [1, 2, 3])
def test_number_in_list(number, numbers):
    assert number in numbers
```

---

## 10. Cobertura de Código

### Medir Cobertura

```bash
# Executar com cobertura
pytest --cov=app --cov-report=html

# Ver relatório
# Abrir htmlcov/index.html
```

### Configurar Cobertura

```ini
# .coveragerc
[run]
source = app
omit = 
    */tests/*
    */migrations/*
    */__pycache__/*

[report]
exclude_lines =
    pragma: no cover
    def __repr__
    raise AssertionError
    raise NotImplementedError
```

### Cobertura Mínima

```bash
# Falhar se cobertura < 80%
pytest --cov=app --cov-fail-under=80
```

---

## 11. Organização de Testes

### Estrutura

```
tests/
├── __init__.py
├── conftest.py          # Fixtures compartilhadas
├── test_models.py        # Testes de modelos
├── test_services.py      # Testes de serviços
├── test_api/
│   ├── __init__.py
│   ├── test_auth.py
│   └── test_users.py
└── integration/
    └── test_flows.py
```

### conftest.py

```python
import pytest
from app.database import Base, get_db
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

@pytest.fixture(scope="session")
def db_engine():
    engine = create_engine("sqlite:///./test.db")
    Base.metadata.create_all(bind=engine)
    yield engine
    Base.metadata.drop_all(bind=engine)

@pytest.fixture
def db_session(db_engine):
    Session = sessionmaker(bind=db_engine)
    session = Session()
    yield session
    session.rollback()
    session.close()
```

---

## Resumo

Nesta aula você aprendeu:

- ✅ Tipos de testes
- ✅ pytest básico
- ✅ Fixtures
- ✅ Testes assíncronos
- ✅ Testes FastAPI
- ✅ Mocks e stubs
- ✅ Testes de banco de dados
- ✅ Testes de integração
- ✅ Parametrização
- ✅ Cobertura de código
- ✅ Organização de testes

## Próximos Passos

1. Complete os exercícios práticos
2. Revise os conceitos
3. Avance para a Aula 6.2: Docker

