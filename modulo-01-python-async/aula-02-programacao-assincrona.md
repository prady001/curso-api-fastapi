# Aula 1.2: Programação Assíncrona

## Objetivos

- Entender o conceito de programação assíncrona
- Dominar async/await
- Trabalhar com asyncio
- Criar context managers assíncronos
- Usar generators assíncronos
- Implementar operações concorrentes

---

## 1. Conceitos Fundamentais

### Síncrono vs Assíncrono

**Código Síncrono:**
```python
import time

def tarefa_lenta():
    time.sleep(2)  # Bloqueia a execução
    return "Concluído"

print("Início")
resultado = tarefa_lenta()  # Espera 2 segundos
print(resultado)
print("Fim")
```

**Código Assíncrono:**
```python
import asyncio

async def tarefa_lenta():
    await asyncio.sleep(2)  # Não bloqueia
    return "Concluído"

async def main():
    print("Início")
    resultado = await tarefa_lenta()
    print(resultado)
    print("Fim")

asyncio.run(main())
```

### Por que Assíncrono?

- **I/O-bound operations**: Leitura de arquivos, requisições HTTP, banco de dados
- **Concorrência**: Executar múltiplas tarefas simultaneamente
- **Performance**: Não bloquear enquanto espera I/O

---

## 2. Async/Await

### Funções Assíncronas

```python
async def minha_funcao():
    return "Resultado"

# Chamar função assíncrona
resultado = await minha_funcao()
```

### Await

`await` pausa a execução da função até que a operação assíncrona complete.

```python
import asyncio

async def buscar_dados():
    await asyncio.sleep(1)  # Simula operação I/O
    return {"dados": "resultado"}

async def processar():
    dados = await buscar_dados()
    print(dados)

asyncio.run(processar())
```

### Múltiplas Tarefas

```python
import asyncio

async def tarefa(nome, tempo):
    print(f"{nome} iniciada")
    await asyncio.sleep(tempo)
    print(f"{nome} concluída")
    return f"Resultado de {nome}"

async def main():
    # Executar sequencialmente
    resultado1 = await tarefa("Tarefa 1", 1)
    resultado2 = await tarefa("Tarefa 2", 1)
    
    # Executar em paralelo
    resultado1, resultado2 = await asyncio.gather(
        tarefa("Tarefa 1", 1),
        tarefa("Tarefa 2", 1)
    )

asyncio.run(main())
```

---

## 3. asyncio Library

### Event Loop

O event loop gerencia a execução de código assíncrono.

```python
import asyncio

async def main():
    print("Hello")
    await asyncio.sleep(1)
    print("World")

# Criar e executar event loop
asyncio.run(main())
```

### asyncio.gather()

Executa múltiplas corrotinas em paralelo.

```python
import asyncio

async def buscar_usuario(id):
    await asyncio.sleep(0.5)
    return f"Usuario {id}"

async def main():
    usuarios = await asyncio.gather(
        buscar_usuario(1),
        buscar_usuario(2),
        buscar_usuario(3)
    )
    print(usuarios)  # ['Usuario 1', 'Usuario 2', 'Usuario 3']

asyncio.run(main())
```

### asyncio.create_task()

Cria uma task para execução concorrente.

```python
import asyncio

async def tarefa_longa():
    await asyncio.sleep(2)
    return "Concluído"

async def main():
    # Criar task
    task = asyncio.create_task(tarefa_longa())
    
    # Fazer outras coisas enquanto task executa
    print("Fazendo outras coisas...")
    await asyncio.sleep(1)
    
    # Aguardar task
    resultado = await task
    print(resultado)

asyncio.run(main())
```

### asyncio.wait_for()

Adiciona timeout a uma corrotina.

```python
import asyncio

async def tarefa_lenta():
    await asyncio.sleep(5)
    return "Concluído"

async def main():
    try:
        resultado = await asyncio.wait_for(tarefa_lenta(), timeout=2.0)
    except asyncio.TimeoutError:
        print("Tarefa excedeu o tempo limite")

asyncio.run(main())
```

---

## 4. Context Managers Assíncronos

### Async Context Manager

```python
import asyncio

class GerenciarRecurso:
    async def __aenter__(self):
        print("Abrindo recurso")
        await asyncio.sleep(0.1)  # Simula inicialização
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        print("Fechando recurso")
        await asyncio.sleep(0.1)  # Simula limpeza
        return False

async def main():
    async with GerenciarRecurso() as recurso:
        print("Usando recurso")
        await asyncio.sleep(1)

asyncio.run(main())
```

### contextlib.asynccontextmanager

```python
from contextlib import asynccontextmanager
import asyncio

@asynccontextmanager
async def gerenciar_conexao():
    print("Conectando...")
    conexao = "conexao_ativa"
    try:
        yield conexao
    finally:
        print("Desconectando...")

async def main():
    async with gerenciar_conexao() as conn:
        print(f"Usando {conn}")

asyncio.run(main())
```

---

## 5. Async Generators

### Generator Assíncrono

```python
import asyncio

async def gerar_numeros(limite):
    for i in range(limite):
        await asyncio.sleep(0.1)  # Simula operação assíncrona
        yield i

async def main():
    async for numero in gerar_numeros(5):
        print(numero)

asyncio.run(main())
```

### Uso Prático: Leitura Assíncrona de Arquivo

```python
import aiofiles
import asyncio

async def ler_arquivo_linha_por_linha(nome_arquivo):
    async with aiofiles.open(nome_arquivo, 'r') as arquivo:
        async for linha in arquivo:
            yield linha.strip()

async def main():
    async for linha in ler_arquivo_linha_por_linha("dados.txt"):
        print(linha)

asyncio.run(main())
```

---

## 6. Operações Concorrentes

### Semáforo (Semaphore)

Limita o número de operações concorrentes.

```python
import asyncio

async def fazer_requisicao(semaphore, id):
    async with semaphore:
        print(f"Requisição {id} iniciada")
        await asyncio.sleep(1)
        print(f"Requisição {id} concluída")

async def main():
    semaphore = asyncio.Semaphore(3)  # Máximo 3 concorrentes
    
    tasks = [
        fazer_requisicao(semaphore, i)
        for i in range(10)
    ]
    
    await asyncio.gather(*tasks)

asyncio.run(main())
```

### Queue Assíncrona

```python
import asyncio

async def produtor(queue):
    for i in range(5):
        await queue.put(i)
        print(f"Produzido: {i}")
        await asyncio.sleep(0.5)
    await queue.put(None)  # Sinal de fim

async def consumidor(queue):
    while True:
        item = await queue.get()
        if item is None:
            break
        print(f"Consumido: {item}")
        await asyncio.sleep(0.3)

async def main():
    queue = asyncio.Queue()
    
    await asyncio.gather(
        produtor(queue),
        consumidor(queue)
    )

asyncio.run(main())
```

---

## 7. Integração com Código Síncrono

### Executar Código Síncrono em Thread

```python
import asyncio
from concurrent.futures import ThreadPoolExecutor

def tarefa_sincrona():
    import time
    time.sleep(2)
    return "Concluído"

async def main():
    loop = asyncio.get_event_loop()
    
    # Executar em thread separada
    resultado = await loop.run_in_executor(
        None,  # Usa ThreadPoolExecutor padrão
        tarefa_sincrona
    )
    print(resultado)

asyncio.run(main())
```

### Executar Código Assíncrono de Função Síncrona

```python
import asyncio

async def tarefa_async():
    await asyncio.sleep(1)
    return "Concluído"

def funcao_sincrona():
    # Executar código assíncrono
    resultado = asyncio.run(tarefa_async())
    return resultado

print(funcao_sincrona())
```

---

## 8. Tratamento de Erros

### Try/Except em Código Assíncrono

```python
import asyncio

async def tarefa_com_erro():
    await asyncio.sleep(1)
    raise ValueError("Erro na tarefa")

async def main():
    try:
        await tarefa_com_erro()
    except ValueError as e:
        print(f"Erro capturado: {e}")

asyncio.run(main())
```

### Tratamento de Erros em gather()

```python
import asyncio

async def tarefa(id, falhar=False):
    await asyncio.sleep(0.5)
    if falhar:
        raise ValueError(f"Erro em tarefa {id}")
    return f"Tarefa {id} concluída"

async def main():
    # return_exceptions=True retorna exceções como resultados
    resultados = await asyncio.gather(
        tarefa(1),
        tarefa(2, falhar=True),
        tarefa(3),
        return_exceptions=True
    )
    
    for resultado in resultados:
        if isinstance(resultado, Exception):
            print(f"Erro: {resultado}")
        else:
            print(resultado)

asyncio.run(main())
```

---

## Resumo

Nesta aula você aprendeu:

- ✅ Conceitos de programação assíncrona
- ✅ async/await syntax
- ✅ asyncio library
- ✅ Context managers assíncronos
- ✅ Async generators
- ✅ Operações concorrentes
- ✅ Integração com código síncrono

## Próximos Passos

1. Complete os exercícios práticos
2. Implemente o projeto do módulo
3. Revise os conceitos
4. Avance para o Módulo 2: FastAPI

