# Aula 5.1: Autenticação JWT

## Objetivos

- Entender JWT (JSON Web Tokens)
- Implementar autenticação JWT
- Usar OAuth2 com FastAPI
- Implementar token refresh
- Gerenciar senhas com bcrypt
- Criar sistema de roles e permissões

---

## 1. Introdução ao JWT

### O que é JWT?

JWT (JSON Web Token) é um padrão para transmitir informações de forma segura entre partes como um objeto JSON.

### Estrutura do JWT

```
header.payload.signature
```

**Header:**
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

**Payload:**
```json
{
  "sub": "user123",
  "exp": 1609459200,
  "iat": 1609455600
}
```

**Signature:**
```
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secret
)
```

### Vantagens

- **Stateless**: Não precisa armazenar no servidor
- **Escalável**: Funciona bem em múltiplos servidores
- **Portável**: Pode ser usado em diferentes domínios
- **Compacto**: Pequeno tamanho

---

## 2. Instalação e Configuração

### Instalação

```bash
pip install python-jose[cryptography] passlib[bcrypt]
```

### Configuração

```python
from jose import JWTError, jwt
from passlib.context import CryptContext
from datetime import datetime, timedelta

# Configuração
SECRET_KEY = "sua-chave-secreta-super-segura"  # Em produção, use variável de ambiente
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30

# Password hashing
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
```

---

## 3. Password Hashing

### Hash de Senha

```python
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def hash_password(password: str) -> str:
    """Gera hash da senha."""
    return pwd_context.hash(password)

def verify_password(plain_password: str, hashed_password: str) -> bool:
    """Verifica se senha está correta."""
    return pwd_context.verify(plain_password, hashed_password)

# Uso
senha_hash = hash_password("minhasenha123")
is_valid = verify_password("minhasenha123", senha_hash)  # True
```

### Exemplo Completo

```python
from sqlalchemy import Column, Integer, String
from app.database import Base

class Usuario(Base):
    __tablename__ = "usuarios"
    
    id = Column(Integer, primary_key=True)
    username = Column(String(50), unique=True, nullable=False)
    email = Column(String(255), unique=True, nullable=False)
    hashed_password = Column(String(255), nullable=False)
    
    def set_password(self, password: str):
        """Define senha do usuário."""
        self.hashed_password = hash_password(password)
    
    def check_password(self, password: str) -> bool:
        """Verifica senha do usuário."""
        return verify_password(password, self.hashed_password)
```

---

## 4. Criar e Validar JWT

### Criar Token

```python
from datetime import datetime, timedelta
from jose import jwt

def create_access_token(data: dict, expires_delta: timedelta = None) -> str:
    """Cria token JWT."""
    to_encode = data.copy()
    
    if expires_delta:
        expire = datetime.utcnow() + expires_delta
    else:
        expire = datetime.utcnow() + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    
    to_encode.update({"exp": expire})
    encoded_jwt = jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
    
    return encoded_jwt

# Uso
token = create_access_token(data={"sub": "user123"})
```

### Validar Token

```python
from jose import JWTError, jwt

def decode_token(token: str) -> dict:
    """Decodifica e valida token JWT."""
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        return payload
    except JWTError:
        raise ValueError("Token inválido")

# Uso
try:
    payload = decode_token(token)
    user_id = payload.get("sub")
except ValueError as e:
    print(f"Erro: {e}")
```

### Token com Expiração

```python
def create_access_token(data: dict, expires_delta: timedelta = None) -> str:
    to_encode = data.copy()
    
    if expires_delta:
        expire = datetime.utcnow() + expires_delta
    else:
        expire = datetime.utcnow() + timedelta(minutes=30)
    
    to_encode.update({
        "exp": expire,
        "iat": datetime.utcnow(),  # Issued at
        "type": "access"
    })
    
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
```

---

## 5. OAuth2 com FastAPI

### OAuth2PasswordBearer

```python
from fastapi import FastAPI, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from jose import JWTError, jwt

app = FastAPI()

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="auth/token")

async def get_current_user(token: str = Depends(oauth2_scheme)):
    """Valida token e retorna usuário."""
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Não foi possível validar credenciais",
        headers={"WWW-Authenticate": "Bearer"},
    )
    
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        username: str = payload.get("sub")
        if username is None:
            raise credentials_exception
    except JWTError:
        raise credentials_exception
    
    # Buscar usuário no banco
    user = await get_user_by_username(username)
    if user is None:
        raise credentials_exception
    
    return user

@app.get("/protected/")
async def protected_route(current_user: Usuario = Depends(get_current_user)):
    return {"message": f"Olá {current_user.username}"}
```

### Endpoint de Login

```python
@app.post("/auth/token")
async def login(form_data: OAuth2PasswordRequestForm = Depends()):
    """Endpoint de login."""
    # Verificar usuário
    user = await authenticate_user(form_data.username, form_data.password)
    if not user:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Credenciais inválidas",
            headers={"WWW-Authenticate": "Bearer"},
        )
    
    # Criar token
    access_token_expires = timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    access_token = create_access_token(
        data={"sub": user.username},
        expires_delta=access_token_expires
    )
    
    return {
        "access_token": access_token,
        "token_type": "bearer",
        "expires_in": ACCESS_TOKEN_EXPIRE_MINUTES * 60
    }

async def authenticate_user(username: str, password: str):
    """Autentica usuário."""
    user = await get_user_by_username(username)
    if not user:
        return False
    if not verify_password(password, user.hashed_password):
        return False
    return user
```

---

## 6. Token Refresh

### Refresh Token

```python
def create_refresh_token(data: dict) -> str:
    """Cria refresh token (válido por mais tempo)."""
    to_encode = data.copy()
    expire = datetime.utcnow() + timedelta(days=7)  # 7 dias
    to_encode.update({
        "exp": expire,
        "type": "refresh"
    })
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

@app.post("/auth/refresh")
async def refresh_token(refresh_token: str):
    """Renova access token usando refresh token."""
    try:
        payload = jwt.decode(refresh_token, SECRET_KEY, algorithms=[ALGORITHM])
        
        if payload.get("type") != "refresh":
            raise HTTPException(status_code=401, detail="Token inválido")
        
        username = payload.get("sub")
        if username is None:
            raise HTTPException(status_code=401, detail="Token inválido")
        
        # Criar novo access token
        access_token = create_access_token(data={"sub": username})
        
        return {
            "access_token": access_token,
            "token_type": "bearer"
        }
    
    except JWTError:
        raise HTTPException(status_code=401, detail="Token inválido")
```

### Login com Refresh Token

```python
@app.post("/auth/token")
async def login(form_data: OAuth2PasswordRequestForm = Depends()):
    user = await authenticate_user(form_data.username, form_data.password)
    if not user:
        raise HTTPException(status_code=401, detail="Credenciais inválidas")
    
    # Access token
    access_token = create_access_token(data={"sub": user.username})
    
    # Refresh token
    refresh_token = create_refresh_token(data={"sub": user.username})
    
    return {
        "access_token": access_token,
        "refresh_token": refresh_token,
        "token_type": "bearer"
    }
```

---

## 7. Roles e Permissões

### Sistema de Roles

```python
from enum import Enum
from typing import List

class Role(str, Enum):
    ADMIN = "admin"
    USER = "user"
    MODERATOR = "moderator"

class Usuario(Base):
    __tablename__ = "usuarios"
    
    id = Column(Integer, primary_key=True)
    username = Column(String(50), unique=True)
    role = Column(String(20), default=Role.USER.value)
    
    def has_role(self, required_roles: List[Role]) -> bool:
        """Verifica se usuário tem uma das roles necessárias."""
        return Role(self.role) in required_roles
```

### Dependency para Roles

```python
from fastapi import Depends, HTTPException, status

def require_role(*required_roles: Role):
    """Dependency que verifica role do usuário."""
    def role_checker(current_user: Usuario = Depends(get_current_user)):
        if not current_user.has_role(list(required_roles)):
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail="Permissão insuficiente"
            )
        return current_user
    return role_checker

# Uso
@app.delete("/users/{user_id}")
async def delete_user(
    user_id: int,
    current_user: Usuario = Depends(require_role(Role.ADMIN))
):
    # Apenas admins podem deletar
    return {"message": "Usuário deletado"}
```

### Permissões Granulares

```python
from typing import List

class Permission(str, Enum):
    READ_USERS = "read:users"
    WRITE_USERS = "write:users"
    DELETE_USERS = "delete:users"
    READ_POSTS = "read:posts"
    WRITE_POSTS = "write:posts"

class Usuario(Base):
    __tablename__ = "usuarios"
    
    id = Column(Integer, primary_key=True)
    username = Column(String(50))
    permissions = Column(JSON, default=[])  # Lista de permissões
    
    def has_permission(self, permission: Permission) -> bool:
        """Verifica se usuário tem permissão."""
        return permission.value in self.permissions

def require_permission(permission: Permission):
    """Dependency que verifica permissão."""
    def permission_checker(current_user: Usuario = Depends(get_current_user)):
        if not current_user.has_permission(permission):
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Permissão necessária: {permission.value}"
            )
        return current_user
    return permission_checker

# Uso
@app.delete("/users/{user_id}")
async def delete_user(
    user_id: int,
    current_user: Usuario = Depends(require_permission(Permission.DELETE_USERS))
):
    return {"message": "Usuário deletado"}
```

---

## 8. Token em Cookies

### Set Cookie

```python
from fastapi import Response

@app.post("/auth/token")
async def login(
    form_data: OAuth2PasswordRequestForm = Depends(),
    response: Response = None
):
    user = await authenticate_user(form_data.username, form_data.password)
    if not user:
        raise HTTPException(status_code=401, detail="Credenciais inválidas")
    
    access_token = create_access_token(data={"sub": user.username})
    
    # Set cookie
    response.set_cookie(
        key="access_token",
        value=access_token,
        httponly=True,  # Não acessível via JavaScript
        secure=True,    # Apenas HTTPS
        samesite="lax",
        max_age=1800    # 30 minutos
    )
    
    return {"message": "Login realizado com sucesso"}
```

### Ler Cookie

```python
from fastapi import Cookie

@app.get("/protected/")
async def protected_route(
    access_token: str = Cookie(None)
):
    if not access_token:
        raise HTTPException(status_code=401, detail="Não autenticado")
    
    try:
        payload = jwt.decode(access_token, SECRET_KEY, algorithms=[ALGORITHM])
        username = payload.get("sub")
        return {"username": username}
    except JWTError:
        raise HTTPException(status_code=401, detail="Token inválido")
```

---

## 9. Blacklist de Tokens

### Implementação

```python
from sqlalchemy import Column, String, DateTime
from datetime import datetime

class TokenBlacklist(Base):
    __tablename__ = "token_blacklist"
    
    token = Column(String(500), primary_key=True)
    blacklisted_at = Column(DateTime, default=datetime.utcnow)

async def blacklist_token(db: AsyncSession, token: str):
    """Adiciona token à blacklist."""
    blacklisted = TokenBlacklist(token=token)
    db.add(blacklisted)
    await db.commit()

async def is_token_blacklisted(db: AsyncSession, token: str) -> bool:
    """Verifica se token está na blacklist."""
    result = await db.execute(
        select(TokenBlacklist).where(TokenBlacklist.token == token)
    )
    return result.scalar_one_or_none() is not None

async def get_current_user(
    token: str = Depends(oauth2_scheme),
    db: AsyncSession = Depends(get_db)
):
    """Valida token (verifica blacklist também)."""
    # Verificar blacklist
    if await is_token_blacklisted(db, token):
        raise HTTPException(status_code=401, detail="Token revogado")
    
    # Validar token normalmente
    # ...
```

### Logout

```python
@app.post("/auth/logout")
async def logout(
    current_user: Usuario = Depends(get_current_user),
    token: str = Depends(oauth2_scheme),
    db: AsyncSession = Depends(get_db)
):
    """Revoga token (adiciona à blacklist)."""
    await blacklist_token(db, token)
    return {"message": "Logout realizado com sucesso"}
```

---

## 10. Segurança Avançada

### Rate Limiting de Login

```python
from collections import defaultdict
from datetime import datetime, timedelta

class LoginRateLimiter:
    def __init__(self, max_attempts: int = 5, window: int = 300):
        self.max_attempts = max_attempts
        self.window = window
        self.attempts = defaultdict(list)
    
    def check_limit(self, username: str) -> bool:
        """Verifica se pode tentar login."""
        now = datetime.utcnow()
        user_attempts = self.attempts[username]
        
        # Remove tentativas antigas
        user_attempts[:] = [
            attempt for attempt in user_attempts
            if now - attempt < timedelta(seconds=self.window)
        ]
        
        if len(user_attempts) >= self.max_attempts:
            return False
        
        user_attempts.append(now)
        return True

rate_limiter = LoginRateLimiter()

@app.post("/auth/token")
async def login(form_data: OAuth2PasswordRequestForm = Depends()):
    # Verificar rate limit
    if not rate_limiter.check_limit(form_data.username):
        raise HTTPException(
            status_code=429,
            detail="Muitas tentativas de login. Tente novamente mais tarde."
        )
    
    # Autenticar normalmente
    # ...
```

### Token Rotation

```python
def create_token_pair(username: str) -> dict:
    """Cria par de tokens (access + refresh)."""
    access_token = create_access_token(
        data={"sub": username, "type": "access"},
        expires_delta=timedelta(minutes=15)
    )
    
    refresh_token = create_refresh_token(
        data={"sub": username, "type": "refresh"}
    )
    
    return {
        "access_token": access_token,
        "refresh_token": refresh_token
    }

@app.post("/auth/refresh")
async def refresh_token(refresh_token: str, db: AsyncSession = Depends(get_db)):
    """Renova tokens (rota refresh token também)."""
    try:
        payload = jwt.decode(refresh_token, SECRET_KEY, algorithms=[ALGORITHM])
        
        if payload.get("type") != "refresh":
            raise HTTPException(status_code=401, detail="Token inválido")
        
        username = payload.get("sub")
        
        # Revogar refresh token antigo
        await blacklist_token(db, refresh_token)
        
        # Criar novo par de tokens
        tokens = create_token_pair(username)
        
        return tokens
    
    except JWTError:
        raise HTTPException(status_code=401, detail="Token inválido")
```

---

## Resumo

Nesta aula você aprendeu:

- ✅ JWT (estrutura e uso)
- ✅ Password hashing com bcrypt
- ✅ Criar e validar tokens
- ✅ OAuth2 com FastAPI
- ✅ Token refresh
- ✅ Roles e permissões
- ✅ Cookies para tokens
- ✅ Blacklist de tokens
- ✅ Segurança avançada (rate limiting, token rotation)

## Próximos Passos

1. Complete os exercícios práticos
2. Revise os conceitos
3. Avance para a Aula 5.2: Segurança de APIs

