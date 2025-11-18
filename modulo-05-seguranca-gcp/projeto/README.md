# Projeto do Módulo 5: API Segura no GCP

## Objetivo

Criar uma API completa com autenticação JWT, segurança robusta e deploy no Google Cloud Platform.

## Especificação

### Requisitos Funcionais

1. **Autenticação Completa**
   - Login com JWT
   - Refresh tokens
   - Logout com blacklist
   - Roles e permissões

2. **Segurança**
   - HTTPS
   - CORS configurado
   - Rate limiting
   - Validação de inputs
   - Security headers

3. **GCP Integration**
   - Cloud SQL (PostgreSQL)
   - Secret Manager
   - Cloud Run deploy
   - Cloud Logging

### Funcionalidades

1. **Sistema de Usuários**
   - Registro
   - Login
   - Perfil
   - Roles (admin, user)

2. **Endpoints Protegidos**
   - Endpoints públicos
   - Endpoints autenticados
   - Endpoints por role

3. **Deploy**
   - Dockerfile
   - Cloud Build
   - Cloud Run
   - Variáveis de ambiente

## Estrutura do Projeto

```
projeto/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── api/
│   │   ├── auth.py
│   │   └── v1/
│   │       └── endpoints/
│   │           ├── auth.py
│   │           └── users.py
│   ├── models/
│   │   └── user.py
│   ├── schemas/
│   │   └── user.py
│   ├── services/
│   │   └── auth_service.py
│   └── utils/
│       ├── security.py
│       └── logging.py
├── Dockerfile
├── cloudbuild.yaml
├── .dockerignore
└── requirements.txt
```

## Critérios de Avaliação

- [ ] Autenticação JWT implementada
- [ ] Password hashing com bcrypt
- [ ] Refresh tokens funcionando
- [ ] Roles e permissões
- [ ] Security headers configurados
- [ ] Rate limiting implementado
- [ ] Cloud SQL configurado
- [ ] Secret Manager integrado
- [ ] Deploy no Cloud Run
- [ ] Cloud Logging configurado

## Dicas

1. Comece pela autenticação local
2. Adicione segurança gradualmente
3. Configure GCP passo a passo
4. Teste cada componente
5. Deploy incremental

## Entrega

1. Código completo
2. Aplicação rodando no Cloud Run
3. README com instruções
4. Documentação de segurança

Boa sorte! 🚀

