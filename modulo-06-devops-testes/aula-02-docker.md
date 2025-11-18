# Aula 6.2: Docker e Containerização

## Objetivos

- Entender containers e Docker
- Criar Dockerfiles
- Trabalhar com Docker Compose
- Otimizar imagens
- Multi-stage builds
- Gerenciar volumes e networks

---

## 1. Introdução ao Docker

### O que é Docker?

Docker é uma plataforma para criar, executar e distribuir aplicações em containers.

### Conceitos

- **Container**: Ambiente isolado executando aplicação
- **Image**: Template para criar containers
- **Dockerfile**: Instruções para construir imagem
- **Registry**: Repositório de imagens (Docker Hub)

### Vantagens

- **Consistência**: Mesmo ambiente em dev/prod
- **Isolamento**: Aplicações não interferem
- **Portabilidade**: Roda em qualquer lugar
- **Escalabilidade**: Fácil escalar horizontalmente

---

## 2. Dockerfile Básico

### Dockerfile Simples

```dockerfile
# Base image
FROM python:3.11-slim

# Working directory
WORKDIR /app

# Copy requirements
COPY requirements.txt .

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY app/ ./app/

# Expose port
EXPOSE 8000

# Run application
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Comandos Básicos

```bash
# Build imagem
docker build -t minha-api .

# Executar container
docker run -p 8000:8000 minha-api

# Executar em background
docker run -d -p 8000:8000 --name minha-api minha-api

# Ver logs
docker logs minha-api

# Parar container
docker stop minha-api

# Remover container
docker rm minha-api
```

---

## 3. Dockerfile Otimizado

### Multi-stage Build

```dockerfile
# Stage 1: Build
FROM python:3.11-slim as builder

WORKDIR /app

# Install build dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements
COPY requirements.txt .

# Install dependencies
RUN pip install --user --no-cache-dir -r requirements.txt

# Stage 2: Runtime
FROM python:3.11-slim

WORKDIR /app

# Copy dependencies from builder
COPY --from=builder /root/.local /root/.local

# Make sure scripts in .local are usable
ENV PATH=/root/.local/bin:$PATH

# Copy application
COPY app/ ./app/

# Non-root user
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

# Expose port
EXPOSE 8000

# Health check
HEALTHCHECK --interval=30s --timeout=3s \
    CMD python -c "import requests; requests.get('http://localhost:8000/health')"

# Run application
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Otimizações

```dockerfile
# 1. Use .dockerignore
# .dockerignore
__pycache__
*.pyc
*.pyo
*.pyd
.Python
env/
venv/
.git
.gitignore
README.md

# 2. Cache layers
# Dependências mudam menos, coloque primeiro
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Código muda mais, coloque depois
COPY app/ ./app/

# 3. Use imagens slim
FROM python:3.11-slim  # Menor que python:3.11

# 4. Combine RUN commands
RUN apt-get update && \
    apt-get install -y gcc && \
    rm -rf /var/lib/apt/lists/*
```

---

## 4. Docker Compose

### docker-compose.yml Básico

```yaml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/mydb
    depends_on:
      - db
  
  db:
    image: postgres:15
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
      - POSTGRES_DB=mydb
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

### Comandos Docker Compose

```bash
# Iniciar serviços
docker-compose up

# Iniciar em background
docker-compose up -d

# Parar serviços
docker-compose down

# Rebuild
docker-compose up --build

# Ver logs
docker-compose logs -f api

# Executar comando
docker-compose exec api python manage.py migrate
```

### Docker Compose Completo

```yaml
version: '3.8'

services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/mydb
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis
    volumes:
      - ./app:/app/app  # Desenvolvimento
    restart: unless-stopped
  
  db:
    image: postgres:15
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
      - POSTGRES_DB=mydb
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    restart: unless-stopped
  
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    restart: unless-stopped

volumes:
  postgres_data:
```

---

## 5. Volumes

### Tipos de Volumes

```yaml
services:
  api:
    volumes:
      # Named volume
      - my_data:/app/data
      
      # Bind mount (desenvolvimento)
      - ./app:/app/app
      
      # Anonymous volume
      - /app/tmp

volumes:
  my_data:
```

### Persistência de Dados

```yaml
services:
  db:
    image: postgres:15
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
    driver: local
```

---

## 6. Networks

### Networks Customizadas

```yaml
version: '3.8'

services:
  api:
    networks:
      - app-network
  
  db:
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```

### Network Externa

```yaml
services:
  api:
    networks:
      - external-network

networks:
  external-network:
    external: true
```

---

## 7. Variáveis de Ambiente

### .env File

```env
# .env
DATABASE_URL=postgresql://user:pass@db:5432/mydb
SECRET_KEY=my-secret-key
DEBUG=True
```

### docker-compose.yml

```yaml
services:
  api:
    env_file:
      - .env
    environment:
      - DATABASE_URL=${DATABASE_URL}
      - SECRET_KEY=${SECRET_KEY}
```

### Variáveis no Dockerfile

```dockerfile
# Dockerfile
ARG PYTHON_VERSION=3.11
FROM python:${PYTHON_VERSION}-slim

ARG APP_VERSION
ENV APP_VERSION=${APP_VERSION}

# Build com argumento
# docker build --build-arg APP_VERSION=1.0.0 -t minha-api .
```

---

## 8. Health Checks

### Health Check no Dockerfile

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1
```

### Health Check no Compose

```yaml
services:
  api:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

---

## 9. Desenvolvimento vs Produção

### docker-compose.dev.yml

```yaml
version: '3.8'

services:
  api:
    build: .
    volumes:
      - ./app:/app/app  # Hot reload
    environment:
      - DEBUG=True
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

### docker-compose.prod.yml

```yaml
version: '3.8'

services:
  api:
    build: .
    environment:
      - DEBUG=False
    restart: unless-stopped
    # Sem volumes (código na imagem)
```

### Usar Arquivos Diferentes

```bash
# Desenvolvimento
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up

# Produção
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up
```

---

## 10. Docker Hub e Registry

### Build e Push

```bash
# Tag imagem
docker tag minha-api usuario/minha-api:1.0.0

# Push para Docker Hub
docker push usuario/minha-api:1.0.0

# Pull
docker pull usuario/minha-api:1.0.0
```

### Usar Imagem do Registry

```yaml
services:
  api:
    image: usuario/minha-api:1.0.0
    # Não precisa build
```

### Registry Privado

```bash
# Login
docker login registry.example.com

# Tag
docker tag minha-api registry.example.com/minha-api:1.0.0

# Push
docker push registry.example.com/minha-api:1.0.0
```

---

## Resumo

Nesta aula você aprendeu:

- ✅ Conceitos de Docker
- ✅ Criar Dockerfiles
- ✅ Otimizar imagens
- ✅ Multi-stage builds
- ✅ Docker Compose
- ✅ Volumes e networks
- ✅ Variáveis de ambiente
- ✅ Health checks
- ✅ Desenvolvimento vs produção
- ✅ Docker Hub e registries

## Próximos Passos

1. Complete os exercícios práticos
2. Revise os conceitos
3. Avance para a Aula 6.3: CI/CD

