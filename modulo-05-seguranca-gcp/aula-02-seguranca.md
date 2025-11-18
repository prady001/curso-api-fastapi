# Aula 5.2: Segurança de APIs

## Objetivos

- Entender ameaças comuns (OWASP Top 10)
- Implementar HTTPS
- Configurar CORS adequadamente
- Validar e sanitizar inputs
- Prevenir SQL injection
- Proteger contra XSS e CSRF
- Implementar rate limiting
- Logging de segurança

---

## 1. OWASP Top 10

### Principais Ameaças

1. **Broken Access Control**
   - Usuários acessam recursos não autorizados
   - Solução: Verificar permissões em cada endpoint

2. **Cryptographic Failures**
   - Dados sensíveis não criptografados
   - Solução: HTTPS, hash de senhas, criptografia

3. **Injection**
   - SQL Injection, Command Injection
   - Solução: Validação, prepared statements, ORM

4. **Insecure Design**
   - Falhas de design
   - Solução: Security by design

5. **Security Misconfiguration**
   - Configurações inseguras
   - Solução: Hardening, revisão de configs

6. **Vulnerable Components**
   - Dependências desatualizadas
   - Solução: Atualizar dependências regularmente

7. **Authentication Failures**
   - Autenticação fraca
   - Solução: JWT seguro, MFA, rate limiting

8. **Software and Data Integrity**
   - Integridade comprometida
   - Solução: Assinaturas, verificações

9. **Security Logging Failures**
   - Falta de logging
   - Solução: Logging estruturado, monitoramento

10. **Server-Side Request Forgery (SSRF)**
    - Requisições para recursos internos
    - Solução: Validação de URLs, whitelist

---

## 2. HTTPS e SSL/TLS

### Por que HTTPS?

- **Criptografia**: Dados criptografados em trânsito
- **Integridade**: Dados não podem ser alterados
- **Autenticação**: Confirma identidade do servidor

### Configurar HTTPS

```python
# Com uvicorn
uvicorn app.main:app \
    --host 0.0.0.0 \
    --port 443 \
    --ssl-keyfile key.pem \
    --ssl-certfile cert.pem
```

### Certificados SSL

```python
# Let's Encrypt (gratuito)
# 1. Instalar certbot
# 2. Gerar certificado
certbot certonly --standalone -d seu-dominio.com

# 3. Usar certificados
uvicorn app.main:app \
    --ssl-keyfile /etc/letsencrypt/live/seu-dominio.com/privkey.pem \
    --ssl-certfile /etc/letsencrypt/live/seu-dominio.com/fullchain.pem
```

### Redirecionar HTTP para HTTPS

```python
from fastapi import FastAPI, Request
from fastapi.responses import RedirectResponse

app = FastAPI()

@app.middleware("http")
async def redirect_https(request: Request, call_next):
    if request.url.scheme == "http":
        return RedirectResponse(
            url=str(request.url).replace("http://", "https://", 1),
            status_code=301
        )
    return await call_next(request)
```

---

## 3. CORS (Cross-Origin Resource Sharing)

### Configuração Básica

```python
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://meusite.com"],  # Específico
    allow_credentials=True,
    allow_methods=["GET", "POST"],
    allow_headers=["*"],
)
```

### Configuração Segura

```python
# Em produção, seja específico
app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "https://app.meusite.com",
        "https://admin.meusite.com"
    ],
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
    max_age=3600
)
```

### CORS Dinâmico

```python
from fastapi.middleware.cors import CORSMiddleware
from app.config import get_settings

settings = get_settings()

app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.ALLOWED_ORIGINS.split(","),
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

---

## 4. Validação e Sanitização

### Validação com Pydantic

```python
from pydantic import BaseModel, validator, EmailStr
import re

class UsuarioCreate(BaseModel):
    username: str
    email: EmailStr
    password: str
    
    @validator('username')
    def validate_username(cls, v):
        if not re.match(r'^[a-zA-Z0-9_]+$', v):
            raise ValueError('Username inválido')
        if len(v) < 3 or len(v) > 20:
            raise ValueError('Username deve ter entre 3 e 20 caracteres')
        return v
    
    @validator('password')
    def validate_password(cls, v):
        if len(v) < 8:
            raise ValueError('Senha deve ter pelo menos 8 caracteres')
        if not re.search(r'[A-Z]', v):
            raise ValueError('Senha deve conter letra maiúscula')
        if not re.search(r'[a-z]', v):
            raise ValueError('Senha deve conter letra minúscula')
        if not re.search(r'\d', v):
            raise ValueError('Senha deve conter número')
        return v
```

### Sanitização

```python
import html
from markupsafe import escape

def sanitize_input(input_str: str) -> str:
    """Remove caracteres perigosos."""
    # Escapar HTML
    sanitized = html.escape(input_str)
    
    # Remover caracteres de controle
    sanitized = ''.join(char for char in sanitized if ord(char) >= 32)
    
    return sanitized.strip()

# Uso
usuario_input = "<script>alert('xss')</script>"
safe_input = sanitize_input(usuario_input)
```

---

## 5. SQL Injection Prevention

### Usando ORM (Seguro)

```python
# ✅ SEGURO - SQLAlchemy
from sqlalchemy import select

usuario = await db.execute(
    select(Usuario).where(Usuario.email == email)
)

# ❌ INSEGURO - SQL direto
query = f"SELECT * FROM usuarios WHERE email = '{email}'"
```

### Prepared Statements

```python
# Se precisar usar SQL direto
from sqlalchemy import text

# ✅ SEGURO - Prepared statement
result = await db.execute(
    text("SELECT * FROM usuarios WHERE email = :email"),
    {"email": email}
)

# ❌ INSEGURO - String formatting
query = f"SELECT * FROM usuarios WHERE email = '{email}'"
```

### Validação de Inputs

```python
from pydantic import BaseModel, validator

class BuscaUsuario(BaseModel):
    email: EmailStr  # Validação automática
    
    @validator('email')
    def validate_email_format(cls, v):
        # Pydantic já valida, mas pode adicionar regras extras
        if '@' not in v:
            raise ValueError('Email inválido')
        return v.lower().strip()
```

---

## 6. XSS Prevention

### Content Security Policy

```python
from fastapi import FastAPI, Response

@app.middleware("http")
async def add_security_headers(request: Request, call_next):
    response = await call_next(request)
    
    # Content Security Policy
    response.headers["Content-Security-Policy"] = (
        "default-src 'self'; "
        "script-src 'self' 'unsafe-inline'; "
        "style-src 'self' 'unsafe-inline'"
    )
    
    # XSS Protection
    response.headers["X-XSS-Protection"] = "1; mode=block"
    
    # X-Content-Type-Options
    response.headers["X-Content-Type-Options"] = "nosniff"
    
    return response
```

### Escapar Outputs

```python
from markupsafe import escape

@app.get("/users/{username}")
async def get_user(username: str):
    # Escapar antes de retornar
    safe_username = escape(username)
    return {"username": safe_username}
```

---

## 7. CSRF Protection

### CSRF Token

```python
import secrets
from fastapi import FastAPI, Request, Form
from fastapi.templating import Jinja2Templates

app = FastAPI()
templates = Jinja2Templates(directory="templates")

# Armazenar tokens (em produção, use Redis)
csrf_tokens = {}

def generate_csrf_token() -> str:
    """Gera token CSRF."""
    return secrets.token_urlsafe(32)

@app.get("/form")
async def show_form(request: Request):
    """Mostra formulário com CSRF token."""
    token = generate_csrf_token()
    csrf_tokens[token] = True
    
    return templates.TemplateResponse(
        "form.html",
        {"request": request, "csrf_token": token}
    )

@app.post("/submit")
async def submit_form(
    request: Request,
    csrf_token: str = Form(...),
    data: str = Form(...)
):
    """Processa formulário (valida CSRF)."""
    if csrf_token not in csrf_tokens:
        raise HTTPException(status_code=403, detail="CSRF token inválido")
    
    # Remover token usado
    del csrf_tokens[csrf_token]
    
    # Processar formulário
    return {"message": "Formulário processado"}
```

### Double Submit Cookie

```python
from fastapi import Response

@app.get("/form")
async def show_form(response: Response):
    """Gera CSRF token e seta cookie."""
    token = generate_csrf_token()
    response.set_cookie(
        key="csrf_token",
        value=token,
        httponly=False,  # Acessível via JavaScript
        secure=True,
        samesite="strict"
    )
    return {"csrf_token": token}

@app.post("/submit")
async def submit_form(
    csrf_token: str = Form(...),
    csrf_cookie: str = Cookie(None)
):
    """Valida CSRF (token == cookie)."""
    if csrf_token != csrf_cookie:
        raise HTTPException(status_code=403, detail="CSRF token inválido")
    
    return {"message": "OK"}
```

---

## 8. Rate Limiting

### Rate Limiting Simples

```python
from collections import defaultdict
from datetime import datetime, timedelta
from fastapi import FastAPI, Request, HTTPException, status

app = FastAPI()

# Armazenar requisições (em produção, use Redis)
rate_limit_store = defaultdict(list)

def check_rate_limit(identifier: str, max_requests: int = 10, window: int = 60):
    """Verifica rate limit."""
    now = datetime.utcnow()
    requests = rate_limit_store[identifier]
    
    # Remove requisições antigas
    requests[:] = [
        req_time for req_time in requests
        if now - req_time < timedelta(seconds=window)
    ]
    
    if len(requests) >= max_requests:
        return False
    
    requests.append(now)
    return True

@app.middleware("http")
async def rate_limit_middleware(request: Request, call_next):
    # Identificar cliente (IP ou user_id)
    client_id = request.client.host
    
    if not check_rate_limit(client_id, max_requests=10, window=60):
        raise HTTPException(
            status_code=status.HTTP_429_TOO_MANY_REQUESTS,
            detail="Rate limit excedido"
        )
    
    return await call_next(request)
```

### Rate Limiting por Usuário

```python
from fastapi import Depends
from app.api.auth import get_current_user

@app.middleware("http")
async def rate_limit_by_user(request: Request, call_next):
    # Tentar obter usuário (se autenticado)
    try:
        user = await get_current_user(request)
        client_id = f"user_{user.id}"
    except:
        client_id = request.client.host
    
    # Rate limit diferente para usuários autenticados
    max_requests = 100 if user else 10
    
    if not check_rate_limit(client_id, max_requests=max_requests, window=60):
        raise HTTPException(
            status_code=429,
            detail="Rate limit excedido"
        )
    
    return await call_next(request)
```

### Rate Limiting com Redis

```python
import redis
from fastapi import FastAPI, Request, HTTPException

redis_client = redis.Redis(host='localhost', port=6379, db=0)

def check_rate_limit_redis(identifier: str, max_requests: int = 10, window: int = 60):
    """Rate limit com Redis."""
    key = f"rate_limit:{identifier}"
    current = redis_client.get(key)
    
    if current and int(current) >= max_requests:
        return False
    
    pipe = redis_client.pipeline()
    pipe.incr(key)
    pipe.expire(key, window)
    pipe.execute()
    
    return True
```

---

## 9. Input Validation Avançada

### Validação de Arquivos

```python
from fastapi import UploadFile, File, HTTPException
from typing import List

ALLOWED_EXTENSIONS = {".jpg", ".jpeg", ".png", ".pdf"}
MAX_FILE_SIZE = 5 * 1024 * 1024  # 5MB

@app.post("/upload")
async def upload_file(file: UploadFile = File(...)):
    # Validar extensão
    file_ext = os.path.splitext(file.filename)[1].lower()
    if file_ext not in ALLOWED_EXTENSIONS:
        raise HTTPException(
            status_code=400,
            detail=f"Tipo de arquivo não permitido. Permitidos: {ALLOWED_EXTENSIONS}"
        )
    
    # Validar tamanho
    contents = await file.read()
    if len(contents) > MAX_FILE_SIZE:
        raise HTTPException(
            status_code=400,
            detail=f"Arquivo muito grande. Máximo: {MAX_FILE_SIZE} bytes"
        )
    
    # Validar conteúdo (magic numbers)
    if not is_valid_file_type(contents, file_ext):
        raise HTTPException(status_code=400, detail="Arquivo inválido")
    
    return {"filename": file.filename, "size": len(contents)}

def is_valid_file_type(contents: bytes, extension: str) -> bool:
    """Valida tipo de arquivo pelo conteúdo."""
    # Magic numbers
    magic_numbers = {
        ".jpg": [b"\xFF", b"\xD8", b"\xFF"],
        ".png": [b"\x89", b"PNG"],
        ".pdf": [b"%PDF"]
    }
    
    expected = magic_numbers.get(extension)
    if not expected:
        return False
    
    return contents.startswith(tuple(expected))
```

### Validação de URLs

```python
from pydantic import BaseModel, validator
from urllib.parse import urlparse

class URLRequest(BaseModel):
    url: str
    
    @validator('url')
    def validate_url(cls, v):
        parsed = urlparse(v)
        
        # Permitir apenas HTTP/HTTPS
        if parsed.scheme not in ['http', 'https']:
            raise ValueError('Apenas HTTP e HTTPS são permitidos')
        
        # Bloquear localhost e IPs privados (prevenir SSRF)
        hostname = parsed.hostname
        if hostname in ['localhost', '127.0.0.1']:
            raise ValueError('URLs locais não são permitidas')
        
        if hostname and hostname.startswith('192.168.'):
            raise ValueError('IPs privados não são permitidos')
        
        return v
```

---

## 10. Security Headers

### Headers de Segurança

```python
from fastapi import FastAPI, Request

app = FastAPI()

@app.middleware("http")
async def add_security_headers(request: Request, call_next):
    response = await call_next(request)
    
    # Security Headers
    security_headers = {
        "X-Content-Type-Options": "nosniff",
        "X-Frame-Options": "DENY",
        "X-XSS-Protection": "1; mode=block",
        "Strict-Transport-Security": "max-age=31536000; includeSubDomains",
        "Content-Security-Policy": "default-src 'self'",
        "Referrer-Policy": "strict-origin-when-cross-origin",
        "Permissions-Policy": "geolocation=(), microphone=(), camera=()"
    }
    
    for header, value in security_headers.items():
        response.headers[header] = value
    
    return response
```

### HSTS (HTTP Strict Transport Security)

```python
# Forçar HTTPS
response.headers["Strict-Transport-Security"] = (
    "max-age=31536000; "  # 1 ano
    "includeSubDomains; "  # Incluir subdomínios
    "preload"  # Permitir preload
)
```

---

## 11. Logging de Segurança

### Logging de Tentativas de Ataque

```python
import logging
from fastapi import Request

logger = logging.getLogger("security")

@app.middleware("http")
async def security_logging(request: Request, call_next):
    # Log de requisições suspeitas
    if request.url.path.startswith("/admin"):
        logger.warning(
            f"Tentativa de acesso a área admin",
            extra={
                "ip": request.client.host,
                "path": request.url.path,
                "user_agent": request.headers.get("user-agent")
            }
        )
    
    response = await call_next(request)
    
    # Log de erros de autenticação
    if response.status_code == 401:
        logger.warning(
            f"Tentativa de autenticação falhou",
            extra={
                "ip": request.client.host,
                "path": request.url.path
            }
        )
    
    return response
```

### Logging Estruturado

```python
import json
from datetime import datetime

class SecurityLogger:
    def log_failed_login(self, username: str, ip: str):
        log_entry = {
            "timestamp": datetime.utcnow().isoformat(),
            "event": "failed_login",
            "username": username,
            "ip": ip
        }
        logger.warning(json.dumps(log_entry))
    
    def log_suspicious_activity(self, activity: str, details: dict):
        log_entry = {
            "timestamp": datetime.utcnow().isoformat(),
            "event": "suspicious_activity",
            "activity": activity,
            **details
        }
        logger.warning(json.dumps(log_entry))
```

---

## Resumo

Nesta aula você aprendeu:

- ✅ OWASP Top 10
- ✅ HTTPS e SSL/TLS
- ✅ CORS adequado
- ✅ Validação e sanitização
- ✅ Prevenção de SQL injection
- ✅ Proteção contra XSS
- ✅ Proteção contra CSRF
- ✅ Rate limiting
- ✅ Security headers
- ✅ Logging de segurança

## Próximos Passos

1. Complete os exercícios práticos
2. Revise os conceitos
3. Avance para a Aula 5.3: Google Cloud Platform

