# Exercícios - Padrões de Design

## Exercício 1: Repository Pattern

Implemente:
- Interface `UserRepository`
- Implementação `SQLUserRepository`
- Endpoint que usa o repository

**Template:**
```python
from abc import ABC, abstractmethod
from typing import List, Optional

class UserRepository(ABC):
    @abstractmethod
    async def get_by_id(self, user_id: int) -> Optional[User]:
        pass
    
    # Adicione outros métodos

class SQLUserRepository(UserRepository):
    def __init__(self, db):
        # Seu código aqui
        pass
```

---

## Exercício 2: Service Layer

Crie:
- `UserService` com lógica de negócio
- Validações customizadas
- Endpoint que usa o service

**Template:**
```python
class UserService:
    def __init__(self, repository: UserRepository):
        # Seu código aqui
        pass
    
    async def criar_usuario(self, user_data: UserCreate) -> User:
        # Lógica de negócio aqui
        pass
```

---

## Exercício 3: Facade Pattern

Crie uma Facade que:
- Agrega dados de múltiplas fontes
- Simplifica interface para o cliente
- Endpoint que usa a facade

**Template:**
```python
class UserDataFacade:
    def __init__(self):
        # Inicializar serviços
        pass
    
    async def obter_dados_completos(self, user_id: int):
        # Agregar dados
        pass
```

---

## Exercício 4: Clean Architecture

Organize um projeto seguindo Clean Architecture:
- Separe em camadas (api, services, repositories)
- Use Dependency Injection
- Crie estrutura de pastas

**Estrutura:**
```
app/
├── api/
├── services/
├── repositories/
└── models/
```

---

## Soluções

As soluções estão disponíveis em `./solucoes/`. Tente resolver antes de consultar!

