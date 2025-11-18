# Projeto do Módulo 1: Sistema de Processamento Assíncrono

## Objetivo

Criar um sistema completo que demonstre todos os conceitos aprendidos no módulo.

## Especificação

### Requisitos

1. **Sistema de Validação com Pydantic**
   - Modelos para diferentes tipos de dados
   - Validações customizadas
   - Tratamento de erros de validação

2. **Processamento Assíncrono**
   - Leitura assíncrona de arquivos
   - Processamento paralelo de dados
   - Uso de Semaphore para limitar concorrência

3. **Context Managers**
   - Gerenciamento de recursos
   - Logging estruturado
   - Tratamento de exceções

4. **Decorators**
   - Medição de tempo
   - Validação de entrada
   - Logging de execução

5. **Type Hints Completos**
   - Todas as funções com type hints
   - Validação com mypy

## Estrutura do Projeto

```
projeto/
├── models.py          # Modelos Pydantic
├── decorators.py      # Decorators customizados
├── context_managers.py # Context managers
├── processors.py      # Processamento assíncrono
├── main.py           # Ponto de entrada
└── requirements.txt  # Dependências
```

## Funcionalidades

### 1. Processar Arquivo CSV

- Ler arquivo CSV linha por linha (async)
- Validar cada linha com Pydantic
- Processar em paralelo (máx 5 simultâneos)
- Gerar relatório de processamento

### 2. Sistema de Cache

- Cache assíncrono com TTL
- Context manager para gerenciar cache
- Decorator para cache automático

### 3. Cliente HTTP Assíncrono

- Fazer múltiplas requisições em paralelo
- Tratamento de erros
- Retry logic
- Rate limiting com Semaphore

## Critérios de Avaliação

- [ ] Código com type hints completos
- [ ] Uso adequado de async/await
- [ ] Decorators funcionais
- [ ] Context managers implementados
- [ ] Validação com Pydantic
- [ ] Tratamento de erros robusto
- [ ] Código limpo e documentado
- [ ] Testes básicos

## Entrega

1. Código completo no repositório
2. README explicando a solução
3. Exemplos de uso
4. Testes unitários básicos

## Dicas

- Comece pelos modelos Pydantic
- Implemente context managers primeiro
- Adicione decorators gradualmente
- Teste cada componente isoladamente

Boa sorte! 🚀

