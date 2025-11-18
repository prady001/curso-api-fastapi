# Especificação do Projeto Final

## Visão Geral

O Projeto Final consiste em implementar uma **API Intermediária (Facade)** completa para integrar com o Banco Facta, seguindo todos os conceitos aprendidos ao longo do curso.

## Objetivo

Criar uma API que abstrai a complexidade do ecossistema de APIs do Banco Facta, fornecendo uma interface única, moderna e stateless para a Granapramim.

## Requisitos Funcionais

### 1. Autenticação e Autorização
- [ ] Sistema de autenticação JWT
- [ ] Endpoint de login (`POST /auth/token`)
- [ ] Refresh tokens
- [ ] Roles e permissões (admin, user)
- [ ] Proteção de endpoints com OAuth2

### 2. Gerenciamento de Tokens Facta
- [ ] Token Manager para múltiplos serviços Facta
- [ ] Cache de tokens com expiração
- [ ] Renovação automática de tokens
- [ ] Integração com GCP Secret Manager
- [ ] Suporte para: webservice, cltoff, fgtsoff

### 3. Orquestração de Propostas
- [ ] Endpoint unificado de criação (`POST /v1/propostas`)
- [ ] Orquestração de 3 etapas:
  - Etapa 1: Simulador
  - Etapa 2: Dados Pessoais
  - Etapa 3: Cadastro Proposta
- [ ] Gerenciamento de estado entre etapas
- [ ] Tratamento de erros e rollback

### 4. Consultas e Operações
- [ ] Consultar proposta (`GET /v1/propostas/{id}`)
- [ ] Consultar cliente (`GET /v1/clientes/{cpf}`)
- [ ] Cancelar proposta (`POST /v1/propostas/{id}/cancelar`)
- [ ] Endpoint de combos (`GET /v1/util/combos`)

### 5. Serviço de Polling
- [ ] Scheduler assíncrono (APScheduler)
- [ ] Polling periódico de propostas pendentes
- [ ] Atualização de status no banco
- [ ] Notificação de mudanças (logs estruturados)

### 6. Banco de Dados
- [ ] Modelos SQLAlchemy (Proposta, Cliente, TokenCache)
- [ ] Migrations com Alembic
- [ ] Relacionamentos adequados
- [ ] Indexes para performance

### 7. Integração com APIs Externas
- [ ] Cliente HTTP assíncrono (httpx)
- [ ] Retry logic com exponential backoff
- [ ] Circuit breaker pattern
- [ ] Rate limiting
- [ ] Tratamento robusto de erros

### 8. Segurança
- [ ] HTTPS configurado
- [ ] CORS adequado
- [ ] Validação de inputs (Pydantic)
- [ ] Security headers
- [ ] Rate limiting de login
- [ ] Sanitização de dados

### 9. Testes
- [ ] Testes unitários (>80% cobertura)
- [ ] Testes de integração
- [ ] Testes de API (endpoints)
- [ ] Mocks para APIs externas
- [ ] Fixtures reutilizáveis

### 10. DevOps
- [ ] Dockerfile otimizado (multi-stage)
- [ ] Docker Compose para desenvolvimento
- [ ] GitHub Actions (CI/CD)
- [ ] Deploy no Cloud Run
- [ ] Integração com Cloud SQL
- [ ] Secret Manager configurado

## Requisitos Não Funcionais

### Performance
- Resposta de endpoints < 500ms (p95)
- Suporte a 100+ requisições concorrentes
- Connection pooling configurado

### Segurança
- Senhas hasheadas com bcrypt
- Tokens JWT com expiração adequada
- Secrets no GCP Secret Manager
- Logs sem informações sensíveis

### Observabilidade
- Logging estruturado (JSON)
- Health check endpoint
- Métricas básicas
- Tratamento de erros com contexto

### Código
- Clean Code principles
- Type hints completos
- Documentação de funções
- Estrutura modular

## Estrutura do Projeto

```
projeto-final/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── api/
│   │   ├── __init__.py
│   │   ├── auth.py
│   │   ├── auth_routes.py
│   │   └── v1/
│   │       ├── __init__.py
│   │       ├── dependencies.py
│   │       └── routes.py
│   ├── models/
│   │   ├── __init__.py
│   │   ├── proposta.py
│   │   ├── cliente.py
│   │   └── token.py
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── proposta.py
│   │   ├── cliente.py
│   │   └── auth.py
│   ├── services/
│   │   ├── __init__.py
│   │   ├── token_manager.py
│   │   ├── facta_client.py
│   │   └── proposta_orchestrator.py
│   ├── tasks/
│   │   ├── __init__.py
│   │   └── scheduler.py
│   └── utils/
│       ├── __init__.py
│       ├── errors.py
│       ├── logging.py
│       └── secret_manager.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_models.py
│   ├── test_services.py
│   ├── test_api/
│   │   ├── test_auth.py
│   │   └── test_propostas.py
│   └── integration/
│       └── test_flows.py
├── alembic/
│   ├── versions/
│   └── env.py
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── deploy.yml
├── Dockerfile
├── docker-compose.yml
├── docker-compose.dev.yml
├── alembic.ini
├── requirements.txt
├── .env.example
├── .dockerignore
├── .gitignore
└── README.md
```

## Entregáveis

### 1. Código Fonte
- [ ] Código completo e funcional
- [ ] Seguindo princípios de Clean Code
- [ ] Type hints em todas as funções
- [ ] Documentação de código

### 2. Documentação
- [ ] README.md completo
- [ ] Documentação de API (OpenAPI/Swagger)
- [ ] Guia de instalação e setup
- [ ] Documentação de deploy

### 3. Testes
- [ ] Suite de testes completa
- [ ] Cobertura > 80%
- [ ] Relatório de cobertura
- [ ] Testes passando no CI

### 4. Deploy
- [ ] Aplicação rodando no Cloud Run
- [ ] Cloud SQL configurado
- [ ] Secret Manager configurado
- [ ] Health check funcionando

### 5. CI/CD
- [ ] Pipeline de CI funcionando
- [ ] Pipeline de CD funcionando
- [ ] Deploy automático configurado
- [ ] Notificações configuradas

## Critérios de Avaliação

### Funcionalidade (40%)
- Todos os endpoints implementados
- Orquestração funcionando
- Polling service ativo
- Integração com Facta funcionando

### Qualidade de Código (20%)
- Clean Code principles
- Estrutura modular
- Type hints
- Documentação

### Testes (20%)
- Cobertura > 80%
- Testes de integração
- Testes de API
- Mocks adequados

### DevOps (10%)
- Docker configurado
- CI/CD funcionando
- Deploy automatizado

### Segurança (10%)
- Autenticação implementada
- Secrets gerenciados
- Validação de inputs
- Security headers

## Timeline Sugerido

### Semana 1: Setup e Base
- Setup do projeto
- Configuração de banco de dados
- Modelos e schemas
- Autenticação básica

### Semana 2: Integração Facta
- Token Manager
- Facta Client
- Orquestrador básico
- Endpoints principais

### Semana 3: Funcionalidades Avançadas
- Polling service
- Tratamento de erros
- Validações
- Segurança

### Semana 4: Testes e Deploy
- Testes unitários
- Testes de integração
- Docker e CI/CD
- Deploy no GCP

## Dicas

1. **Comece pelo básico**: Setup, modelos, autenticação
2. **Incremental**: Implemente uma funcionalidade por vez
3. **Teste constantemente**: Escreva testes junto com código
4. **Use mocks**: Para APIs externas durante desenvolvimento
5. **Documente**: Escreva README e docstrings
6. **Refatore**: Melhore código constantemente
7. **Peça ajuda**: Use recursos do curso quando necessário

## Recursos

- [Documentação FastAPI](https://fastapi.tiangolo.com/)
- [Documentação SQLAlchemy](https://docs.sqlalchemy.org/)
- [Documentação GCP](https://cloud.google.com/docs)
- [Documentação pytest](https://docs.pytest.org/)
- [Documentação Docker](https://docs.docker.com/)

Boa sorte! 🚀

