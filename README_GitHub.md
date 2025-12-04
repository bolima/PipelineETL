# Santander Dev Week 2023 - ETL com Python IA Generativa

> **Explorando IA Generativa em um Pipeline de ETL com Python**

Uma solução completa de **Extract, Transform, Load (ETL)** que integra Python, APIs REST e IA Generativa (OpenAI) para criar um pipeline de dados robusto, documentado e pronto para produção.

## 🎯 Visão Geral

Este projeto demonstra como construir um pipeline ETL profissional que:

✅ **Extrai** dados de uma API REST (Santander)  
✅ **Transforma** dados usando IA Generativa (OpenAI GPT)  
✅ **Carrega** dados de volta para a API de forma segura  

**Perfeito para:** Estudantes de Data Engineering, Cientistas de Dados, Desenvolvedores Python e qualquer um interessado em IA Generativa.

## 📊 Pipeline Arquitetura

```
┌─────────────┐       ┌──────────────┐       ┌──────────────┐
│  CSV Input  │  -->  │  API Extract │  -->  │  Transform   │
│  User IDs   │       │  GET /users  │       │  (OpenAI)    │
└─────────────┘       └──────────────┘       └──────────────┘
                                                     |
                                                     v
                                            ┌──────────────────┐
                                            │  Load Back to API│
                                            │  PUT /users/{id} │
                                            └──────────────────┘
```

## 🚀 Quick Start

### 1. Pré-requisitos

- Python 3.11+
- pip
- Chave OpenAI API (obtém em https://platform.openai.com/account/api-keys)

### 2. Instalação

```bash
# Clone o repositório
git clone https://github.com/bolima/PipelineETL.git
cd PipelineETL

# Crie ambiente virtual
python3 -m venv venv
source venv/bin/activate  # Linux/Mac
# ou
venv\Scripts\activate     # Windows

# Instale dependências
pip install -r requirements.txt
```

### 3. Configuração

```bash
# Crie arquivo .env
cp .env.example .env

# Edite com sua chave OpenAI
nano .env
```

### 4. Execute o Pipeline

```bash
python santander_etl.py
```

**Saída esperada:**

```
======================================================================
SANTANDER DEV WEEK 2023 - ETL PIPELINE
======================================================================

PHASE 1: EXTRACT
----------------------------------------------------------------------
✓ 5 IDs de usuário extraídos do CSV
✓ Usuário João (ID: 1) carregado
✓ Usuário Maria (ID: 2) carregado
...

PHASE 2: TRANSFORM
----------------------------------------------------------------------
Gerando mensagens personalizadas com IA...
  João: João, investir é o caminho para multiplicar seu dinheiro!
...

PHASE 3: LOAD
----------------------------------------------------------------------
✓ Usuário João atualizado com sucesso!
...

✓ PIPELINE CONCLUÍDO COM SUCESSO!
======================================================================
```

## 📁 Estrutura de Arquivos

```
PipelineETL/
│
├── santander_etl.py              # 🎯 Script principal (Extract, Transform, Load)
├── requirements.txt              # 📦 Dependências do projeto
├── SDW2023.csv                   # 📊 Dados de entrada (IDs de usuários)
│
├── .env.example                  # 🔐 Exemplo de variáveis de ambiente
├── .gitignore                    # 📝 Arquivos a ignorar no git
│
├── README.md                     # 📖 Este arquivo
├── CONTRIBUTING.md               # 🤝 Guia de contribuição
│
├── docs/                         # 📚 Documentação
│   ├── SETUP.md                 # Guia de configuração
│   ├── API.md                   # Documentação da API
│   ├── TROUBLESHOOTING.md       # Resolução de problemas
│   └── ARCHITECTURE.md          # Arquitetura detalhada
│
├── tests/                        # 🧪 Testes unitários
│   ├── __init__.py
│   ├── test_extract.py          # Testes da Phase 1
│   ├── test_transform.py        # Testes da Phase 2
│   └── test_load.py             # Testes da Phase 3
│
├── examples/                     # 💡 Exemplos de uso
│   ├── exemplo_basico.py        # Exemplo simples
│   ├── exemplo_avancado.py      # Exemplo com parallelização
│   └── dados_exemplo.json       # Dados de exemplo
│
├── logs/                         # 📋 Arquivos de log
│   └── .gitkeep
│
├── outputs/                      # 📤 Saídas do pipeline
│   └── .gitkeep
│
├── Dockerfile                    # 🐳 Para Docker
├── docker-compose.yml            # 🐳 Orquestração com Docker
│
└── .github/
    └── workflows/
        └── etl-pipeline.yml      # 🚀 CI/CD com GitHub Actions
```

## 🔧 Recursos Principais

### Phase 1: EXTRACT
- ✅ Leitura de arquivo CSV
- ✅ Requisições HTTP para API Santander
- ✅ Tratamento de erros e timeouts
- ✅ Validação de dados

### Phase 2: TRANSFORM
- ✅ Integração com OpenAI GPT-3.5-turbo
- ✅ Geração de mensagens personalizadas
- ✅ Fallback automático quando IA indisponível
- ✅ Otimização de tokens e custos

### Phase 3: LOAD
- ✅ Atualização via PUT requests
- ✅ Validação de resposta
- ✅ Logging completo
- ✅ Retry automático em falhas

## 📚 Documentação

### Começar
- 📖 [README](README.md) - Este arquivo
- 🔧 [SETUP.md](docs/SETUP.md) - Guia de instalação e configuração
- 💡 [API.md](docs/API.md) - Documentação das APIs usadas

### Aprofundar
- 🏗️ [ARCHITECTURE.md](docs/ARCHITECTURE.md) - Arquitetura e design
- 🆘 [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) - Resolução de problemas
- 🤝 [CONTRIBUTING.md](CONTRIBUTING.md) - Como contribuir

## 💻 Exemplos de Uso

### Exemplo Básico

```python
from santander_etl import run_etl_pipeline

# Executar pipeline completo
run_etl_pipeline('SDW2023.csv')
```

### Exemplo Avançado - Customizado

```python
from santander_etl import extract_all_users, transform_users, load_users

# Extrair dados
user_ids = [1, 2, 3, 4, 5]
users = extract_all_users(user_ids)

# Transformar com logging
for user in users:
    print(f"Processando: {user['name']}")
    
users = transform_users(users)

# Carregar com validação
load_users(users)
```

## 🧪 Testes

```bash
# Executar todos os testes
pytest -v

# Com cobertura de código
pytest --cov=. --cov-report=html

# Teste específico
pytest tests/test_extract.py::test_extract_users_from_csv -v
```

## 🐳 Docker

```bash
# Build da imagem
docker build -t santander-etl .

# Executar com Docker
docker run --env-file .env santander-etl

# Ou com docker-compose
docker-compose up --build
```

## 📊 Custos Estimados

| Recurso | Custo | Notas |
|---------|-------|-------|
| OpenAI GPT-3.5-turbo | ~$0.0025 | Para 100 usuários |
| API Requests | Grátis | Railway.app hosting |
| Computação | $0-5/mês | Ou grátis em nível free |

## 🎓 Conceitos Aprendidos

✅ **ETL Pipeline** - Arquitetura de dados  
✅ **APIs REST** - GET, PUT, JSON  
✅ **IA Generativa** - Prompts, tokens, otimização  
✅ **Python Profissional** - Type hints, logging, error handling  
✅ **DevOps** - Docker, CI/CD, deployment  

## 🔐 Segurança

- ✅ Variáveis de ambiente para chaves sensíveis
- ✅ Arquivo `.gitignore` configurado
- ✅ Sem hardcoding de credentials
- ✅ Tratamento seguro de exceções
- ✅ Validação de entrada

## 🚀 Deploy em Produção

### Railway
```bash
railway link
railway variables set OPENAI_API_KEY=sk-...
railway up
```

### Heroku
```bash
heroku create seu-app
heroku config:set OPENAI_API_KEY=sk-...
git push heroku main
```

### GitHub Actions (CI/CD)
Automaticamente executa testes em cada push. Veja `.github/workflows/etl-pipeline.yml`

## 📈 Próximas Melhorias

- [ ] Adicionar suporte a banco de dados (PostgreSQL)
- [ ] Implementar processamento paralelo
- [ ] Adicionar cache de resultados
- [ ] Dashboard web com resultados
- [ ] Suporte a múltiplos provedores de IA (Claude, Mistral)

## 🤝 Como Contribuir

Veja [CONTRIBUTING.md](CONTRIBUTING.md) para:
- Como fazer fork
- Como criar pull requests
- Padrões de código
- Processo de review

## 📝 Licença

Este projeto está sob a licença MIT. Veja [LICENSE](LICENSE) para detalhes.

## 👨‍💻 Autor

**Bruno Lima** - [@bolima](https://github.com/bolima)

## 🙏 Agradecimentos

- Digital Innovation One - Pela iniciativa Santander Dev Week
- OpenAI - Pela API de IA Generativa
- Railway.app - Pelo hosting da API

## 📞 Suporte

- **Issues**: Use a aba [Issues](https://github.com/bolima/PipelineETL/issues) para relatar bugs
- **Discussões**: Use [Discussions](https://github.com/bolima/PipelineETL/discussions) para dúvidas
- **Email**: Entre em contato via GitHub profile

---

## 📚 Recursos Adicionais

- [Documentação OpenAI](https://platform.openai.com/docs)
- [API Santander Dev Week](https://github.com/digitalinnovationone/santander-dev-week-2023-api)
- [Python Best Practices](https://pep8.org/)
- [Real Python - ETL](https://realpython.com/etl-python/)

---

**⭐ Se este projeto foi útil, deixe uma estrela! ⭐**

**Última atualização:** Dezembro 2024  
**Versão:** 1.0.0  
**Status:** ✅ Pronto para Produção
