# 📋 Guia Completo: Como Adicionar Este Conteúdo ao GitHub

Este guia mostra **passo a passo** como adicionar toda a estrutura do projeto ao seu repositório GitHub.

---

## 📁 Arquivos a Adicionar

### ✅ Arquivos Principais

```
PipelineETL/
├── README.md                 # ⭐ Começa por aqui!
├── CONTRIBUTING.md           # Guia de contribuição
├── requirements.txt          # Dependências
├── .gitignore               # Arquivos a ignorar
├── .env.example             # Exemplo de variáveis
└── santander_etl.py         # Script principal (você já deve ter)
```

### ✅ Estrutura de Pastas

```
docs/
├── SETUP.md                 # Guia de instalação
├── API.md                   # Documentação de APIs
├── ARCHITECTURE.md          # Arquitetura detalhada
└── TROUBLESHOOTING.md       # Resolução de problemas

tests/
├── __init__.py
├── test_extract.py          # Testes Phase 1
├── test_transform.py        # Testes Phase 2
└── test_load.py             # Testes Phase 3

examples/
├── exemplo_basico.py        # Exemplo simples
├── exemplo_avancado.py      # Exemplo paralelo
└── dados_exemplo.json       # Dados de teste

.github/workflows/
└── etl-pipeline.yml         # CI/CD GitHub Actions

logs/
outputs/
└── .gitkeep                 # Mantém pastas vazias
```

---

## 🚀 Passo 1: Preparar o Repositório Localmente

### 1.1 Clone seu repositório

```bash
git clone https://github.com/bolima/PipelineETL.git
cd PipelineETL
```

### 1.2 Verifique o status

```bash
git status
```

### 1.3 Crie as pastas necessárias

```bash
# Linux/Mac
mkdir -p docs tests examples .github/workflows logs outputs
touch logs/.gitkeep outputs/.gitkeep
touch tests/__init__.py

# Windows
mkdir docs tests examples .github\workflows logs outputs
echo. > logs\.gitkeep
echo. > outputs\.gitkeep
echo. > tests\__init__.py
```

---

## 📄 Passo 2: Adicionar Arquivo README.md

### 2.1 Copie o conteúdo

O README disponibilizado anteriormente contém:
- Visão geral do projeto
- Quick start
- Estrutura de arquivos
- Recursos principais
- Exemplos de uso

### 2.2 Salve como README.md

```bash
# No terminal, crie ou edite README.md
nano README.md  # ou use seu editor favorito
```

Copie este conteúdo (já fornecido):
```markdown
# Santander Dev Week 2023 - ETL com Python IA Generativa
[... conteúdo completo ...]
```

### 2.3 Commit

```bash
git add README.md
git commit -m "docs: adiciona README completo"
```

---

## 📋 Passo 3: Adicionar Arquivo CONTRIBUTING.md

### 3.1 Salve CONTRIBUTING.md

```bash
nano CONTRIBUTING.md
```

Copie o conteúdo disponibilizado (guia completo de contribuição).

### 3.2 Commit

```bash
git add CONTRIBUTING.md
git commit -m "docs: adiciona guia de contribuição"
```

---

## 🔧 Passo 4: Adicionar requirements.txt

### 4.1 Crie o arquivo

```bash
nano requirements.txt
```

Copie este conteúdo:

```txt
# Core Dependencies
pandas==2.0.3
requests==2.31.0
openai==0.27.8

# Configuration
python-dotenv==1.0.0

# Testing
pytest==7.4.0
pytest-cov==4.1.0
pytest-mock==3.11.1

# Code Quality
black==23.7.0
flake8==6.0.0
isort==5.12.0
mypy==1.4.1

# Monitoring & Logging
python-json-logger==2.0.7
```

### 4.2 Commit

```bash
git add requirements.txt
git commit -m "chore: adiciona dependências do projeto"
```

---

## 🔐 Passo 5: Adicionar .env.example

### 5.1 Crie o arquivo

```bash
nano .env.example
```

### 5.2 Adicione este conteúdo

```bash
# OpenAI Configuration
OPENAI_API_KEY=sk-sua-chave-aqui
OPENAI_MODEL=gpt-3.5-turbo
OPENAI_TEMPERATURE=0.7
OPENAI_MAX_TOKENS=50

# Santander API Configuration
SDW2023_API_URL=https://sdw-2023-prd.up.railway.app
API_TIMEOUT=10

# Logging Configuration
LOG_LEVEL=INFO
LOG_FILE=logs/execution.log

# Processing Configuration
BATCH_SIZE=5
ENABLE_PARALLEL=false
MAX_WORKERS=3
```

### 5.3 Commit

```bash
git add .env.example
git commit -m "chore: adiciona exemplo de variáveis de ambiente"
```

---

## 📝 Passo 6: Adicionar .gitignore

### 6.1 Crie o arquivo

```bash
nano .gitignore
```

### 6.2 Adicione este conteúdo

```
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
build/
develop-eggs/
dist/
downloads/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
wheels/
*.egg-info/
.installed.cfg
*.egg

# Virtual Environment
venv/
ENV/
env/

# IDE
.vscode/
.idea/
*.swp
*.swo
*~
.DS_Store

# Environment variables
.env
.env.local

# Logs
logs/
*.log

# Cache
.pytest_cache/
.coverage
htmlcov/

# Application
outputs/
*.db
*.sqlite3

# OS
Thumbs.db
.DS_Store
```

### 6.3 Commit

```bash
git add .gitignore
git commit -m "chore: adiciona gitignore"
```

---

## 📚 Passo 7: Adicionar Documentação (docs/)

### 7.1 Crie SETUP.md

```bash
nano docs/SETUP.md
```

Copie do arquivo `SDW2023_Setup.md` fornecido anteriormente.

### 7.2 Crie API.md

```bash
nano docs/API.md
```

Adicione este conteúdo:

```markdown
# Documentação da API

## API Santander

### Endpoint GET /users/{id}

**URL:** `https://sdw-2023-prd.up.railway.app/users/{id}`

**Método:** GET

**Resposta:**
\`\`\`json
{
  "id": 1,
  "name": "Usuario",
  "account": {
    "id": 7,
    "number": "00001-1",
    "agency": "0001",
    "balance": 0.0,
    "limit": 500.0
  },
  "card": {
    "id": 4,
    "number": "**** **** **** 1111",
    "limit": 1000.0
  },
  "features": [],
  "news": []
}
\`\`\`

### Endpoint PUT /users/{id}

**URL:** `https://sdw-2023-prd.up.railway.app/users/{id}`

**Método:** PUT

**Body:**
\`\`\`json
{
  "id": 1,
  "name": "Usuario",
  "account": {...},
  "card": {...},
  "features": [],
  "news": [
    {
      "icon": "https://...",
      "description": "Mensagem personalizada"
    }
  ]
}
\`\`\`

## OpenAI API

### Chat Completions

**URL:** `https://api.openai.com/v1/chat/completions`

**Modelo:** `gpt-3.5-turbo`

**Custos:** ~$0.0005 por 1K tokens de input

Veja: https://platform.openai.com/docs
```

### 7.3 Crie TROUBLESHOOTING.md

```bash
nano docs/TROUBLESHOOTING.md
```

Adicione este conteúdo (do arquivo anterior).

### 7.4 Commit

```bash
git add docs/
git commit -m "docs: adiciona documentação completa"
```

---

## 🧪 Passo 8: Adicionar Testes (tests/)

### 8.1 Crie test_extract.py

```bash
nano tests/test_extract.py
```

Adicione:

```python
# test_extract.py
import pytest
from santander_etl import extract_users_from_csv, get_user

class TestExtract:
    """Testes para Phase 1: EXTRACT"""
    
    def test_extract_users_from_csv(self):
        """Testa leitura de CSV"""
        # TODO: Implementar com arquivo de teste
        pass
    
    def test_get_user_valid(self):
        """Testa obtenção de usuário válido"""
        # TODO: Mock da API
        pass
    
    def test_get_user_invalid(self):
        """Testa obtenção de usuário inválido"""
        # TODO: Testar erro
        pass
```

### 8.2 Crie test_transform.py

```bash
nano tests/test_transform.py
```

### 8.3 Crie test_load.py

```bash
nano tests/test_load.py
```

### 8.4 Commit

```bash
git add tests/
git commit -m "test: adiciona estrutura de testes"
```

---

## 💡 Passo 9: Adicionar Exemplos (examples/)

### 9.1 Crie exemplo_basico.py

```bash
nano examples/exemplo_basico.py
```

```python
# exemplo_basico.py
"""Exemplo básico de uso do pipeline ETL"""

from santander_etl import run_etl_pipeline

if __name__ == "__main__":
    # Executar pipeline completo
    run_etl_pipeline('SDW2023.csv')
```

### 9.2 Commit

```bash
git add examples/
git commit -m "docs: adiciona exemplos de uso"
```

---

## 🐳 Passo 10: Adicionar Docker (opcional)

### 10.1 Crie Dockerfile

```bash
nano Dockerfile
```

```dockerfile
FROM python:3.11-slim

WORKDIR /app

RUN apt-get update && apt-get install -y gcc && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
RUN mkdir -p logs outputs

CMD ["python", "santander_etl.py"]
```

### 10.2 Crie docker-compose.yml

```bash
nano docker-compose.yml
```

```yaml
version: '3.8'

services:
  etl-pipeline:
    build: .
    environment:
      OPENAI_API_KEY: ${OPENAI_API_KEY}
      SDW2023_API_URL: https://sdw-2023-prd.up.railway.app
    volumes:
      - ./logs:/app/logs
      - ./outputs:/app/outputs
    container_name: santander-etl
```

### 10.3 Commit

```bash
git add Dockerfile docker-compose.yml
git commit -m "chore: adiciona suporte Docker"
```

---

## 🚀 Passo 11: Adicionar GitHub Actions (CI/CD)

### 11.1 Crie o arquivo

```bash
mkdir -p .github/workflows
nano .github/workflows/etl-pipeline.yml
```

### 11.2 Adicione este conteúdo

```yaml
name: ETL Pipeline CI/CD

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.11'
    
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt
    
    - name: Lint with flake8
      run: |
        flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
    
    - name: Test with pytest
      run: |
        pytest --cov=. --cov-report=xml
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3
```

### 11.3 Commit

```bash
git add .github/
git commit -m "ci: adiciona pipeline GitHub Actions"
```

---

## 📤 Passo 12: Push para o GitHub

### 12.1 Verifique o status

```bash
git status
```

Deve mostrar:
```
On branch main
nothing to commit, working tree clean
```

### 12.2 Push

```bash
git push origin main
```

### 12.3 Verifique no GitHub

Vá para: https://github.com/bolima/PipelineETL

Você deve ver:
- ✅ README.md exibido
- ✅ Arquivos listados
- ✅ Documentação em `/docs`
- ✅ Testes em `/tests`

---

## 🎯 Checklist Final

Após completar todos os passos:

- [ ] ✅ README.md adicionado e bem formatado
- [ ] ✅ CONTRIBUTING.md adicionado
- [ ] ✅ requirements.txt atualizado
- [ ] ✅ .env.example criado
- [ ] ✅ .gitignore configurado
- [ ] ✅ Pasta docs/ com documentação
- [ ] ✅ Pasta tests/ com estrutura
- [ ] ✅ Pasta examples/ com exemplos
- [ ] ✅ Dockerfile e docker-compose.yml
- [ ] ✅ GitHub Actions configurado
- [ ] ✅ Todos os commits feitos
- [ ] ✅ Push concluído

---

## 🔗 Links Úteis

- GitHub Repo: https://github.com/bolima/PipelineETL
- OpenAI API: https://platform.openai.com/account/api-keys
- Santander API: https://github.com/digitalinnovationone/santander-dev-week-2023-api
- Python Best Practices: https://pep8.org/

---

## 📞 Suporte

Dúvidas durante a adição dos arquivos?

1. Verifique a [documentação oficial do GitHub](https://docs.github.com/)
2. Use o [GitHub Desktop](https://desktop.github.com/) para interface gráfica
3. Consulte [Stack Overflow](https://stackoverflow.com/questions/tagged/git) para erros git

---

**Pronto! Seu repositório agora é profissional e completo! 🚀**

**Próximo passo:** Compartilhe com a comunidade e receba contribuições!

---

**Última atualização:** Dezembro 2024
