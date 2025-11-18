# Aula 4.1: HTTP e REST APIs

## Objetivos

- Entender protocolo HTTP
- Dominar métodos HTTP
- Trabalhar com status codes
- Entender autenticação HTTP
- Implementar retry logic
- Tratar erros de APIs

---

## 1. Protocolo HTTP

### O que é HTTP?

HTTP (Hypertext Transfer Protocol) é o protocolo usado para comunicação entre cliente e servidor na web.

### Estrutura de uma Requisição

```
GET /api/users/1 HTTP/1.1
Host: api.example.com
Authorization: Bearer token123
Content-Type: application/json
```

### Estrutura de uma Resposta

```
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 123

{"id": 1, "name": "João"}
```

---

## 2. Métodos HTTP

### GET

Usado para **buscar** dados.

```python
# Exemplo
GET /api/users/1
GET /api/users?page=1&limit=10
```

**Características:**
- Idempotente (mesmo resultado múltiplas vezes)
- Sem body
- Pode ser cacheado

### POST

Usado para **criar** recursos.

```python
# Exemplo
POST /api/users
Body: {"name": "João", "email": "joao@example.com"}
```

**Características:**
- Não idempotente
- Pode ter body
- Cria novo recurso

### PUT

Usado para **atualizar** ou **criar** recurso completo.

```python
# Exemplo
PUT /api/users/1
Body: {"name": "João Silva", "email": "joao@example.com"}
```

**Características:**
- Idempotente
- Substitui recurso completo

### PATCH

Usado para **atualização parcial**.

```python
# Exemplo
PATCH /api/users/1
Body: {"name": "João Silva"}
```

**Características:**
- Atualiza apenas campos especificados

### DELETE

Usado para **deletar** recursos.

```python
# Exemplo
DELETE /api/users/1
```

**Características:**
- Idempotente
- Remove recurso

---

## 3. Status Codes

### 2xx - Sucesso

```python
200 OK              # Requisição bem-sucedida
201 Created         # Recurso criado
202 Accepted        # Aceito para processamento
204 No Content      # Sucesso sem conteúdo
```

### 3xx - Redirecionamento

```python
301 Moved Permanently   # Recurso movido permanentemente
302 Found              # Recurso encontrado em outro local
304 Not Modified       # Não modificado (cache)
```

### 4xx - Erro do Cliente

```python
400 Bad Request        # Requisição inválida
401 Unauthorized       # Não autenticado
403 Forbidden          # Não autorizado
404 Not Found          # Recurso não encontrado
409 Conflict           # Conflito (ex: duplicado)
422 Unprocessable Entity  # Validação falhou
429 Too Many Requests  # Rate limit excedido
```

### 5xx - Erro do Servidor

```python
500 Internal Server Error  # Erro interno
502 Bad Gateway          # Gateway inválido
503 Service Unavailable   # Serviço indisponível
504 Gateway Timeout       # Timeout do gateway
```

---

## 4. Headers HTTP

### Headers Comuns

```python
# Content-Type
Content-Type: application/json
Content-Type: application/xml
Content-Type: multipart/form-data

# Authorization
Authorization: Bearer token123
Authorization: Basic base64(usuario:senha)

# Custom headers
X-API-Key: key123
X-Request-ID: uuid-123
X-Rate-Limit: 100
```

### Headers de Controle

```python
# Cache
Cache-Control: no-cache
Cache-Control: max-age=3600

# CORS
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST

# Rate Limiting
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1609459200
```

---

## 5. Autenticação HTTP

### Basic Authentication

```python
import base64

def create_basic_auth(username: str, password: str) -> str:
    credentials = f"{username}:{password}"
    encoded = base64.b64encode(credentials.encode()).decode()
    return f"Basic {encoded}"

# Uso
headers = {
    "Authorization": create_basic_auth("usuario", "senha")
}
```

### Bearer Token

```python
headers = {
    "Authorization": f"Bearer {token}"
}
```

### API Key

```python
headers = {
    "X-API-Key": "sua-api-key"
}

# Ou como query parameter
params = {
    "api_key": "sua-api-key"
}
```

### OAuth2

```python
# 1. Obter token
POST /oauth/token
Body: {
    "grant_type": "client_credentials",
    "client_id": "...",
    "client_secret": "..."
}

# 2. Usar token
headers = {
    "Authorization": f"Bearer {access_token}"
}
```

---

## 6. Request/Response Formats

### JSON

```python
# Request
headers = {"Content-Type": "application/json"}
body = {
    "name": "João",
    "email": "joao@example.com"
}

# Response
{
    "id": 1,
    "name": "João",
    "email": "joao@example.com"
}
```

### XML

```python
# Request
headers = {"Content-Type": "application/xml"}
body = """
<user>
    <name>João</name>
    <email>joao@example.com</email>
</user>
"""
```

### Form Data

```python
# application/x-www-form-urlencoded
data = {
    "name": "João",
    "email": "joao@example.com"
}

# multipart/form-data (para arquivos)
files = {
    "file": ("documento.pdf", file_content, "application/pdf")
}
```

---

## 7. Retry Logic

### Por que Retry?

- Falhas temporárias de rede
- Servidor sobrecarregado (503)
- Timeouts
- Rate limiting (429)

### Implementação Básica

```python
import time
import requests

def fazer_requisicao_com_retry(url, max_tentativas=3):
    for tentativa in range(max_tentativas):
        try:
            response = requests.get(url, timeout=5)
            response.raise_for_status()
            return response.json()
        except requests.exceptions.RequestException as e:
            if tentativa == max_tentativas - 1:
                raise
            
            # Exponential backoff
            tempo_espera = 2 ** tentativa
            time.sleep(tempo_espera)
            print(f"Tentativa {tentativa + 1} falhou, tentando novamente...")
    
    return None
```

### Retry com Decorator

```python
from functools import wraps
import time

def retry(max_attempts=3, delay=1, backoff=2):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(max_attempts):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts - 1:
                        raise
                    
                    wait_time = delay * (backoff ** attempt)
                    time.sleep(wait_time)
                    print(f"Tentativa {attempt + 1} falhou: {e}")
        return wrapper
    return decorator

@retry(max_attempts=3, delay=1, backoff=2)
def fazer_requisicao(url):
    response = requests.get(url)
    response.raise_for_status()
    return response.json()
```

### Retry com Status Codes Específicos

```python
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

def criar_sessao_com_retry():
    session = requests.Session()
    
    retry_strategy = Retry(
        total=3,
        backoff_factor=1,
        status_forcelist=[429, 500, 502, 503, 504],
        allowed_methods=["GET", "POST"]
    )
    
    adapter = HTTPAdapter(max_retries=retry_strategy)
    session.mount("http://", adapter)
    session.mount("https://", adapter)
    
    return session

# Uso
session = criar_sessao_com_retry()
response = session.get("https://api.example.com/data")
```

---

## 8. Error Handling

### Tratamento de Erros HTTP

```python
import requests

def fazer_requisicao_segura(url):
    try:
        response = requests.get(url, timeout=10)
        response.raise_for_status()
        return response.json()
    
    except requests.exceptions.Timeout:
        print("Timeout na requisição")
        return None
    
    except requests.exceptions.ConnectionError:
        print("Erro de conexão")
        return None
    
    except requests.exceptions.HTTPError as e:
        if e.response.status_code == 404:
            print("Recurso não encontrado")
        elif e.response.status_code == 401:
            print("Não autenticado")
        elif e.response.status_code == 429:
            print("Rate limit excedido")
        else:
            print(f"Erro HTTP: {e.response.status_code}")
        return None
    
    except requests.exceptions.RequestException as e:
        print(f"Erro na requisição: {e}")
        return None
```

### Custom Exceptions

```python
class APIError(Exception):
    def __init__(self, message: str, status_code: int = None, response: dict = None):
        self.message = message
        self.status_code = status_code
        self.response = response
        super().__init__(self.message)

class APITimeoutError(APIError):
    pass

class APIRateLimitError(APIError):
    pass

def fazer_requisicao(url):
    try:
        response = requests.get(url, timeout=5)
        response.raise_for_status()
        return response.json()
    
    except requests.exceptions.Timeout:
        raise APITimeoutError("Timeout na requisição")
    
    except requests.exceptions.HTTPError as e:
        if e.response.status_code == 429:
            raise APIRateLimitError(
                "Rate limit excedido",
                status_code=429,
                response=e.response.json()
            )
        raise APIError(
            f"Erro HTTP: {e.response.status_code}",
            status_code=e.response.status_code,
            response=e.response.json()
        )
```

---

## 9. Rate Limiting

### Implementar Rate Limiting no Cliente

```python
import time
from collections import deque

class RateLimiter:
    def __init__(self, max_requests: int, time_window: int):
        self.max_requests = max_requests
        self.time_window = time_window
        self.requests = deque()
    
    def wait_if_needed(self):
        now = time.time()
        
        # Remove requisições antigas
        while self.requests and self.requests[0] < now - self.time_window:
            self.requests.popleft()
        
        # Se atingiu limite, espera
        if len(self.requests) >= self.max_requests:
            sleep_time = self.time_window - (now - self.requests[0])
            if sleep_time > 0:
                time.sleep(sleep_time)
                self.requests.popleft()
        
        self.requests.append(time.time())

# Uso
limiter = RateLimiter(max_requests=10, time_window=60)  # 10 req/min

def fazer_requisicao(url):
    limiter.wait_if_needed()
    response = requests.get(url)
    return response.json()
```

### Respeitar Rate Limits do Servidor

```python
def fazer_requisicao_com_rate_limit(url):
    response = requests.get(url)
    
    # Verificar headers de rate limit
    if "X-RateLimit-Remaining" in response.headers:
        remaining = int(response.headers["X-RateLimit-Remaining"])
        if remaining == 0:
            reset_time = int(response.headers.get("X-RateLimit-Reset", 0))
            wait_time = reset_time - time.time()
            if wait_time > 0:
                time.sleep(wait_time)
    
    return response.json()
```

---

## 10. Timeouts

### Configurar Timeouts

```python
import requests

# Timeout global
response = requests.get(url, timeout=5)

# Timeout separado (connect, read)
response = requests.get(url, timeout=(3, 10))  # 3s connect, 10s read

# Timeout em sessão
session = requests.Session()
session.timeout = 5
response = session.get(url)
```

### Timeout Customizado

```python
from requests.adapters import HTTPAdapter
from urllib3.util.timeout import Timeout

class TimeoutHTTPAdapter(HTTPAdapter):
    def __init__(self, timeout=None, *args, **kwargs):
        self.timeout = timeout
        super().__init__(*args, **kwargs)
    
    def send(self, request, **kwargs):
        timeout = kwargs.get("timeout")
        if timeout is None:
            kwargs["timeout"] = self.timeout
        return super().send(request, **kwargs)

# Uso
session = requests.Session()
adapter = TimeoutHTTPAdapter(timeout=5)
session.mount("http://", adapter)
session.mount("https://", adapter)
```

---

## Resumo

Nesta aula você aprendeu:

- ✅ Protocolo HTTP
- ✅ Métodos HTTP (GET, POST, PUT, PATCH, DELETE)
- ✅ Status codes
- ✅ Headers HTTP
- ✅ Autenticação (Basic, Bearer, API Key)
- ✅ Formatos de dados (JSON, XML, Form)
- ✅ Retry logic
- ✅ Error handling
- ✅ Rate limiting
- ✅ Timeouts

## Próximos Passos

1. Complete os exercícios práticos
2. Revise os conceitos
3. Avance para a Aula 4.2: httpx

