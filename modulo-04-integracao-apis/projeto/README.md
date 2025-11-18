# Projeto do Módulo 4: Cliente de Múltiplas APIs

## Objetivo

Criar um sistema que integra com múltiplas APIs externas, demonstrando orquestração, retry logic e tratamento de erros.

## Especificação

### Requisitos Funcionais

1. **Integração com APIs Públicas**
   - Buscar dados de API de clima
   - Buscar dados de API de cotações
   - Agregar dados de múltiplas fontes

2. **Orquestração**
   - Fluxo que busca dados de múltiplas APIs
   - Combina resultados
   - Trata falhas individuais

3. **Resiliência**
   - Retry logic
   - Circuit breaker
   - Rate limiting
   - Timeout

### APIs Sugeridas

- **Clima**: OpenWeatherMap API (ou mock)
- **Cotações**: ExchangeRate API (ou mock)
- **CEP**: ViaCEP API

### Funcionalidades

1. **Buscar Dados Combinados**
   - Recebe localização e moeda
   - Busca clima e cotação em paralelo
   - Retorna dados agregados

2. **Orquestração de Dados**
   - Busca CEP
   - Busca clima do CEP
   - Busca cotação
   - Retorna tudo combinado

3. **Cache e Rate Limiting**
   - Cache de resultados
   - Rate limiting por API
   - Respeita limites das APIs

## Estrutura do Projeto

```
projeto/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── clients/
│   │   ├── clima_client.py
│   │   ├── cotacao_client.py
│   │   └── cep_client.py
│   ├── orchestrators/
│   │   └── dados_orchestrator.py
│   ├── services/
│   │   └── dados_service.py
│   ├── utils/
│   │   ├── retry.py
│   │   ├── circuit_breaker.py
│   │   └── rate_limiter.py
│   └── api/
│       └── v1/
│           └── endpoints/
│               └── dados.py
├── tests/
└── requirements.txt
```

## Critérios de Avaliação

- [ ] Clientes HTTP assíncronos implementados
- [ ] Orquestrador funcional
- [ ] Retry logic implementado
- [ ] Circuit breaker implementado
- [ ] Rate limiting implementado
- [ ] Tratamento de erros robusto
- [ ] Cache de resultados
- [ ] Testes escritos

## Dicas

1. Comece pelos clientes individuais
2. Implemente retry e circuit breaker
3. Crie orquestrador depois
4. Adicione cache por último
5. Teste com APIs reais ou mocks

## Entrega

1. Código completo
2. README explicando a solução
3. Exemplos de uso
4. Testes executando

Boa sorte! 🚀

