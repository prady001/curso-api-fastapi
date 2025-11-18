# Guia de Implementação - Projeto Final

## Fase 1: Setup Inicial (Dia 1-2)

### 1.1 Estrutura do Projeto

```bash
# Criar estrutura de diretórios
mkdir -p app/{api/v1,models,schemas,services,tasks,utils}
mkdir -p tests/{api,integration}
mkdir -p alembic/versions
mkdir -p .github/workflows
```

### 1.2 Dependências

Criar `requirements.txt`:

```txt
# FastAPI e servidor
fastapi==0.104.1
uvicorn[standard]==0.24.0
pydantic==2.5.0
pydantic-settings==2.1.0

# Banco de dados
sqlalchemy[asyncio]==2.0.23
asyncpg==0.29.0
alembic==1.12.1

# HTTP Client
httpx==0.25.2

# Autenticação
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
python-multipart==0.0.6

# Scheduler
apscheduler==3.10.4

# GCP
google-cloud-secret-manager==2.18.0
google-cloud-logging==3.8.0

# Testes
pytest==7.4.3
pytest-asyncio==0.21.1
pytest-cov==4.1.0
httpx==0.25.2

# Desenvolvimento
black==23.11.0
flake8==6.1.0
mypy==1.7.1
```

### 1.3 Configuração Básica

**app/config.py:**
```python
from pydantic_settings import BaseSettings
from functools import lru_cache

class Settings(BaseSettings):
    # App
    APP_NAME: str = "API Intermediária Facta"
    DEBUG: bool = False
    
    # Database
    DATABASE_URL: str
    
    # JWT
    SECRET_KEY: str
    ALGORITHM: str = "HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 30
    
    # GCP
    GCP_PROJECT_ID: str
    GCP_REGION: str = "us-central1"
    
    # Facta API
    FACTA_BASE_URL: str
    
    class Config:
        env_file = ".env"

@lru_cache()
def get_settings() -> Settings:
    return Settings()
```

## Fase 2: Banco de Dados (Dia 3-4)

### 2.1 Modelos

**app/models/proposta.py:**
```python
from sqlalchemy import Column, Integer, String, DateTime, Enum, Text
from sqlalchemy.sql import func
from app.database import Base
import enum

class TipoProposta(str, enum.Enum):
    FGTS = "FGTS"
    CREDITO_TRABALHADOR = "CREDITO_TRABALHADOR"

class StatusProposta(str, enum.Enum):
    PENDENTE = "PENDENTE"
    AGUARDANDO_ASSINATURA = "AGUARDANDO_ASSINATURA"
    EM_ANALISE = "EM_ANALISE"
    APROVADA = "APROVADA"
    REPROVADA = "REPROVADA"
    CANCELADA = "CANCELADA"

class Proposta(Base):
    __tablename__ = "propostas"
    
    id = Column(Integer, primary_key=True, index=True)
    tipo = Column(Enum(TipoProposta), nullable=False)
    status = Column(Enum(StatusProposta), default=StatusProposta.PENDENTE)
    codigo_facta = Column(String(50), unique=True, index=True)
    url_formalizacao = Column(Text)
    id_simulador = Column(String(50))
    codigo_cliente = Column(String(50))
    criado_em = Column(DateTime(timezone=True), server_default=func.now())
    atualizado_em = Column(DateTime(timezone=True), onupdate=func.now())
```

### 2.2 Migrations

```bash
# Inicializar Alembic
alembic init alembic

# Criar migration inicial
alembic revision --autogenerate -m "Criar tabelas iniciais"

# Aplicar migration
alembic upgrade head
```

## Fase 3: Autenticação (Dia 5-6)

### 3.1 Utilitários de Segurança

**app/utils/security.py:**
```python
from passlib.context import CryptContext
from jose import jwt
from datetime import datetime, timedelta
from app.config import get_settings

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
settings = get_settings()

def hash_password(password: str) -> str:
    return pwd_context.hash(password)

def verify_password(plain: str, hashed: str) -> bool:
    return pwd_context.verify(plain, hashed)

def create_access_token(data: dict, expires_delta: timedelta = None) -> str:
    to_encode = data.copy()
    if expires_delta:
        expire = datetime.utcnow() + expires_delta
    else:
        expire = datetime.utcnow() + timedelta(minutes=settings.ACCESS_TOKEN_EXPIRE_MINUTES)
    
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, settings.SECRET_KEY, algorithm=settings.ALGORITHM)
```

### 3.2 Endpoints de Autenticação

**app/api/auth_routes.py:**
```python
from fastapi import APIRouter, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordRequestForm
from app.api.auth import authenticate_user, get_current_user
from app.utils.security import create_access_token
from app.schemas.auth import Token
from app.config import get_settings

router = APIRouter(prefix="/auth", tags=["auth"])
settings = get_settings()

@router.post("/token", response_model=Token)
async def login(form_data: OAuth2PasswordRequestForm = Depends()):
    user = await authenticate_user(form_data.username, form_data.password)
    if not user:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Credenciais inválidas"
        )
    
    access_token = create_access_token(data={"sub": user.username})
    return {"access_token": access_token, "token_type": "bearer"}
```

## Fase 4: Integração Facta (Dia 7-10)

### 4.1 Token Manager

**app/services/token_manager.py:**
```python
from typing import Optional
from datetime import datetime, timedelta
from sqlalchemy.ext.asyncio import AsyncSession
from app.models.token import TokenCache
from app.services.facta_client import FactaClient
from app.utils.secret_manager import SecretManager

class TokenManager:
    def __init__(self, db: AsyncSession, facta_client: FactaClient):
        self.db = db
        self.facta_client = facta_client
        self.secret_manager = SecretManager()
    
    async def get_token(self, service: str) -> str:
        # Verificar cache
        cached = await self._get_cached_token(service)
        if cached and not self._is_expired(cached):
            return cached.access_token
        
        # Gerar novo token
        return await self._generate_token(service)
    
    async def _get_cached_token(self, service: str) -> Optional[TokenCache]:
        # Buscar no banco
        result = await self.db.execute(
            select(TokenCache).where(TokenCache.service == service)
        )
        return result.scalar_one_or_none()
    
    def _is_expired(self, token: TokenCache) -> bool:
        return datetime.utcnow() >= token.expires_at - timedelta(minutes=5)
    
    async def _generate_token(self, service: str) -> str:
        # Obter credenciais do Secret Manager
        credentials = await self.secret_manager.get_secret(f"facta-{service}-credentials")
        
        # Gerar token via Facta API
        token_data = await self.facta_client.gera_token(service, credentials)
        
        # Salvar no cache
        token_cache = TokenCache(
            service=service,
            access_token=token_data["access_token"],
            expires_at=datetime.utcnow() + timedelta(seconds=token_data["expires_in"])
        )
        self.db.add(token_cache)
        await self.db.commit()
        
        return token_data["access_token"]
```

### 4.2 Facta Client

**app/services/facta_client.py:**
```python
import httpx
from typing import Dict, Any
from app.utils.errors import FactaAPIError

class FactaClient:
    def __init__(self, base_url: str):
        self.base_url = base_url
        self.client = httpx.AsyncClient(timeout=30.0)
    
    async def gera_token(self, service: str, credentials: dict) -> Dict[str, Any]:
        url = f"{self.base_url}/{service}/gera-token"
        response = await self.client.post(url, auth=(credentials["user"], credentials["password"]))
        response.raise_for_status()
        return response.json()
    
    async def simular_proposta(self, token: str, dados: dict) -> Dict[str, Any]:
        # Implementar chamada à API Facta
        pass
    
    # Implementar outros métodos...
```

## Fase 5: Orquestração (Dia 11-13)

### 5.1 Orquestrador

**app/services/proposta_orchestrator.py:**
```python
from typing import Dict, Any
from sqlalchemy.ext.asyncio import AsyncSession
from app.services.token_manager import TokenManager
from app.services.facta_client import FactaClient
from app.models.proposta import Proposta
from app.utils.errors import PropostaOrchestrationError

class PropostaOrchestrator:
    def __init__(self, db: AsyncSession, token_manager: TokenManager, facta_client: FactaClient):
        self.db = db
        self.token_manager = token_manager
        self.facta_client = facta_client
    
    async def criar_proposta(self, dados: dict) -> Proposta:
        try:
            # Obter token
            token = await self.token_manager.get_token("webservice")
            
            # Etapa 1: Simulador
            etapa1 = await self.facta_client.simular_proposta(token, dados)
            id_simulador = etapa1["id_simulador"]
            
            # Etapa 2: Dados Pessoais
            etapa2 = await self.facta_client.enviar_dados_pessoais(token, id_simulador, dados)
            codigo_cliente = etapa2["codigo_cliente"]
            
            # Etapa 3: Cadastro
            etapa3 = await self.facta_client.cadastrar_proposta(token, id_simulador, codigo_cliente, dados)
            
            # Salvar proposta
            proposta = Proposta(
                tipo=dados["tipo"],
                codigo_facta=etapa3["codigo"],
                url_formalizacao=etapa3["url_formalizacao"],
                id_simulador=id_simulador,
                codigo_cliente=codigo_cliente
            )
            self.db.add(proposta)
            await self.db.commit()
            await self.db.refresh(proposta)
            
            return proposta
        
        except Exception as e:
            await self.db.rollback()
            raise PropostaOrchestrationError(f"Erro ao criar proposta: {str(e)}")
```

## Fase 6: Endpoints (Dia 14-16)

### 6.1 Rotas da API

**app/api/v1/routes.py:**
```python
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.ext.asyncio import AsyncSession
from app.database import get_db
from app.api.v1.dependencies import get_orchestrator
from app.services.proposta_orchestrator import PropostaOrchestrator
from app.schemas.proposta import PropostaCreate, PropostaResponse

router = APIRouter(prefix="/v1", tags=["v1"])

@router.post("/propostas", response_model=PropostaResponse)
async def criar_proposta(
    proposta_data: PropostaCreate,
    orchestrator: PropostaOrchestrator = Depends(get_orchestrator),
    db: AsyncSession = Depends(get_db)
):
    proposta = await orchestrator.criar_proposta(proposta_data.dict())
    return proposta

@router.get("/propostas/{id}", response_model=PropostaResponse)
async def consultar_proposta(id: int, db: AsyncSession = Depends(get_db)):
    # Implementar consulta
    pass
```

## Fase 7: Polling Service (Dia 17-18)

### 7.1 Scheduler

**app/tasks/scheduler.py:**
```python
from apscheduler.schedulers.asyncio import AsyncIOScheduler
from sqlalchemy.ext.asyncio import AsyncSession
from app.database import get_db
from app.services.facta_client import FactaClient
from app.services.token_manager import TokenManager

scheduler = AsyncIOScheduler()

async def atualizar_propostas():
    """Atualiza status de propostas pendentes."""
    async for db in get_db():
        try:
            # Buscar propostas pendentes
            # Consultar status na Facta
            # Atualizar no banco
            pass
        finally:
            pass

@scheduler.scheduled_job("interval", minutes=5)
async def job_atualizar_propostas():
    await atualizar_propostas()
```

## Fase 8: Testes (Dia 19-21)

### 8.1 Testes Unitários

**tests/test_services/test_token_manager.py:**
```python
import pytest
from unittest.mock import AsyncMock, Mock
from app.services.token_manager import TokenManager

@pytest.mark.asyncio
async def test_get_token_cached():
    # Mock dependencies
    db = AsyncMock()
    facta_client = Mock()
    
    manager = TokenManager(db, facta_client)
    
    # Test implementation
    pass
```

### 8.2 Testes de Integração

**tests/integration/test_proposta_flow.py:**
```python
import pytest
from fastapi.testclient import TestClient

def test_criar_proposta_completo(client: TestClient):
    # Teste fluxo completo
    pass
```

## Fase 9: Docker e Deploy (Dia 22-24)

### 9.1 Dockerfile

```dockerfile
FROM python:3.11-slim as builder

WORKDIR /app

COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

FROM python:3.11-slim

WORKDIR /app

COPY --from=builder /root/.local /root/.local
ENV PATH=/root/.local/bin:$PATH

COPY app/ ./app/

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 9.2 GitHub Actions

**.github/workflows/deploy.yml:**
```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Cloud Run
        # Implementar deploy
```

## Checklist Final

- [ ] Todos os endpoints implementados
- [ ] Autenticação funcionando
- [ ] Orquestração completa
- [ ] Polling service ativo
- [ ] Testes > 80% cobertura
- [ ] Docker configurado
- [ ] CI/CD funcionando
- [ ] Deploy no GCP
- [ ] Documentação completa
- [ ] README atualizado

Boa implementação! 🚀

