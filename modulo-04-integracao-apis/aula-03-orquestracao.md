# Aula 4.3: Orquestração de APIs

## Objetivos

- Entender orquestração vs choreography
- Gerenciar estado em fluxos complexos
- Implementar orquestradores
- Tratar erros em fluxos multi-etapas
- Implementar idempotência
- Criar rollback logic

---

## 1. Orquestração vs Choreography

### Orquestração

Um **orquestrador central** coordena todas as chamadas.

```
Cliente → Orquestrador → API 1
                    → API 2
                    → API 3
```

**Vantagens:**
- Controle centralizado
- Fácil de debugar
- Lógica de negócio em um lugar

**Desvantagens:**
- Ponto único de falha
- Pode ser bottleneck

### Choreography

Cada serviço sabe o que fazer baseado em eventos.

```
Cliente → API 1 → Event → API 2 → Event → API 3
```

**Vantagens:**
- Desacoplado
- Escalável
- Resiliente

**Desvantagens:**
- Difícil de rastrear
- Lógica distribuída

---

## 2. Gerenciamento de Estado

### Estado em Orquestração

```python
from dataclasses import dataclass
from typing import Optional
from enum import Enum

class StatusOrquestracao(Enum):
    INICIADA = "iniciada"
    ETAPA1_CONCLUIDA = "etapa1_concluida"
    ETAPA2_CONCLUIDA = "etapa2_concluida"
    ETAPA3_CONCLUIDA = "etapa3_concluida"
    FALHA = "falha"
    CONCLUIDA = "concluida"

@dataclass
class EstadoOrquestracao:
    id: str
    status: StatusOrquestracao
    id_etapa1: Optional[str] = None
    id_etapa2: Optional[str] = None
    id_etapa3: Optional[str] = None
    erro: Optional[str] = None
```

### Persistir Estado

```python
from sqlalchemy.ext.asyncio import AsyncSession
from app.models import Orquestracao

async def salvar_estado(
    db: AsyncSession,
    estado: EstadoOrquestracao
):
    orquestracao = Orquestracao(
        id=estado.id,
        status=estado.status.value,
        id_etapa1=estado.id_etapa1,
        id_etapa2=estado.id_etapa2,
        id_etapa3=estado.id_etapa3,
        erro=estado.erro
    )
    db.add(orquestracao)
    await db.commit()
    return orquestracao
```

---

## 3. Orquestrador Básico

### Implementação Simples

```python
import httpx
from typing import Optional

class OrquestradorBasico:
    def __init__(self, base_url: str, token: str):
        self.base_url = base_url
        self.token = token
        self.client = httpx.AsyncClient(
            base_url=base_url,
            headers={"Authorization": f"Bearer {token}"}
        )
    
    async def executar_fluxo(self, dados_iniciais: dict) -> dict:
        # Etapa 1
        etapa1_response = await self.etapa1(dados_iniciais)
        id_etapa1 = etapa1_response.get("id")
        
        if not id_etapa1:
            raise ValueError("Etapa 1 falhou")
        
        # Etapa 2
        etapa2_response = await self.etapa2(id_etapa1, dados_iniciais)
        id_etapa2 = etapa2_response.get("id")
        
        if not id_etapa2:
            raise ValueError("Etapa 2 falhou")
        
        # Etapa 3
        etapa3_response = await self.etapa3(id_etapa1, id_etapa2, dados_iniciais)
        
        return {
            "id_etapa1": id_etapa1,
            "id_etapa2": id_etapa2,
            "resultado": etapa3_response
        }
    
    async def etapa1(self, dados: dict) -> dict:
        response = await self.client.post("/etapa1", json=dados)
        response.raise_for_status()
        return response.json()
    
    async def etapa2(self, id_etapa1: str, dados: dict) -> dict:
        payload = {"id_etapa1": id_etapa1, **dados}
        response = await self.client.post("/etapa2", json=payload)
        response.raise_for_status()
        return response.json()
    
    async def etapa3(self, id_etapa1: str, id_etapa2: str, dados: dict) -> dict:
        payload = {
            "id_etapa1": id_etapa1,
            "id_etapa2": id_etapa2,
            **dados
        }
        response = await self.client.post("/etapa3", json=payload)
        response.raise_for_status()
        return response.json()
```

---

## 4. Orquestrador com Estado

### Versão Melhorada

```python
from dataclasses import dataclass
from typing import Optional
import httpx

@dataclass
class EstadoOrquestracao:
    id: str
    id_etapa1: Optional[str] = None
    id_etapa2: Optional[str] = None
    id_etapa3: Optional[str] = None
    erro: Optional[str] = None

class OrquestradorComEstado:
    def __init__(self, base_url: str, token: str, db: AsyncSession):
        self.base_url = base_url
        self.token = token
        self.db = db
        self.client = httpx.AsyncClient(
            base_url=base_url,
            headers={"Authorization": f"Bearer {token}"}
        )
    
    async def executar_fluxo(self, dados_iniciais: dict) -> dict:
        estado = EstadoOrquestracao(id=str(uuid.uuid4()))
        
        try:
            # Etapa 1
            etapa1_response = await self.etapa1(dados_iniciais)
            estado.id_etapa1 = etapa1_response.get("id")
            await self.salvar_estado(estado)
            
            # Etapa 2
            etapa2_response = await self.etapa2(estado.id_etapa1, dados_iniciais)
            estado.id_etapa2 = etapa2_response.get("id")
            await self.salvar_estado(estado)
            
            # Etapa 3
            etapa3_response = await self.etapa3(
                estado.id_etapa1,
                estado.id_etapa2,
                dados_iniciais
            )
            estado.id_etapa3 = etapa3_response.get("id")
            await self.salvar_estado(estado)
            
            return {
                "id": estado.id,
                "resultado": etapa3_response
            }
        
        except Exception as e:
            estado.erro = str(e)
            await self.salvar_estado(estado)
            raise
    
    async def salvar_estado(self, estado: EstadoOrquestracao):
        # Salvar no banco de dados
        orquestracao = await self.db.get(Orquestracao, estado.id)
        if orquestracao:
            orquestracao.id_etapa1 = estado.id_etapa1
            orquestracao.id_etapa2 = estado.id_etapa2
            orquestracao.id_etapa3 = estado.id_etapa3
            orquestracao.erro = estado.erro
        else:
            orquestracao = Orquestracao(**estado.__dict__)
            self.db.add(orquestracao)
        
        await self.db.commit()
```

---

## 5. Tratamento de Erros

### Retry por Etapa

```python
import asyncio
from typing import Optional

class OrquestradorComRetry:
    async def executar_etapa_com_retry(
        self,
        etapa_func,
        max_tentativas: int = 3,
        *args,
        **kwargs
    ) -> Optional[dict]:
        for tentativa in range(max_tentativas):
            try:
                return await etapa_func(*args, **kwargs)
            except Exception as e:
                if tentativa == max_tentativas - 1:
                    raise
                
                await asyncio.sleep(2 ** tentativa)
                print(f"Tentativa {tentativa + 1} falhou, tentando novamente...")
        
        return None
    
    async def executar_fluxo(self, dados: dict) -> dict:
        # Etapa 1 com retry
        etapa1_response = await self.executar_etapa_com_retry(
            self.etapa1,
            max_tentativas=3,
            dados
        )
        
        if not etapa1_response:
            raise ValueError("Etapa 1 falhou após retries")
        
        # Continuar com outras etapas...
```

### Rollback Parcial

```python
class OrquestradorComRollback:
    async def executar_fluxo(self, dados: dict) -> dict:
        estado = EstadoOrquestracao(id=str(uuid.uuid4()))
        
        try:
            # Etapa 1
            etapa1_response = await self.etapa1(dados)
            estado.id_etapa1 = etapa1_response.get("id")
            await self.salvar_estado(estado)
            
            # Etapa 2
            etapa2_response = await self.etapa2(estado.id_etapa1, dados)
            estado.id_etapa2 = etapa2_response.get("id")
            await self.salvar_estado(estado)
            
            # Etapa 3
            etapa3_response = await self.etapa3(
                estado.id_etapa1,
                estado.id_etapa2,
                dados
            )
            estado.id_etapa3 = etapa3_response.get("id")
            await self.salvar_estado(estado)
            
            return {"id": estado.id, "resultado": etapa3_response}
        
        except Exception as e:
            # Rollback: tentar desfazer etapas anteriores
            await self.rollback(estado)
            raise
    
    async def rollback(self, estado: EstadoOrquestracao):
        # Desfazer na ordem inversa
        if estado.id_etapa3:
            try:
                await self.cancelar_etapa3(estado.id_etapa3)
            except:
                pass
        
        if estado.id_etapa2:
            try:
                await self.cancelar_etapa2(estado.id_etapa2)
            except:
                pass
        
        if estado.id_etapa1:
            try:
                await self.cancelar_etapa1(estado.id_etapa1)
            except:
                pass
```

---

## 6. Idempotência

### Por que Idempotência?

- Requisições podem ser duplicadas
- Retries podem criar duplicatas
- Cliente pode reenviar

### Implementação

```python
import hashlib
import json
from sqlalchemy.ext.asyncio import AsyncSession

class OrquestradorIdempotente:
    def __init__(self, db: AsyncSession):
        self.db = db
    
    def gerar_idempotency_key(self, dados: dict) -> str:
        """Gera chave de idempotência baseada nos dados."""
        dados_str = json.dumps(dados, sort_keys=True)
        return hashlib.md5(dados_str.encode()).hexdigest()
    
    async def executar_fluxo(self, dados: dict) -> dict:
        idempotency_key = self.gerar_idempotency_key(dados)
        
        # Verificar se já foi executado
        resultado_existente = await self.buscar_resultado(idempotency_key)
        if resultado_existente:
            return resultado_existente
        
        # Executar fluxo
        resultado = await self._executar_fluxo_interno(dados)
        
        # Salvar resultado
        await self.salvar_resultado(idempotency_key, resultado)
        
        return resultado
    
    async def buscar_resultado(self, idempotency_key: str) -> Optional[dict]:
        resultado = await self.db.execute(
            select(ResultadoOrquestracao).where(
                ResultadoOrquestracao.idempotency_key == idempotency_key
            )
        )
        return resultado.scalar_one_or_none()
    
    async def salvar_resultado(self, idempotency_key: str, resultado: dict):
        resultado_obj = ResultadoOrquestracao(
            idempotency_key=idempotency_key,
            resultado=resultado
        )
        self.db.add(resultado_obj)
        await self.db.commit()
```

---

## 7. Orquestrador Completo

### Implementação Final

```python
from typing import Optional, Dict, Any
import httpx
import uuid
from dataclasses import dataclass, field
from sqlalchemy.ext.asyncio import AsyncSession

@dataclass
class EstadoOrquestracao:
    id: str = field(default_factory=lambda: str(uuid.uuid4()))
    status: str = "iniciada"
    id_etapa1: Optional[str] = None
    id_etapa2: Optional[str] = None
    id_etapa3: Optional[str] = None
    resultado: Optional[Dict[str, Any]] = None
    erro: Optional[str] = None

class OrquestradorCompleto:
    def __init__(
        self,
        base_url: str,
        token: str,
        db: AsyncSession,
        max_retries: int = 3
    ):
        self.base_url = base_url
        self.token = token
        self.db = db
        self.max_retries = max_retries
        self.client = httpx.AsyncClient(
            base_url=base_url,
            headers={"Authorization": f"Bearer {token}"},
            timeout=30.0
        )
    
    async def executar_fluxo(self, dados: dict) -> dict:
        estado = EstadoOrquestracao()
        await self.salvar_estado(estado)
        
        try:
            # Etapa 1
            estado.id_etapa1 = await self.executar_etapa_com_retry(
                self.etapa1,
                dados
            )
            estado.status = "etapa1_concluida"
            await self.salvar_estado(estado)
            
            # Etapa 2
            estado.id_etapa2 = await self.executar_etapa_com_retry(
                self.etapa2,
                estado.id_etapa1,
                dados
            )
            estado.status = "etapa2_concluida"
            await self.salvar_estado(estado)
            
            # Etapa 3
            resultado = await self.executar_etapa_com_retry(
                self.etapa3,
                estado.id_etapa1,
                estado.id_etapa2,
                dados
            )
            estado.id_etapa3 = resultado.get("id")
            estado.resultado = resultado
            estado.status = "concluida"
            await self.salvar_estado(estado)
            
            return {
                "id": estado.id,
                "resultado": resultado
            }
        
        except Exception as e:
            estado.status = "falha"
            estado.erro = str(e)
            await self.salvar_estado(estado)
            
            # Tentar rollback
            await self.rollback(estado)
            
            raise
    
    async def executar_etapa_com_retry(
        self,
        etapa_func,
        *args,
        **kwargs
    ) -> str:
        for tentativa in range(self.max_retries):
            try:
                response = await etapa_func(*args, **kwargs)
                return response.get("id") or response
            except Exception as e:
                if tentativa == self.max_retries - 1:
                    raise
                await asyncio.sleep(2 ** tentativa)
    
    async def etapa1(self, dados: dict) -> dict:
        response = await self.client.post("/etapa1", json=dados)
        response.raise_for_status()
        return response.json()
    
    async def etapa2(self, id_etapa1: str, dados: dict) -> dict:
        payload = {"id_etapa1": id_etapa1, **dados}
        response = await self.client.post("/etapa2", json=payload)
        response.raise_for_status()
        return response.json()
    
    async def etapa3(
        self,
        id_etapa1: str,
        id_etapa2: str,
        dados: dict
    ) -> dict:
        payload = {
            "id_etapa1": id_etapa1,
            "id_etapa2": id_etapa2,
            **dados
        }
        response = await self.client.post("/etapa3", json=payload)
        response.raise_for_status()
        return response.json()
    
    async def salvar_estado(self, estado: EstadoOrquestracao):
        # Implementar salvamento no banco
        pass
    
    async def rollback(self, estado: EstadoOrquestracao):
        # Implementar rollback
        pass
    
    async def close(self):
        await self.client.aclose()
```

---

## 8. Circuit Breaker Pattern

### Implementação

```python
from enum import Enum
from dataclasses import dataclass
from datetime import datetime, timedelta

class CircuitState(Enum):
    CLOSED = "closed"      # Normal
    OPEN = "open"          # Bloqueado
    HALF_OPEN = "half_open"  # Testando

@dataclass
class CircuitBreaker:
    failure_threshold: int = 5
    timeout: int = 60  # segundos
    state: CircuitState = CircuitState.CLOSED
    failure_count: int = 0
    last_failure_time: Optional[datetime] = None
    
    def call(self, func, *args, **kwargs):
        if self.state == CircuitState.OPEN:
            if datetime.now() - self.last_failure_time > timedelta(seconds=self.timeout):
                self.state = CircuitState.HALF_OPEN
            else:
                raise Exception("Circuit breaker está aberto")
        
        try:
            result = func(*args, **kwargs)
            if self.state == CircuitState.HALF_OPEN:
                self.state = CircuitState.CLOSED
                self.failure_count = 0
            return result
        
        except Exception as e:
            self.failure_count += 1
            self.last_failure_time = datetime.now()
            
            if self.failure_count >= self.failure_threshold:
                self.state = CircuitState.OPEN
            
            raise

# Uso
circuit_breaker = CircuitBreaker()

async def fazer_requisicao_protegida(url: str):
    return circuit_breaker.call(
        lambda: httpx.get(url)
    )
```

---

## 9. Timeout e Cancelamento

### Timeout por Etapa

```python
import asyncio

class OrquestradorComTimeout:
    async def executar_etapa_com_timeout(
        self,
        etapa_func,
        timeout: float,
        *args,
        **kwargs
    ) -> dict:
        try:
            return await asyncio.wait_for(
                etapa_func(*args, **kwargs),
                timeout=timeout
            )
        except asyncio.TimeoutError:
            raise TimeoutError(f"Etapa excedeu timeout de {timeout}s")
    
    async def executar_fluxo(self, dados: dict) -> dict:
        # Cada etapa com timeout diferente
        etapa1 = await self.executar_etapa_com_timeout(
            self.etapa1,
            timeout=10.0,
            dados
        )
        
        etapa2 = await self.executar_etapa_com_timeout(
            self.etapa2,
            timeout=15.0,
            etapa1.get("id"),
            dados
        )
        
        # ...
```

### Cancelamento

```python
class OrquestradorCancelavel:
    def __init__(self):
        self.cancelado = False
    
    async def executar_fluxo(self, dados: dict) -> dict:
        # Verificar cancelamento antes de cada etapa
        if self.cancelado:
            raise CancelledError("Orquestração cancelada")
        
        etapa1 = await self.etapa1(dados)
        
        if self.cancelado:
            raise CancelledError("Orquestração cancelada")
        
        etapa2 = await self.etapa2(etapa1.get("id"), dados)
        
        # ...
    
    def cancelar(self):
        self.cancelado = True
```

---

## 10. Logging e Monitoramento

### Logging Estruturado

```python
import logging
from typing import Dict, Any

logger = logging.getLogger(__name__)

class OrquestradorComLogging:
    async def executar_fluxo(self, dados: dict) -> dict:
        estado_id = str(uuid.uuid4())
        
        logger.info(
            "Iniciando orquestração",
            extra={
                "estado_id": estado_id,
                "dados": dados
            }
        )
        
        try:
            # Etapa 1
            logger.debug(f"Executando etapa 1", extra={"estado_id": estado_id})
            etapa1 = await self.etapa1(dados)
            logger.info(
                "Etapa 1 concluída",
                extra={
                    "estado_id": estado_id,
                    "id_etapa1": etapa1.get("id")
                }
            )
            
            # Etapa 2
            logger.debug(f"Executando etapa 2", extra={"estado_id": estado_id})
            etapa2 = await self.etapa2(etapa1.get("id"), dados)
            logger.info(
                "Etapa 2 concluída",
                extra={
                    "estado_id": estado_id,
                    "id_etapa2": etapa2.get("id")
                }
            )
            
            # Etapa 3
            logger.debug(f"Executando etapa 3", extra={"estado_id": estado_id})
            resultado = await self.etapa3(
                etapa1.get("id"),
                etapa2.get("id"),
                dados
            )
            logger.info(
                "Orquestração concluída",
                extra={
                    "estado_id": estado_id,
                    "resultado": resultado
                }
            )
            
            return resultado
        
        except Exception as e:
            logger.error(
                "Orquestração falhou",
                extra={
                    "estado_id": estado_id,
                    "erro": str(e)
                },
                exc_info=True
            )
            raise
```

### Métricas

```python
from time import time

class OrquestradorComMetricas:
    async def executar_fluxo(self, dados: dict) -> dict:
        inicio = time()
        
        try:
            resultado = await self._executar_fluxo_interno(dados)
            
            duracao = time() - inicio
            self.registrar_metrica("orquestracao.duracao", duracao)
            self.registrar_metrica("orquestracao.sucesso", 1)
            
            return resultado
        
        except Exception as e:
            duracao = time() - inicio
            self.registrar_metrica("orquestracao.duracao", duracao)
            self.registrar_metrica("orquestracao.falha", 1)
            raise
    
    def registrar_metrica(self, nome: str, valor: float):
        # Enviar para sistema de métricas
        print(f"Métrica: {nome} = {valor}")
```

---

## Resumo

Nesta aula você aprendeu:

- ✅ Orquestração vs Choreography
- ✅ Gerenciamento de estado
- ✅ Implementar orquestradores
- ✅ Tratamento de erros
- ✅ Retry logic
- ✅ Rollback
- ✅ Idempotência
- ✅ Circuit breaker
- ✅ Timeout e cancelamento
- ✅ Logging e monitoramento

## Próximos Passos

1. Complete os exercícios práticos
2. Implemente o projeto do módulo
3. Revise os conceitos
4. Avance para o Módulo 5: Segurança e GCP

