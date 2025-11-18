# Critérios de Avaliação - Projeto Final

## Rubrica de Avaliação

### 1. Funcionalidade (40 pontos)

#### Autenticação e Autorização (10 pontos)
- [ ] Sistema de login implementado (3 pontos)
- [ ] JWT tokens funcionando (3 pontos)
- [ ] Refresh tokens (2 pontos)
- [ ] Proteção de endpoints (2 pontos)

#### Integração Facta (15 pontos)
- [ ] Token Manager implementado (5 pontos)
- [ ] Facta Client funcional (5 pontos)
- [ ] Orquestração de 3 etapas (5 pontos)

#### Endpoints e Operações (10 pontos)
- [ ] Criar proposta (3 pontos)
- [ ] Consultar proposta (2 pontos)
- [ ] Consultar cliente (2 pontos)
- [ ] Cancelar proposta (2 pontos)
- [ ] Endpoint de combos (1 ponto)

#### Polling Service (5 pontos)
- [ ] Scheduler configurado (2 pontos)
- [ ] Atualização de status (2 pontos)
- [ ] Logging adequado (1 ponto)

### 2. Qualidade de Código (20 pontos)

#### Estrutura e Organização (8 pontos)
- [ ] Estrutura modular (2 pontos)
- [ ] Separação de responsabilidades (2 pontos)
- [ ] Nomenclatura clara (2 pontos)
- [ ] Organização de arquivos (2 pontos)

#### Clean Code (7 pontos)
- [ ] Funções pequenas e focadas (2 pontos)
- [ ] DRY (Don't Repeat Yourself) (2 pontos)
- [ ] Dependency Injection (2 pontos)
- [ ] Tratamento de erros adequado (1 ponto)

#### Documentação (5 pontos)
- [ ] Docstrings em funções principais (2 pontos)
- [ ] README completo (2 pontos)
- [ ] Comentários quando necessário (1 ponto)

### 3. Testes (20 pontos)

#### Cobertura (10 pontos)
- [ ] Cobertura > 80% (5 pontos)
- [ ] Cobertura > 90% (bônus +2 pontos)
- [ ] Cobertura de serviços críticos (3 pontos)

#### Qualidade dos Testes (10 pontos)
- [ ] Testes unitários (4 pontos)
- [ ] Testes de integração (3 pontos)
- [ ] Testes de API (2 pontos)
- [ ] Mocks adequados (1 ponto)

### 4. DevOps (10 pontos)

#### Docker (4 pontos)
- [ ] Dockerfile otimizado (2 pontos)
- [ ] Docker Compose configurado (2 pontos)

#### CI/CD (6 pontos)
- [ ] GitHub Actions configurado (2 pontos)
- [ ] Pipeline de CI funcionando (2 pontos)
- [ ] Deploy automático (2 pontos)

### 5. Segurança (10 pontos)

#### Implementação (6 pontos)
- [ ] Autenticação JWT (2 pontos)
- [ ] Password hashing (1 ponto)
- [ ] Validação de inputs (1 ponto)
- [ ] Security headers (1 ponto)
- [ ] Secrets no Secret Manager (1 ponto)

#### Boas Práticas (4 pontos)
- [ ] CORS configurado (1 ponto)
- [ ] Rate limiting (1 ponto)
- [ ] Logs sem informações sensíveis (1 ponto)
- [ ] HTTPS configurado (1 ponto)

## Nota Final

| Categoria | Pontos Máximos | Peso |
|-----------|----------------|------|
| Funcionalidade | 40 | 40% |
| Qualidade de Código | 20 | 20% |
| Testes | 20 | 20% |
| DevOps | 10 | 10% |
| Segurança | 10 | 10% |
| **Total** | **100** | **100%** |

## Níveis de Desempenho

### Excelente (90-100 pontos)
- Todas as funcionalidades implementadas
- Código de alta qualidade
- Testes abrangentes
- Deploy funcionando
- Documentação completa

### Bom (75-89 pontos)
- Maioria das funcionalidades implementadas
- Código bem estruturado
- Testes adequados
- Deploy configurado
- Documentação presente

### Satisfatório (60-74 pontos)
- Funcionalidades básicas implementadas
- Código funcional
- Alguns testes
- Docker configurado
- Documentação básica

### Insuficiente (< 60 pontos)
- Funcionalidades incompletas
- Código com problemas
- Poucos ou nenhum teste
- Deploy não configurado
- Documentação ausente

## Critérios de Desqualificação

O projeto será desqualificado se:
- Não compilar ou não executar
- Não tiver testes
- Não tiver README
- Código copiado sem atribuição
- Não seguir estrutura básica

## Bônus (até +10 pontos)

- [ ] Implementação de cache (Redis) (+3 pontos)
- [ ] Métricas e monitoramento (+2 pontos)
- [ ] Documentação OpenAPI completa (+2 pontos)
- [ ] Performance otimizada (< 200ms p95) (+2 pontos)
- [ ] Implementação de retry avançado (+1 ponto)

## Entrega

### O que entregar:
1. **Código fonte** (GitHub/GitLab)
2. **README.md** completo
3. **Relatório de cobertura** de testes
4. **URL da aplicação** (se deployado)
5. **Documentação** adicional (se houver)

### Prazo:
- Data limite: [Definir data]
- Extensão: Máximo 2 dias com justificativa

## Dicas para Boa Avaliação

1. **Comece cedo**: Não deixe para última hora
2. **Teste constantemente**: Escreva testes junto com código
3. **Documente**: Escreva README e docstrings
4. **Refatore**: Melhore código constantemente
5. **Peça feedback**: Mostre código para revisão
6. **Foque na qualidade**: Melhor código menor que código grande e ruim

Boa sorte! 🚀

