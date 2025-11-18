# Exercícios - CI/CD

## Exercício 1: GitHub Actions Básico

Crie workflow que:
1. Roda em push para main
2. Instala dependências
3. Roda testes

**Template:**
```yaml
# .github/workflows/ci.yml
name: CI

on:
  # Seu código aqui

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      # Seu código aqui
```

---

## Exercício 2: Pipeline Completo

Crie pipeline com:
1. Testes
2. Linting
3. Build
4. Deploy

**Template:**
```yaml
name: Full Pipeline

on:
  # Seu código aqui

jobs:
  test:
    # Seu código aqui
  
  lint:
    # Seu código aqui
  
  build:
    # Seu código aqui
  
  deploy:
    # Seu código aqui
```

---

## Exercício 3: Deploy para Cloud Run

Configure deploy que:
1. Builda imagem Docker
2. Push para GCR
3. Deploy no Cloud Run

**Template:**
```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      # Seu código aqui
```

---

## Exercício 4: Matrix Strategy

Use matrix para:
1. Testar múltiplas versões Python
2. Testar em múltiplos SO
3. Paralelizar execução

**Template:**
```yaml
jobs:
  test:
    strategy:
      matrix:
        # Seu código aqui
    steps:
      # Seu código aqui
```

---

## Exercício 5: Secrets e Caching

Configure:
1. Usar secrets
2. Cache de dependências
3. Cache de Docker layers

**Template:**
```yaml
steps:
  - name: Cache dependencies
    # Seu código aqui
  
  - name: Use secret
    env:
      # Seu código aqui
```

---

## Soluções

As soluções estão disponíveis em `./solucoes/`. Tente resolver antes de consultar!

