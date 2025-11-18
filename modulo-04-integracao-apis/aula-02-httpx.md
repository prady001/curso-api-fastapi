# Aula 4.2: httpx (Cliente HTTP Assíncrono)

## Objetivos

- Entender httpx e suas vantagens
- Fazer requisições assíncronas
- Trabalhar com autenticação
- Implementar retry logic
- Tratar erros adequadamente
- Otimizar performance

---

## 1. Introdução ao httpx

### O que é httpx?

httpx é um cliente HTTP moderno para Python, com suporte completo a async/await.

### Vantagens sobre requests

- **Async/Await**: Suporte nativo para código assíncrono
- **HTTP/2**: Suporte a HTTP/2
- **Type Hints**: Type hints completos
- **Performance**: Mais rápido para requisições concorrentes
- **Compatibilidade**: API similar ao requests

### Instalação

```bash
pip install httpx
# Com HTTP/2
pip install httpx[http2]
```

---

## 2. Requisições Básicas

### GET Request

```python
import httpx

# Síncrono
response = httpx.get("https://api.example.com/users/1")
print(response.status_code)
print(response.json())

# Assíncrono
async def buscar_usuario(user_id: int):
    async with httpx.AsyncClient() as client:
        response = await client.get(f"https://api.example.com/users/{user_id}")
        return response.json()
```

### POST Request

```python
# Síncrono
response = httpx.post(
    "https://api.example.com/users",
    json={"name": "João", "email": "joao@example.com"}
)

# Assíncrono
async def criar_usuario(user_data: dict):
    async with httpx.AsyncClient() as client:
        response = await client.post(
            "https://api.example.com/users",
            json=user_data
        )
        return response.json()
```

### PUT e PATCH

```python
# PUT
async def atualizar_usuario(user_id: int, user_data: dict):
    async with httpx.AsyncClient() as client:
        response = await client.put(
            f"https://api.example.com/users/{user_id}",
            json=user_data
        )
        return response.json()

# PATCH
async def atualizar_parcial(user_id: int, user_data: dict):
    async with httpx.AsyncClient() as client:
        response = await client.patch(
            f"https://api.example.com/users/{user_id}",
            json=user_data
        )
        return response.json()
```

### DELETE

```python
async def deletar_usuario(user_id: int):
    async with httpx.AsyncClient() as client:
        response = await client.delete(f"https://api.example.com/users/{user_id}")
        return response.status_code == 204
```

---

## 3. Headers e Parâmetros

### Headers

```python
async def fazer_requisicao_com_headers():
    async with httpx.AsyncClient() as client:
        response = await client.get(
            "https://api.example.com/data",
            headers={
                "Authorization": "Bearer token123",
                "X-API-Key": "key123",
                "User-Agent": "MyApp/1.0"
            }
        )
        return response.json()
```

### Query Parameters

```python
async def buscar_com_filtros():
    async with httpx.AsyncClient() as client:
        response = await client.get(
            "https://api.example.com/users",
            params={
                "page": 1,
                "limit": 10,
                "status": "active"
            }
        )
        return response.json()
```

### Headers Padrão

```python
# Criar cliente com headers padrão
async with httpx.AsyncClient(
    headers={
        "Authorization": "Bearer token123",
        "Content-Type": "application/json"
    }
) as client:
    response = await client.get("https://api.example.com/data")
```

---

## 4. Autenticação

### Basic Authentication

```python
import httpx
import base64

async def fazer_requisicao_basic_auth():
    credentials = base64.b64encode(b"usuario:senha").decode()
    
    async with httpx.AsyncClient() as client:
        response = await client.get(
            "https://api.example.com/data",
            headers={"Authorization": f"Basic {credentials}"}
        )
        return response.json()
```

### Bearer Token

```python
async def fazer_requisicao_com_token(token: str):
    async with httpx.AsyncClient() as client:
        response = await client.get(
            "https://api.example.com/data",
            headers={"Authorization": f"Bearer {token}"}
        )
        return response.json()
```

### Auth Helper

```python
from httpx import Auth, Request, Response

class TokenAuth(Auth):
    def __init__(self, token: str):
        self.token = token
    
    def auth_flow(self, request: Request):
        request.headers["Authorization"] = f"Bearer {self.token}"
        yield request

# Uso
async with httpx.AsyncClient(auth=TokenAuth("token123")) as client:
    response = await client.get("https://api.example.com/data")
```

---

## 5. Timeouts e Retry

### Timeouts

```python
# Timeout global
async with httpx.AsyncClient(timeout=10.0) as client:
    response = await client.get("https://api.example.com/data")

# Timeout por requisição
async with httpx.AsyncClient() as client:
    response = await client.get(
        "https://api.example.com/data",
        timeout=5.0
    )

# Timeout detalhado
timeout = httpx.Timeout(5.0, connect=2.0, read=10.0)
async with httpx.AsyncClient(timeout=timeout) as client:
    response = await client.get("https://api.example.com/data")
```

### Retry Logic

```python
import asyncio
from typing import Optional

async def fazer_requisicao_com_retry(
    url: str,
    max_tentativas: int = 3,
    delay: float = 1.0
) -> Optional[dict]:
    async with httpx.AsyncClient(timeout=10.0) as client:
        for tentativa in range(max_tentativas):
            try:
                response = await client.get(url)
                response.raise_for_status()
                return response.json()
            
            except httpx.HTTPStatusError as e:
                if e.response.status_code in [429, 500, 502, 503, 504]:
                    if tentativa < max_tentativas - 1:
                        await asyncio.sleep(delay * (2 ** tentativa))
                        continue
                raise
            
            except httpx.RequestError as e:
                if tentativa < max_tentativas - 1:
                    await asyncio.sleep(delay * (2 ** tentativa))
                    continue
                raise
    
    return None
```

### Retry com Decorator

```python
from functools import wraps
import asyncio

def retry_async(max_attempts=3, delay=1.0, backoff=2.0):
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            for attempt in range(max_attempts):
                try:
                    return await func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts - 1:
                        raise
                    wait_time = delay * (backoff ** attempt)
                    await asyncio.sleep(wait_time)
        return wrapper
    return decorator

@retry_async(max_attempts=3, delay=1.0)
async def buscar_dados(url: str):
    async with httpx.AsyncClient() as client:
        response = await client.get(url)
        response.raise_for_status()
        return response.json()
```

---

## 6. Error Handling

### Tratamento de Erros

```python
import httpx

async def fazer_requisicao_segura(url: str):
    try:
        async with httpx.AsyncClient(timeout=10.0) as client:
            response = await client.get(url)
            response.raise_for_status()
            return response.json()
    
    except httpx.TimeoutException:
        print("Timeout na requisição")
        return None
    
    except httpx.ConnectError:
        print("Erro de conexão")
        return None
    
    except httpx.HTTPStatusError as e:
        if e.response.status_code == 404:
            print("Recurso não encontrado")
        elif e.response.status_code == 401:
            print("Não autenticado")
        elif e.response.status_code == 429:
            print("Rate limit excedido")
        else:
            print(f"Erro HTTP: {e.response.status_code}")
        return None
    
    except httpx.RequestError as e:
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

async def fazer_requisicao(url: str):
    try:
        async with httpx.AsyncClient() as client:
            response = await client.get(url)
            response.raise_for_status()
            return response.json()
    
    except httpx.HTTPStatusError as e:
        raise APIError(
            f"Erro HTTP: {e.response.status_code}",
            status_code=e.response.status_code,
            response=e.response.json() if e.response.headers.get("content-type") == "application/json" else None
        )
    
    except httpx.TimeoutException:
        raise APIError("Timeout na requisição")
    
    except httpx.RequestError as e:
        raise APIError(f"Erro na requisição: {str(e)}")
```

---

## 7. Requisições Concorrentes

### Múltiplas Requisições

```python
import asyncio
import httpx

async def buscar_multiplos_usuarios(user_ids: list[int]):
    async with httpx.AsyncClient() as client:
        tasks = [
            client.get(f"https://api.example.com/users/{user_id}")
            for user_id in user_ids
        ]
        responses = await asyncio.gather(*tasks)
        return [r.json() for r in responses]
```

### Com Tratamento de Erros

```python
async def buscar_multiplos_com_erro(user_ids: list[int]):
    async with httpx.AsyncClient() as client:
        tasks = [
            client.get(f"https://api.example.com/users/{user_id}")
            for user_id in user_ids
        ]
        responses = await asyncio.gather(*tasks, return_exceptions=True)
        
        resultados = []
        for response in responses:
            if isinstance(response, Exception):
                resultados.append(None)
            else:
                try:
                    response.raise_for_status()
                    resultados.append(response.json())
                except:
                    resultados.append(None)
        
        return resultados
```

### Com Limite de Concorrência

```python
import asyncio
from asyncio import Semaphore

async def buscar_com_limite(urls: list[str], max_concurrent: int = 5):
    semaphore = Semaphore(max_concurrent)
    
    async def buscar_com_semaphore(url: str):
        async with semaphore:
            async with httpx.AsyncClient() as client:
                response = await client.get(url)
                return response.json()
    
    tasks = [buscar_com_semaphore(url) for url in urls]
    return await asyncio.gather(*tasks)
```

---

## 8. Streaming

### Stream de Resposta

```python
async def baixar_arquivo_grande(url: str, destino: str):
    async with httpx.AsyncClient() as client:
        async with client.stream("GET", url) as response:
            response.raise_for_status()
            
            with open(destino, "wb") as f:
                async for chunk in response.aiter_bytes():
                    f.write(chunk)
```

### Stream de Request

```python
async def enviar_arquivo_grande(url: str, arquivo_path: str):
    async def gerar_chunks():
        with open(arquivo_path, "rb") as f:
            while True:
                chunk = f.read(8192)  # 8KB chunks
                if not chunk:
                    break
                yield chunk
    
    async with httpx.AsyncClient() as client:
        response = await client.post(
            url,
            content=gerar_chunks()
        )
        return response.json()
```

---

## 9. Cliente Reutilizável

### Cliente como Classe

```python
class APIClient:
    def __init__(self, base_url: str, token: str):
        self.base_url = base_url
        self.token = token
        self.client = httpx.AsyncClient(
            base_url=base_url,
            headers={"Authorization": f"Bearer {token}"},
            timeout=10.0
        )
    
    async def get(self, endpoint: str, **kwargs):
        response = await self.client.get(endpoint, **kwargs)
        response.raise_for_status()
        return response.json()
    
    async def post(self, endpoint: str, **kwargs):
        response = await self.client.post(endpoint, **kwargs)
        response.raise_for_status()
        return response.json()
    
    async def close(self):
        await self.client.aclose()
    
    async def __aenter__(self):
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        await self.close()

# Uso
async with APIClient("https://api.example.com", "token123") as api:
    usuarios = await api.get("/users")
    novo_usuario = await api.post("/users", json={"name": "João"})
```

---

## 10. Performance e Otimização

### Connection Pooling

```python
# httpx gerencia connection pooling automaticamente
# Mas você pode configurar limites

async with httpx.AsyncClient(
    limits=httpx.Limits(
        max_keepalive_connections=20,
        max_connections=100
    )
) as client:
    # Requisições reutilizam conexões
    pass
```

### HTTP/2

```python
# Instalar: pip install httpx[http2]

async with httpx.AsyncClient(http2=True) as client:
    response = await client.get("https://api.example.com/data")
    # Usa HTTP/2 se disponível
```

### Compressão

```python
async with httpx.AsyncClient() as client:
    response = await client.get(
        "https://api.example.com/data",
        headers={"Accept-Encoding": "gzip, deflate, br"}
    )
    # Resposta pode vir comprimida
```

---

## Resumo

Nesta aula você aprendeu:

- ✅ Requisições básicas com httpx
- ✅ Headers e parâmetros
- ✅ Autenticação
- ✅ Timeouts e retry
- ✅ Error handling
- ✅ Requisições concorrentes
- ✅ Streaming
- ✅ Cliente reutilizável
- ✅ Otimização de performance

## Próximos Passos

1. Complete os exercícios práticos
2. Revise os conceitos
3. Avance para a Aula 4.3: Orquestração

