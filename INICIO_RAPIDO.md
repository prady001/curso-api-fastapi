# Início Rápido - Curso API Facta Facade

## 🚀 Começando em 5 Minutos

### 1. Verificar Pré-requisitos

```bash
# Verificar Python
python --version  # Deve ser 3.11+

# Verificar Docker
docker --version

# Verificar Git
git --version
```

### 2. Instalar Ferramentas

**Windows:**
```powershell
# Python
winget install Python.Python.3.11

# Docker Desktop
winget install Docker.DockerDesktop

# VS Code
winget install Microsoft.VisualStudioCode
```

**Linux/Mac:**
```bash
# Python (já vem instalado na maioria)
python3 --version

# Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh

# VS Code
# Baixe do site oficial
```

### 3. Configurar Ambiente

```bash
# Criar ambiente virtual
python -m venv venv

# Ativar (Windows)
venv\Scripts\activate

# Ativar (Linux/Mac)
source venv/bin/activate

# Instalar dependências básicas
pip install fastapi uvicorn sqlalchemy pydantic
```

### 4. Estrutura do Curso

```
curso-api-fastapi/
├── README.md                    # ← Você está aqui
├── INICIO_RAPIDO.md            # Este arquivo
├── modulo-01-python-async/     # Comece aqui!
├── modulo-02-fastapi/
├── modulo-03-banco-dados/
├── modulo-04-integracao-apis/
├── modulo-05-seguranca-gcp/
├── modulo-06-devops-testes/
├── projeto-final/
└── recursos/
```

### 5. Primeiro Passo

1. Abra `modulo-01-python-async/README.md`
2. Leia a Aula 1.1
3. Complete os exercícios
4. Avance progressivamente

## 📅 Cronograma Sugerido

**Semana 1-2:** Módulo 1 (Python e Async)  
**Semana 3-4:** Módulo 2 (FastAPI)  
**Semana 5-6:** Módulo 3 (Banco de Dados)  
**Semana 7:** Módulo 4 (Integração APIs)  
**Semana 8-9:** Módulo 5 (Segurança e GCP)  
**Semana 10-11:** Módulo 6 (DevOps e Testes)  
**Semana 12:** Projeto Final

## 💡 Dicas

1. **Não pule exercícios** - Eles são essenciais
2. **Pratique diariamente** - 1-2 horas é melhor que 10 no fim de semana
3. **Documente seu aprendizado** - Anote o que aprendeu
4. **Peça ajuda** - Use comunidades quando necessário

## 🆘 Precisa de Ajuda?

1. Consulte o [FAQ](./recursos/faq.md)
2. Revise o material do módulo
3. Pergunte nas [comunidades](./recursos/comunidades.md)
4. Consulte a [documentação oficial](./recursos/links.md)

## ✅ Checklist de Início

- [ ] Python 3.11+ instalado
- [ ] Docker instalado
- [ ] Git configurado
- [ ] VS Code instalado
- [ ] Ambiente virtual criado
- [ ] Dependências básicas instaladas
- [ ] Li o README principal
- [ ] Entendi a estrutura do curso

**Pronto para começar?** Vá para [Módulo 1](./modulo-01-python-async/README.md)! 🎉

