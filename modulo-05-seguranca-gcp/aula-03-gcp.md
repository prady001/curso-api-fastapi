# Aula 5.3: Google Cloud Platform

## Objetivos

- Configurar projeto GCP
- Trabalhar com Cloud SQL (PostgreSQL)
- Usar Secret Manager
- Deployar no Cloud Run
- Configurar IAM e service accounts
- Usar Cloud Logging
- Configurar Cloud Build

---

## 1. Introdução ao GCP

### O que é GCP?

Google Cloud Platform é a suíte de serviços de nuvem do Google.

### Serviços que Usaremos

- **Cloud SQL**: Banco de dados gerenciado
- **Secret Manager**: Gerenciamento de secrets
- **Cloud Run**: Container serverless
- **Cloud Logging**: Logging centralizado
- **Cloud Build**: CI/CD

### Conta e Projeto

1. Criar conta GCP: https://cloud.google.com/
2. Criar projeto
3. Habilitar billing (free tier disponível)

---

## 2. GCP CLI (gcloud)

### Instalação

**Windows:**
```powershell
# Download do instalador
# https://cloud.google.com/sdk/docs/install
```

**Linux/Mac:**
```bash
curl https://sdk.cloud.google.com | bash
exec -l $SHELL
```

### Autenticação

```bash
# Login
gcloud auth login

# Configurar projeto
gcloud config set project SEU-PROJECT-ID

# Verificar configuração
gcloud config list
```

### Service Account

```bash
# Criar service account
gcloud iam service-accounts create minha-api \
    --display-name="Minha API Service Account"

# Criar key
gcloud iam service-accounts keys create key.json \
    --iam-account=minha-api@SEU-PROJECT-ID.iam.gserviceaccount.com
```

---

## 3. Cloud SQL

### Criar Instância

```bash
# Criar instância PostgreSQL
gcloud sql instances create minha-instancia \
    --database-version=POSTGRES_15 \
    --tier=db-f1-micro \
    --region=us-central1 \
    --root-password=senha-segura
```

### Criar Banco de Dados

```bash
# Criar banco
gcloud sql databases create minha_api \
    --instance=minha-instancia
```

### Conectar

```bash
# Via gcloud
gcloud sql connect minha-instancia --user=postgres

# Connection string
postgresql://usuario:senha@IP-PUBLICO:5432/minha_api
```

### Configurar para Cloud Run

```python
# app/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    # Cloud SQL via Unix socket (recomendado)
    DB_HOST: str = "/cloudsql/PROJECT_ID:REGION:INSTANCE_NAME"
    DB_NAME: str = "minha_api"
    DB_USER: str = "postgres"
    DB_PASSWORD: str  # Do Secret Manager
    
    # Ou via IP público
    # DB_HOST: str = "IP-PUBLICO"
```

### Connection Pooling

```python
from sqlalchemy.ext.asyncio import create_async_engine

# Cloud SQL com connection pooling
engine = create_async_engine(
    f"postgresql+asyncpg://{user}:{password}@/{database}?host={socket_path}",
    pool_size=5,
    max_overflow=10,
    pool_pre_ping=True
)
```

---

## 4. Secret Manager

### Criar Secret

```bash
# Criar secret
echo -n "minha-senha-secreta" | gcloud secrets create minha-senha \
    --data-file=-

# Ou via arquivo
gcloud secrets create minha-senha \
    --data-file=senha.txt
```

### Versões

```bash
# Adicionar nova versão
echo -n "nova-senha" | gcloud secrets versions add minha-senha \
    --data-file=-

# Listar versões
gcloud secrets versions list minha-senha

# Acessar versão específica
gcloud secrets versions access 1 --secret=minha-senha
```

### Acessar Secret no Código

```python
from google.cloud import secretmanager

def get_secret(project_id: str, secret_id: str, version: str = "latest") -> str:
    """Obtém secret do Secret Manager."""
    client = secretmanager.SecretManagerServiceClient()
    name = f"projects/{project_id}/secrets/{secret_id}/versions/{version}"
    
    response = client.access_secret_version(request={"name": name})
    return response.payload.data.decode("UTF-8")

# Uso
senha = get_secret("meu-project-id", "minha-senha")
```

### Permissões

```bash
# Dar permissão para service account
gcloud secrets add-iam-policy-binding minha-senha \
    --member="serviceAccount:minha-api@PROJECT-ID.iam.gserviceaccount.com" \
    --role="roles/secretmanager.secretAccessor"
```

---

## 5. Cloud Run

### O que é Cloud Run?

Cloud Run é uma plataforma serverless para executar containers.

### Preparar Aplicação

```dockerfile
# Dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app/ ./app/

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8080"]
```

### Build e Deploy

```bash
# Build local
gcloud builds submit --tag gcr.io/PROJECT-ID/minha-api

# Deploy
gcloud run deploy minha-api \
    --image gcr.io/PROJECT-ID/minha-api \
    --platform managed \
    --region us-central1 \
    --allow-unauthenticated \
    --set-env-vars="DB_NAME=minha_api"
```

### Variáveis de Ambiente

```bash
# Setar variáveis
gcloud run services update minha-api \
    --set-env-vars="DB_HOST=/cloudsql/PROJECT:REGION:INSTANCE" \
    --set-env-vars="GCP_PROJECT_ID=PROJECT-ID"
```

### Secrets como Variáveis

```bash
# Usar secret como variável de ambiente
gcloud run services update minha-api \
    --update-secrets="DB_PASSWORD=minha-senha:latest"
```

### Conectar Cloud SQL

```bash
# Dar permissão para Cloud Run acessar Cloud SQL
gcloud run services update minha-api \
    --add-cloudsql-instances=PROJECT:REGION:INSTANCE
```

---

## 6. IAM e Service Accounts

### Roles Comuns

```bash
# Cloud SQL
roles/cloudsql.client
roles/cloudsql.admin

# Secret Manager
roles/secretmanager.secretAccessor
roles/secretmanager.admin

# Cloud Run
roles/run.invoker
roles/run.admin
```

### Criar Service Account

```bash
# Criar
gcloud iam service-accounts create minha-api \
    --display-name="Minha API"

# Dar permissões
gcloud projects add-iam-policy-binding PROJECT-ID \
    --member="serviceAccount:minha-api@PROJECT-ID.iam.gserviceaccount.com" \
    --role="roles/secretmanager.secretAccessor"

gcloud projects add-iam-policy-binding PROJECT-ID \
    --member="serviceAccount:minha-api@PROJECT-ID.iam.gserviceaccount.com" \
    --role="roles/cloudsql.client"
```

### Usar Service Account

```bash
# No Cloud Run
gcloud run services update minha-api \
    --service-account=minha-api@PROJECT-ID.iam.gserviceaccount.com
```

---

## 7. Cloud Logging

### Logging Estruturado

```python
import logging
import json
from google.cloud import logging as cloud_logging

# Configurar cliente
client = cloud_logging.Client()
client.setup_logging()

# Logger
logger = logging.getLogger(__name__)

# Log estruturado
logger.info(
    "Requisição processada",
    extra={
        "request_id": "123",
        "user_id": "456",
        "endpoint": "/api/users"
    }
)
```

### Log Levels

```python
logger.debug("Debug message")
logger.info("Info message")
logger.warning("Warning message")
logger.error("Error message", exc_info=True)
logger.critical("Critical message")
```

### Logging Customizado

```python
class StructuredLogger:
    def __init__(self, name: str):
        self.logger = logging.getLogger(name)
    
    def log_request(self, method: str, path: str, status: int, duration: float):
        self.logger.info(
            "HTTP Request",
            extra={
                "method": method,
                "path": path,
                "status": status,
                "duration_ms": duration * 1000
            }
        )
```

---

## 8. Cloud Build (CI/CD)

### cloudbuild.yaml

```yaml
steps:
  # Build da imagem
  - name: 'gcr.io/cloud-builders/docker'
    args: ['build', '-t', 'gcr.io/$PROJECT_ID/minha-api', '.']
  
  # Push para Container Registry
  - name: 'gcr.io/cloud-builders/docker'
    args: ['push', 'gcr.io/$PROJECT_ID/minha-api']
  
  # Deploy no Cloud Run
  - name: 'gcr.io/cloud-builders/gcloud'
    args:
      - 'run'
      - 'deploy'
      - 'minha-api'
      - '--image'
      - 'gcr.io/$PROJECT_ID/minha-api'
      - '--region'
      - 'us-central1'
      - '--platform'
      - 'managed'

images:
  - 'gcr.io/$PROJECT_ID/minha-api'
```

### Trigger no GitHub

```bash
# Criar trigger
gcloud builds triggers create github \
    --name="deploy-on-push" \
    --repo-name="meu-repo" \
    --repo-owner="meu-usuario" \
    --branch-pattern="^main$" \
    --build-config="cloudbuild.yaml"
```

---

## 9. Configuração Completa

### Estrutura de Config

```python
# app/config.py
from pydantic_settings import BaseSettings
from functools import lru_cache

class Settings(BaseSettings):
    # GCP
    GCP_PROJECT_ID: str
    GCP_REGION: str = "us-central1"
    
    # Cloud SQL
    CLOUD_SQL_INSTANCE: str
    DB_NAME: str
    DB_USER: str
    DB_PASSWORD: str  # Do Secret Manager
    
    # Cloud Run
    SERVICE_NAME: str = "minha-api"
    
    # Secrets
    SECRET_MANAGER_ENABLED: bool = True
    
    @property
    def cloud_sql_connection_name(self) -> str:
        return f"{self.GCP_PROJECT_ID}:{self.GCP_REGION}:{self.CLOUD_SQL_INSTANCE}"
    
    @property
    def database_url(self) -> str:
        # Unix socket (Cloud Run)
        return (
            f"postgresql+asyncpg://{self.DB_USER}:{self.DB_PASSWORD}"
            f"@/{self.DB_NAME}?host=/cloudsql/{self.cloud_sql_connection_name}"
        )

@lru_cache()
def get_settings() -> Settings:
    return Settings()
```

### Integração Completa

```python
# app/main.py
from fastapi import FastAPI
from app.config import get_settings
from app.database import init_db
from google.cloud import logging as cloud_logging

settings = get_settings()

# Configurar logging
if settings.SECRET_MANAGER_ENABLED:
    client = cloud_logging.Client(project=settings.GCP_PROJECT_ID)
    client.setup_logging()

app = FastAPI()

@app.on_event("startup")
async def startup():
    await init_db()
```

---

## 10. Monitoramento

### Health Checks

```python
@app.get("/health")
async def health_check():
    """Health check para Cloud Run."""
    return {
        "status": "healthy",
        "version": "1.0.0"
    }
```

### Métricas Customizadas

```python
from google.cloud import monitoring_v3

client = monitoring_v3.MetricServiceClient()
project_name = f"projects/{settings.GCP_PROJECT_ID}"

def registrar_metrica(metric_name: str, value: float):
    """Registra métrica customizada."""
    series = monitoring_v3.TimeSeries()
    series.metric.type = f"custom.googleapis.com/{metric_name}"
    series.resource.type = "global"
    
    point = monitoring_v3.Point()
    point.value.double_value = value
    point.interval.end_time.seconds = int(time.time())
    
    series.points = [point]
    
    client.create_time_series(
        name=project_name,
        time_series=[series]
    )
```

---

## Resumo

Nesta aula você aprendeu:

- ✅ Configurar projeto GCP
- ✅ Trabalhar com Cloud SQL
- ✅ Usar Secret Manager
- ✅ Deployar no Cloud Run
- ✅ Configurar IAM
- ✅ Usar Cloud Logging
- ✅ Configurar Cloud Build
- ✅ Monitoramento

## Próximos Passos

1. Complete os exercícios práticos
2. Implemente o projeto do módulo
3. Revise os conceitos
4. Avance para o Módulo 6: DevOps e Testes

