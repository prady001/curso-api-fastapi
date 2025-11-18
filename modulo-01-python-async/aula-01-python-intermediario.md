# Aula 1.1: Python Intermediário-Avançado

## Objetivos

- Dominar type hints e type checking
- Entender e criar decorators
- Trabalhar com context managers
- Usar generators e iterators
- Validar dados com Pydantic
- Tratar exceções de forma avançada

---

## 1. Type Hints e Type Checking

### O que são Type Hints?

Type hints são anotações que indicam os tipos esperados de variáveis, parâmetros e retornos de funções.

```python
# Sem type hints
def calcular_total(preco, quantidade):
    return preco * quantidade

# Com type hints
def calcular_total(preco: float, quantidade: int) -> float:
    return preco * quantidade
```

### Tipos Básicos

```python
# Tipos primitivos
nome: str = "João"
idade: int = 30
altura: float = 1.75
ativo: bool = True

# Tipos compostos
numeros: list[int] = [1, 2, 3]
dados: dict[str, int] = {"a": 1, "b": 2}
opcional: int | None = None  # Python 3.10+
```

### Tipos Avançados

```python
from typing import Optional, List, Dict, Union, Any, Callable

# Optional (pode ser None)
def buscar_usuario(id: int) -> Optional[str]:
    if id > 0:
        return f"Usuario {id}"
    return None

# List e Dict
def processar_items(items: List[str]) -> Dict[str, int]:
    return {item: len(item) for item in items}

# Union (múltiplos tipos)
def processar(valor: Union[str, int]) -> str:
    return str(valor)

# Callable (funções)
def aplicar_funcao(func: Callable[[int], int], valor: int) -> int:
    return func(valor)
```

### Type Checking com mypy

```bash
# Instalar mypy
pip install mypy

# Verificar tipos
mypy arquivo.py
```

### Exercício Prático

Crie uma função com type hints que:
1. Recebe uma lista de números
2. Retorna um dicionário com soma, média, máximo e mínimo

---

## 2. Decorators

### O que são Decorators?

Decorators são funções que modificam o comportamento de outras funções.

### Decorator Simples

```python
def meu_decorator(func):
    def wrapper():
        print("Antes da função")
        func()
        print("Depois da função")
    return wrapper

@meu_decorator
def dizer_ola():
    print("Olá!")

dizer_ola()
# Saída:
# Antes da função
# Olá!
# Depois da função
```

### Decorator com Argumentos

```python
def repetir(vezes: int):
    def decorator(func):
        def wrapper(*args, **kwargs):
            for _ in range(vezes):
                func(*args, **kwargs)
        return wrapper
    return decorator

@repetir(vezes=3)
def dizer_ola():
    print("Olá!")

dizer_ola()
# Saída:
# Olá!
# Olá!
# Olá!
```

### Decorator com functools.wraps

```python
from functools import wraps

def medir_tempo(func):
    @wraps(func)  # Preserva metadados da função original
    def wrapper(*args, **kwargs):
        import time
        inicio = time.time()
        resultado = func(*args, **kwargs)
        fim = time.time()
        print(f"{func.__name__} levou {fim - inicio:.2f} segundos")
        return resultado
    return wrapper

@medir_tempo
def processar_dados():
    import time
    time.sleep(1)
    return "Processado"

processar_dados()
```

### Decorator de Classe

```python
def singleton(cls):
    instances = {}
    def get_instance(*args, **kwargs):
        if cls not in instances:
            instances[cls] = cls(*args, **kwargs)
        return instances[cls]
    return get_instance

@singleton
class Configuracao:
    def __init__(self):
        self.valor = "config"
```

### Exercício Prático

Crie um decorator que:
1. Valida se um argumento é positivo
2. Retorna erro se não for
3. Loga a execução da função

---

## 3. Context Managers

### O que são Context Managers?

Context managers garantem que recursos sejam liberados corretamente, mesmo em caso de erro.

### Usando with

```python
# Sem context manager
arquivo = open("dados.txt", "r")
conteudo = arquivo.read()
arquivo.close()  # Pode ser esquecido!

# Com context manager
with open("dados.txt", "r") as arquivo:
    con teudo = arquivo.read()
# Arquivo é fechado automaticamente
```

### Criando Context Manager

```python
from contextlib import contextmanager

@contextmanager
def gerenciar_recurso():
    print("Abrindo recurso")
    recurso = "recurso_aberto"
    try:
        yield recurso
    finally:
        print("Fechando recurso")

# Uso
with gerenciar_recurso() as r:
    print(f"Usando {r}")
```

### Context Manager como Classe

```python
class GerenciarArquivo:
    def __init__(self, nome_arquivo, modo):
        self.nome_arquivo = nome_arquivo
        self.modo = modo
        self.arquivo = None
    
    def __enter__(self):
        self.arquivo = open(self.nome_arquivo, self.modo)
        return self.arquivo
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        if self.arquivo:
            self.arquivo.close()
        return False  # Não suprime exceções

# Uso
with GerenciarArquivo("dados.txt", "r") as arquivo:
    conteudo = arquivo.read()
```

### Exercício Prático

Crie um context manager que:
1. Conecta a um banco de dados
2. Executa uma query
3. Fecha a conexão automaticamente

---

## 4. Generators e Iterators

### Generators

Generators são funções que retornam um iterator usando `yield`.

```python
def contador_infinito():
    i = 0
    while True:
        yield i
        i += 1

# Uso
gen = contador_infinito()
print(next(gen))  # 0
print(next(gen))  # 1
print(next(gen))  # 2
```

### Generator Expression

```python
# List comprehension (cria lista completa)
quadrados = [x**2 for x in range(10)]

# Generator expression (lazy evaluation)
quadrados_gen = (x**2 for x in range(10))

# Mais eficiente em memória
for quadrado in quadrados_gen:
    print(quadrado)
```

### Iterator Customizado

```python
class Contador:
    def __init__(self, limite):
        self.limite = limite
        self.atual = 0
    
    def __iter__(self):
        return self
    
    def __next__(self):
        if self.atual < self.limite:
            self.atual += 1
            return self.atual
        raise StopIteration

# Uso
for numero in Contador(5):
    print(numero)  # 1, 2, 3, 4, 5
```

### Exercício Prático

Crie um generator que:
1. Lê um arquivo linha por linha
2. Processa cada linha
3. Yields o resultado processado

---

## 5. Pydantic para Validação

### O que é Pydantic?

Pydantic é uma biblioteca para validação de dados usando type hints.

### Instalação

```bash
pip install pydantic
```

### Modelo Básico

```python
from pydantic import BaseModel, Field, validator

class Usuario(BaseModel):
    nome: str
    idade: int = Field(gt=0, le=120)  # maior que 0, menor ou igual a 120
    email: str
    
    @validator('email')
    def validar_email(cls, v):
        if '@' not in v:
            raise ValueError('Email inválido')
        return v

# Uso
usuario = Usuario(nome="João", idade=30, email="joao@example.com")
print(usuario.nome)  # João
```

### Validação de Dados

```python
from pydantic import ValidationError

try:
    usuario = Usuario(nome="João", idade=-5, email="invalido")
except ValidationError as e:
    print(e.json())
```

### Settings com Pydantic

```python
from pydantic import BaseSettings

class Configuracao(BaseSettings):
    database_url: str
    api_key: str
    debug: bool = False
    
    class Config:
        env_file = ".env"

config = Configuracao()
```

### Exercício Prático

Crie um modelo Pydantic para:
1. Validar dados de uma proposta
2. Incluir validações customizadas
3. Usar Field para constraints

---

## 6. Exception Handling Avançado

### Try/Except/Finally

```python
def processar_dados():
    try:
        # Código que pode gerar erro
        resultado = 10 / 0
    except ZeroDivisionError:
        print("Divisão por zero!")
    except Exception as e:
        print(f"Erro genérico: {e}")
    finally:
        print("Sempre executa")

processar_dados()
```

### Exceções Customizadas

```python
class ErroValidacao(Exception):
    """Exceção para erros de validação"""
    pass

class ErroAPI(Exception):
    """Exceção para erros de API"""
    def __init__(self, mensagem: str, status_code: int):
        self.mensagem = mensagem
        self.status_code = status_code
        super().__init__(self.mensagem)

# Uso
raise ErroAPI("API indisponível", 503)
```

### Context Manager para Exceções

```python
from contextlib import suppress

# Suprime exceções específicas
with suppress(FileNotFoundError):
    arquivo = open("inexistente.txt")
    # Não gera erro se arquivo não existir
```

### Exercício Prático

Crie um sistema de tratamento de erros que:
1. Define exceções customizadas
2. Trata diferentes tipos de erro
3. Loga erros apropriadamente

---

## Resumo

Nesta aula você aprendeu:

- ✅ Type hints para documentar tipos
- ✅ Decorators para modificar funções
- ✅ Context managers para gerenciar recursos
- ✅ Generators para lazy evaluation
- ✅ Pydantic para validação de dados
- ✅ Exception handling avançado

## Próximos Passos

1. Complete os exercícios práticos
2. Revise os conceitos
3. Avance para a Aula 1.2: Programação Assíncrona

