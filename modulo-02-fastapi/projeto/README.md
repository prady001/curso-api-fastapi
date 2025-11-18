# Projeto do Módulo 2: API de Gerenciamento de Tarefas

## Objetivo

Criar uma API completa de gerenciamento de tarefas (To-Do) aplicando todos os conceitos aprendidos.

## Especificação

### Requisitos Funcionais

1. **CRUD de Tarefas**
   - Criar tarefa
   - Listar tarefas (com paginação)
   - Buscar tarefa por ID
   - Atualizar tarefa
   - Deletar tarefa

2. **Funcionalidades Extras**
   - Marcar tarefa como concluída
   - Filtrar por status
   - Buscar por texto
   - Estatísticas (total, concluídas, pendentes)

3. **Autenticação Básica**
   - Login (simulado)
   - Proteger endpoints
   - Middleware de autenticação

### Requisitos Técnicos

- ✅ FastAPI com estrutura organizada
- ✅ Pydantic para validação
- ✅ Dependency Injection
- ✅ Repository Pattern
- ✅ Service Layer
- ✅ Error handling centralizado
- ✅ Testes com TestClient
- ✅ Documentação automática

## Modelos

### Tarefa

```python
class TarefaCreate(BaseModel):
    titulo: str
    descricao: Optional[str] = None
    prioridade: str = "media"  # baixa, media, alta

class TarefaResponse(BaseModel):
    id: int
    titulo: str
    descricao: Optional[str]
    prioridade: str
    concluida: bool
    criada_em: datetime
```

## Endpoints

```
POST   /api/v1/tarefas/              # Criar tarefa
GET    /api/v1/tarefas/              # Listar tarefas
GET    /api/v1/tarefas/{id}          # Buscar tarefa
PUT    /api/v1/tarefas/{id}          # Atualizar tarefa
DELETE /api/v1/tarefas/{id}          # Deletar tarefa
PATCH  /api/v1/tarefas/{id}/concluir # Marcar como concluída
GET    /api/v1/tarefas/stats         # Estatísticas
```

## Estrutura do Projeto

```
projeto/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── api/
│   │   ├── v1/
│   │   │   └── endpoints/
│   │   │       └── tarefas.py
│   │   └── dependencies.py
│   ├── models/
│   │   └── tarefa.py
│   ├── schemas/
│   │   └── tarefa.py
│   ├── repositories/
│   │   └── tarefa_repository.py
│   ├── services/
│   │   └── tarefa_service.py
│   └── utils/
│       └── exceptions.py
├── tests/
│   └── test_tarefas.py
└── requirements.txt
```

## Critérios de Avaliação

- [ ] API funcional com todos os endpoints
- [ ] Validação de dados com Pydantic
- [ ] Repository Pattern implementado
- [ ] Service Layer com lógica de negócio
- [ ] Dependency Injection aplicado
- [ ] Error handling centralizado
- [ ] Testes escritos (mínimo 80% coverage)
- [ ] Código limpo e documentado
- [ ] Estrutura seguindo Clean Architecture

## Dicas

1. Comece pelos modelos e schemas
2. Implemente repository primeiro
3. Adicione service layer depois
4. Crie endpoints por último
5. Escreva testes incrementalmente

## Entrega

1. Código completo no repositório
2. README explicando a solução
3. Testes executando com sucesso
4. Documentação da API (Swagger)

Boa sorte! 🚀

