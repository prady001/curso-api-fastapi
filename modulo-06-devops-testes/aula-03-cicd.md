# Aula 6.3: CI/CD

## Objetivos

- Entender CI/CD
- Configurar GitHub Actions
- Automatizar testes
- Automatizar deploy
- Configurar pipelines
- Integrar com GCP

---

## 1. Introdução a CI/CD

### O que é CI/CD?

- **CI (Continuous Integration)**: Integração contínua de código
- **CD (Continuous Deployment)**: Deploy contínuo

### Benefícios

- **Automação**: Reduz trabalho manual
- **Qualidade**: Detecta problemas cedo
- **Velocidade**: Deploy rápido
- **Confiança**: Processo repetível

### Pipeline Típico

```
Code → Test → Build → Deploy
```

---

## 2. GitHub Actions

### Workflow Básico

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.11'
    
    - name: Install dependencies
      run: |
        pip install -r requirements.txt
        pip install pytest pytest-cov
    
    - name: Run tests
      run: pytest --cov=app --cov-report=xml
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3
      with:
        file: ./coverage.xml
```

### Workflow Completo

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

env:
  PYTHON_VERSION: '3.11'

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: test_db
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: ${{ env.PYTHON_VERSION }}
        cache: 'pip'
    
    - name: Install dependencies
      run: |
        pip install -r requirements.txt
        pip install pytest pytest-asyncio pytest-cov
    
    - name: Run tests
      env:
        DATABASE_URL: postgresql://test:test@localhost:5432/test_db
      run: pytest --cov=app --cov-report=xml
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3
      with:
        file: ./coverage.xml

  lint:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: ${{ env.PYTHON_VERSION }}
    
    - name: Install linting tools
      run: |
        pip install black flake8 mypy
    
    - name: Run black
      run: black --check app/
    
    - name: Run flake8
      run: flake8 app/
    
    - name: Run mypy
      run: mypy app/

  build:
    needs: [test, lint]
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v2
    
    - name: Login to Docker Hub
      uses: docker/login-action@v2
      with:
        username: ${{ secrets.DOCKER_USERNAME }}
        password: ${{ secrets.DOCKER_PASSWORD }}
    
    - name: Build and push
      uses: docker/build-push-action@v4
      with:
        context: .
        push: true
        tags: usuario/minha-api:latest
```

---

## 3. Deploy Automático

### Deploy para Cloud Run

```yaml
name: Deploy to Cloud Run

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Cloud SDK
      uses: google-github-actions/setup-gcloud@v1
      with:
        service_account_key: ${{ secrets.GCP_SA_KEY }}
        project_id: ${{ secrets.GCP_PROJECT_ID }}
    
    - name: Authenticate to GCP
      run: gcloud auth activate-service-account --key-file=${{ secrets.GCP_SA_KEY }}
    
    - name: Configure Docker
      run: gcloud auth configure-docker
    
    - name: Build and push image
      run: |
        docker build -t gcr.io/${{ secrets.GCP_PROJECT_ID }}/minha-api:${{ github.sha }} .
        docker push gcr.io/${{ secrets.GCP_PROJECT_ID }}/minha-api:${{ github.sha }}
    
    - name: Deploy to Cloud Run
      run: |
        gcloud run deploy minha-api \
          --image gcr.io/${{ secrets.GCP_PROJECT_ID }}/minha-api:${{ github.sha }} \
          --region us-central1 \
          --platform managed \
          --allow-unauthenticated
```

---

## 4. Secrets

### Configurar Secrets no GitHub

1. Ir em Settings → Secrets → Actions
2. Adicionar secrets:
   - `DOCKER_USERNAME`
   - `DOCKER_PASSWORD`
   - `GCP_SA_KEY`
   - `GCP_PROJECT_ID`

### Usar Secrets

```yaml
- name: Use secret
  env:
    SECRET_KEY: ${{ secrets.SECRET_KEY }}
  run: echo $SECRET_KEY
```

---

## 5. Matrix Strategy

### Testar Múltiplas Versões

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ['3.10', '3.11', '3.12']
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Python ${{ matrix.python-version }}
      uses: actions/setup-python@v4
      with:
        python-version: ${{ matrix.python-version }}
    
    - name: Run tests
      run: pytest
```

### Testar Múltiplos SO

```yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest, macos-latest]
    python-version: ['3.10', '3.11']

runs-on: ${{ matrix.os }}
```

---

## 6. Conditional Deploy

### Deploy Apenas em Main

```yaml
deploy:
  if: github.ref == 'refs/heads/main'
  runs-on: ubuntu-latest
  steps:
    # Deploy steps
```

### Deploy por Tag

```yaml
on:
  push:
    tags:
      - 'v*'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      # Deploy production
```

---

## 7. Notificações

### Slack Notification

```yaml
- name: Notify Slack
  if: failure()
  uses: 8398a7/action-slack@v3
  with:
    status: ${{ job.status }}
    text: 'Deploy failed!'
    webhook_url: ${{ secrets.SLACK_WEBHOOK }}
```

### Email Notification

```yaml
- name: Send email
  if: failure()
  uses: dawidd6/action-send-mail@v3
  with:
    server_address: smtp.gmail.com
    server_port: 465
    username: ${{ secrets.EMAIL_USERNAME }}
    password: ${{ secrets.EMAIL_PASSWORD }}
    subject: 'Deploy Failed'
    to: team@example.com
    from: ci@example.com
```

---

## 8. Caching

### Cache de Dependências

```yaml
- name: Cache pip packages
  uses: actions/cache@v3
  with:
    path: ~/.cache/pip
    key: ${{ runner.os }}-pip-${{ hashFiles('**/requirements.txt') }}
    restore-keys: |
      ${{ runner.os }}-pip-

- name: Install dependencies
  run: pip install -r requirements.txt
```

### Cache Docker Layers

```yaml
- name: Set up Docker Buildx
  uses: docker/setup-buildx-action@v2

- name: Build with cache
  uses: docker/build-push-action@v4
  with:
    context: .
    cache-from: type=registry,ref=usuario/minha-api:buildcache
    cache-to: type=registry,ref=usuario/minha-api:buildcache,mode=max
```

---

## 9. Workflow Completo

### Pipeline Completo

```yaml
name: Full CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

env:
  PYTHON_VERSION: '3.11'
  REGISTRY: gcr.io
  IMAGE_NAME: minha-api

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: ${{ env.PYTHON_VERSION }}
        cache: 'pip'
    
    - name: Install dependencies
      run: |
        pip install -r requirements.txt
        pip install pytest pytest-cov
    
    - name: Run tests
      run: pytest --cov=app --cov-report=xml
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3

  lint:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: ${{ env.PYTHON_VERSION }}
    
    - name: Lint
      run: |
        pip install black flake8
        black --check app/
        flake8 app/

  build:
    needs: [test, lint]
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up GCP
      uses: google-github-actions/setup-gcloud@v1
      with:
        service_account_key: ${{ secrets.GCP_SA_KEY }}
        project_id: ${{ secrets.GCP_PROJECT_ID }}
    
    - name: Build and push
      run: |
        docker build -t ${{ env.REGISTRY }}/${{ secrets.GCP_PROJECT_ID }}/${{ env.IMAGE_NAME }}:${{ github.sha }} .
        docker push ${{ env.REGISTRY }}/${{ secrets.GCP_PROJECT_ID }}/${{ env.IMAGE_NAME }}:${{ github.sha }}

  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
    - name: Set up GCP
      uses: google-github-actions/setup-gcloud@v1
      with:
        service_account_key: ${{ secrets.GCP_SA_KEY }}
        project_id: ${{ secrets.GCP_PROJECT_ID }}
    
    - name: Deploy to Cloud Run
      run: |
        gcloud run deploy ${{ env.IMAGE_NAME }} \
          --image ${{ env.REGISTRY }}/${{ secrets.GCP_PROJECT_ID }}/${{ env.IMAGE_NAME }}:${{ github.sha }} \
          --region us-central1 \
          --platform managed
```

---

## 10. Best Practices

### Organização

- Workflows separados por propósito
- Reutilizar actions quando possível
- Documentar workflows

### Performance

- Usar cache
- Paralelizar jobs
- Usar matrix strategy

### Segurança

- Não commitar secrets
- Usar secrets do GitHub
- Rotacionar credenciais

### Monitoramento

- Notificações de falha
- Dashboards de CI/CD
- Métricas de pipeline

---

## Resumo

Nesta aula você aprendeu:

- ✅ CI/CD concepts
- ✅ GitHub Actions
- ✅ Workflows básicos e avançados
- ✅ Deploy automático
- ✅ Secrets management
- ✅ Matrix strategy
- ✅ Conditional deploy
- ✅ Notificações
- ✅ Caching
- ✅ Best practices

## Próximos Passos

1. Complete os exercícios práticos
2. Implemente o projeto do módulo
3. Revise os conceitos
4. Avance para o Projeto Final

