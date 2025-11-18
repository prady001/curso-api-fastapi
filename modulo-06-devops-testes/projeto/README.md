# Projeto do Módulo 6: Pipeline CI/CD Completo

## Objetivo

Criar um pipeline CI/CD completo com testes automatizados, build de imagens Docker e deploy automático.

## Especificação

### Requisitos Funcionais

1. **Testes Automatizados**
   - Testes unitários
   - Testes de integração
   - Cobertura de código
   - Linting

2. **Build e Containerização**
   - Dockerfile otimizado
   - Multi-stage build
   - Docker Compose para desenvolvimento

3. **CI/CD Pipeline**
   - GitHub Actions
   - Testes automáticos
   - Build automático
   - Deploy automático

### Funcionalidades

1. **Pipeline de CI**
   - Roda testes em PR
   - Verifica linting
   - Mede cobertura
   - Bloqueia merge se falhar

2. **Pipeline de CD**
   - Build imagem Docker
   - Push para registry
   - Deploy no Cloud Run
   - Notificações

3. **Ambientes**
   - Desenvolvimento (local)
   - Staging (automático)
   - Produção (manual)

## Estrutura do Projeto

```
projeto/
├── app/
│   └── ...
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_models.py
│   ├── test_services.py
│   └── test_api.py
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── deploy.yml
├── Dockerfile
├── docker-compose.yml
├── docker-compose.dev.yml
├── .dockerignore
├── .coveragerc
└── requirements.txt
```

## Critérios de Avaliação

- [ ] Testes unitários escritos
- [ ] Testes de integração escritos
- [ ] Cobertura > 80%
- [ ] Dockerfile otimizado
- [ ] Docker Compose configurado
- [ ] GitHub Actions configurado
- [ ] Pipeline de CI funcionando
- [ ] Pipeline de CD funcionando
- [ ] Deploy automático funcionando

## Dicas

1. Comece pelos testes
2. Configure Docker depois
3. Implemente CI primeiro
4. Adicione CD gradualmente
5. Teste cada etapa

## Entrega

1. Código completo
2. Pipeline funcionando
3. README com instruções
4. Documentação do pipeline

Boa sorte! 🚀

